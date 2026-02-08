# Observabilidade e Monitoramento

A stack inclui uma solução completa de monitoramento baseada em Prometheus e Grafana.

## Arquitetura de Monitoramento

```mermaid
graph TD
    cAdvisor[cAdvisor] -- Coleta Métricas --> Docker[Docker Engine]
    Prometheus[Prometheus] -- Scrape (15s) --> cAdvisor
    Prometheus -- Scrape (15s) --> LiteLLM[LiteLLM Proxy]
    Grafana[Grafana] -- Query --> Prometheus
    User -- Visualiza --> Grafana
```

## Componentes

### 1. Prometheus
- **Config**: `poc-infra/volumes/prometheus/prometheus.yml`
- **Jobs**:
  - `cadvisor`: Métricas de infraestrutura (CPU, RAM, Rede dos containers).
  - `litellm`: Métricas de uso de LLM (tokens, latência, erros) - *Opcional/Desativado por padrão*.

### 2. Grafana
- **Provisionamento**: Dashboards e Datasources são configurados via código (`poc-infra/volumes/grafana/provisioning`).
- **Dashboards Padrão**:
  - **Docker Containers Monitoring**: Visualização detalhada de recursos por container.

### 3. cAdvisor
- Executa como container privilegiado para acessar métricas do kernel e do Docker Daemon.
- Expõe métricas no formato Prometheus na porta 8080.
