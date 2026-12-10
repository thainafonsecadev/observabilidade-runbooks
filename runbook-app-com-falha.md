# Runbook: App com falha em CrashLoopBackOff

| Campo | Valor |
|---|---|
| **Alerta** | App com falha em CrashLoopBackOff |
| **Ferramenta** | Grafana Alerting (fonte: Prometheus) |
| **Ambiente** | Cluster Kubernetes local (kind), namespace `demo` |
| **Severidade** | Alta em produção / Média em teste |
| **Dono** | Time responsável pelo serviço |

---

## 1. Sintoma

- O alerta **App com falha em CrashLoopBackOff** está em **Firing**.
- Um container do namespace `demo` está preso em `CrashLoopBackOff`: sobe, falha e o Kubernetes tenta reiniciar com espera crescente (backoff exponencial).

**Query do alerta**

```promql
kube_pod_container_status_waiting_reason{namespace="demo", reason="CrashLoopBackOff"}
```

Condição: `IS ABOVE 0`, pending de 1m.

> Por que alertar pelo estado e não pela contagem de restarts?
> No CrashLoopBackOff o intervalo entre tentativas cresce (10s, 20s, 40s... até 5 min). Com o tempo a contagem de restarts numa janela de 5 min cai e um alerta como `increase(restarts[5m]) > 2` deixa de disparar, mesmo com a app fora do ar.

---

## 2. Impacto

- A aplicação está **indisponível** ou degradada.
- Usuários e serviços que dependem dela ficam sem resposta.

---

## 3. Diagnóstico

Siga na ordem.

**3.1 Ver o estado do pod e os restarts**

```bash
kubectl get pods -n demo
```

Procure `CrashLoopBackOff` ou `Error` e a coluna `RESTARTS` subindo.

**3.2 Ver o motivo e os eventos**

```bash
kubectl describe pod app-com-falha -n demo
```

Olhe `Last State`, `Reason`, `Exit Code` e a seção `Events`.
- `Exit Code: 1` → erro da aplicação
- `OOMKilled` → falta de memória
- `ImagePullBackOff` → problema com a imagem

**3.3 Ver o log da execução que morreu**

```bash
kubectl logs app-com-falha -n demo --previous
```

O `--previous` é essencial: mostra o log do container anterior, que foi o que falhou.

Exemplo de saída neste case:

```
iniciando
ERRO: falha ao conectar no banco
```

**3.4 Confirmar no Grafana (Explore → Prometheus)**

```promql
kube_pod_container_status_restarts_total{namespace="demo"}
```

---

## 4. Causas comuns

| Causa | Como identificar |
|---|---|
| Erro de aplicação (ex.: banco indisponível) | Log do `--previous` com a mensagem de erro |
| Configuração ou variável de ambiente errada | Log reclamando de config; `describe` mostrando env |
| Falta de memória | `OOMKilled` no `describe` |
| Comando ou imagem incorreta | `Exit Code` 127/126 ou erro ao puxar imagem |
| Probe falhando | Eventos de `Liveness probe failed` |

---

## 5. Mitigação

Escolha conforme a causa encontrada.

**Deploy recente causou o problema → rollback**

```bash
kubectl rollout undo deployment/<nome> -n demo
```

**Dependência fora do ar (ex.: banco) →** restabelecer a dependência. O pod volta sozinho quando a conexão funcionar.

**Configuração errada →** corrigir o manifesto e reaplicar:

```bash
kubectl apply -f <arquivo>.yaml
```

**Falta de recurso →** ajustar `resources.requests/limits` e reaplicar.

**No laboratório (pod criado com `kubectl run`):**

```bash
kubectl delete pod app-com-falha -n demo
```

---

## 6. Validação

```bash
kubectl get pods -n demo
```

Critérios de sucesso:
- Pod em `Running` e `RESTARTS` estável
- Alerta saiu de `Firing` (volta a `Normal`)

> Com a regra configurada para `NoData`, o estado pode aparecer como NoData depois que o pod é removido. Isso é esperado no laboratório.

---

## 7. Escalonamento

- Sem resolução em **15 minutos**: acionar o time dono do serviço.
- Impacto em produção: abrir incidente e comunicar os stakeholders.

---

## 8. Prevenção (pós-incidente)

- Configurar **readiness e liveness probes** adequadas.
- Validar a conexão com dependências no deploy.
- Ajustar `requests/limits` com base no consumo real.
- Criar alerta mais cedo (ex.: restarts em janela curta) além do alerta de estado.
- Registrar um postmortem sem culpados (causa raiz, linha do tempo, ações).

---

## Referências do laboratório

- Cluster: `kind create cluster --name observabilidade`
- Stack: `kube-prometheus-stack` via Helm (Prometheus, Alertmanager, Grafana)
- App de teste: `kubectl run app-com-falha -n demo --image=busybox --restart=Always -- sh -c "echo iniciando; sleep 10; echo 'ERRO: falha ao conectar no banco'; exit 1"`
