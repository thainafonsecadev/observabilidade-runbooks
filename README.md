# Observabilidade com Kubernetes, Prometheus e Grafana

Laboratório local de observabilidade: sobe um cluster Kubernetes, quebra uma aplicação de propósito, detecta o problema com um alerta no Grafana e documenta a resposta em um runbook.

O objetivo é praticar o ciclo completo de um incidente: **detectar → alertar → diagnosticar → mitigar → documentar**.

---

## Visão geral

```
App com falha (pod)  →  Prometheus coleta métricas  →  Grafana avalia a regra
        ↓                                                      ↓
  CrashLoopBackOff                                   Alerta em Firing
                                                               ↓
                                              Runbook (diagnóstico → mitigação)
```

## Stack

| Componente | Papel |
|---|---|
| kind | Cluster Kubernetes local dentro do Docker |
| kubectl | Cliente para operar o cluster |
| Helm | Instalação da stack de monitoramento |
| kube-prometheus-stack | Prometheus, Alertmanager, Grafana e kube-state-metrics |
| Grafana Alerting | Regra de alerta e ponto de contato |

Ambiente: MacBook Air (Apple Silicon), Docker Desktop.

---

## Como reproduzir

### 1. Ferramentas

```bash
brew install kind kubectl helm
brew install --cask docker
```

### 2. Cluster

```bash
kind create cluster --name observabilidade
kubectl get nodes
```

### 3. Stack de observabilidade

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm install monitoring prometheus-community/kube-prometheus-stack -n monitoring --create-namespace
kubectl get pods -n monitoring
```

### 4. Acessar o Grafana

```bash
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
```

Abra `http://localhost:3000`. Usuário `admin`. A senha vem do cluster:

```bash
kubectl get secret -n monitoring monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

### 5. Criar o incidente

```bash
kubectl create namespace demo
kubectl run app-com-falha -n demo --image=busybox --restart=Always -- sh -c "echo iniciando; sleep 10; echo 'ERRO: falha ao conectar no banco'; exit 1"
kubectl get pods -n demo -w
```

O pod sobe, registra um erro, morre e entra em `CrashLoopBackOff`.

---

## O alerta

| Campo | Valor |
|---|---|
| Nome | App com falha em CrashLoopBackOff |
| Pasta / grupo | `demo` / `demo-grupo` |
| Intervalo de avaliação | 1m |
| Período pendente | 1m |
| Condição | `IS ABOVE 0` |

Query:

```promql
kube_pod_container_status_waiting_reason{namespace="demo", reason="CrashLoopBackOff"}
```

Anotações da regra: `resumo` e `runbook_url`, apontando para o runbook deste repositório.

### Primeira tentativa: contagem de restarts

A primeira versão do alerta usava:

```promql
increase(kube_pod_container_status_restarts_total{namespace="demo"}[5m])
```

com limite de 2 restarts. Ela **não disparou**, mesmo com a app fora do ar.

---

## Runbook

O passo a passo de resposta está em [`runbook-app-com-falha.md`](./runbook-app-com-falha.md):

- Sintoma e impacto
- Diagnóstico com `kubectl get`, `describe` e `logs --previous`
- Causas comuns
- Mitigação, validação e escalonamento
- Prevenção

---

## Evidências

| Etapa | Print |
|---|---|
| Pod em CrashLoopBackOff | `prints/01-pod-crashloop.png` |
| Métrica no Explore | `prints/02-metrica-explore.png` |
| Alerta em Firing com runbook nas anotações | `prints/03-alerta-firing.png` |
| Diagnóstico no terminal | `prints/04-diagnostico.png` |
| Alerta resolvido após a mitigação | `prints/05-alerta-resolvido.png` |

---

## Lições aprendidas

- **Alertar pelo estado, não pela contagem de restarts.** No CrashLoopBackOff o Kubernetes aumenta o intervalo entre tentativas (backoff exponencial). Com o tempo, a quantidade de restarts numa janela de 5 minutos cai, e um `increase(...) > 2` deixa de disparar mesmo com a app indisponível. O estado do container (`waiting_reason`) continua refletindo o problema.
- **Estados que oscilam precisam de suavização.** A métrica de estado some brevemente quando o container alterna entre `Error` e `CrashLoopBackOff`. Uma janela como `max_over_time(...[5m])` evita que o alerta volte a Normal e reinicie o período pendente.
- **Alerta bom é acionável.** Toda regra tem resumo e link para o runbook, para quem recebe saber o que fazer sem precisar investigar do zero.
- **A stack já traz regras prontas.** O kube-prometheus-stack inclui, por exemplo, `KubePodCrashLooping`. Construir a regra manualmente ajudou a entender a lógica antes de comparar com a versão pronta.
- **Ordem do diagnóstico importa.** Estado do pod, depois `describe` (motivo e eventos), depois `logs --previous` (log da execução que morreu).

---

## Próximos passos

- Rodar a app como `Deployment` e treinar o rollback com `kubectl rollout undo`
- Adicionar logs com Loki e correlacionar com a métrica no Grafana
- Criar um dashboard próprio com restarts, estados dos pods e uso de recursos
- Enviar o alerta para um canal real (Slack ou webhook)
- Escrever um postmortem do incidente simulado

---

## Limpeza

```bash
kind delete cluster --name observabilidade
```
