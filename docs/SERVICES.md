# Catálogo de Serviços

## Mapa de Portas e Serviços

| Serviço | Container Name | Porta Interna | Porta Externa (Host) | Descrição |
| :--- | :--- | :--- | :--- | :--- |
| **Nginx** | `socio-nginx` | 80, 443 | 80, 443 | Gateway de entrada, SSL e roteamento. |
| **Frontend** | `socio-frontend` | 5173 | 5173 | Aplicação React. |
| **Backend** | `socio-backend` | 3000 | 3000 | API Node.js. |
| **Postgres** | `socio-postgres` | 5432 | 5432 | Banco de dados principal. |
| **Redis** | `socio-redis` | 6379 | 6379 | Cache e filas. |
| **LiteLLM** | `socio-litellm` | 4000 | 4000 | Proxy unificado para LLMs (Atualmente não utilizado pelo Backend, que conecta direto na OpenRouter). |
| **Prometheus**| `socio-prometheus`| 9090 | 9090 | Coletor de métricas. |
| **Grafana** | `socio-grafana` | 3000 | 3001 | Dashboards de visualização. |
| **cAdvisor** | `socio-cadvisor` | 8080 | 8080 | Monitor de recursos de containers. |
| **PgAdmin** | `socio-pgadmin` | 80 | 5050 | GUI para Postgres. |
| **Redis Insight**|`socio-redis-insight`| 5540 | 5540 | GUI para Redis. |

## Roteamento (Nginx)

O Nginx está configurado para expor ferramentas internas sob o path `/docker-compose/`. Além disso, ele gerencia dois domínios distintos:

### 1. Aplicação Principal (Frontend)
- **Domínio**: `vou-falar-com-meu-socio.lcdev.click`
- **Rotas**:
    - `/` → Frontend (React)
    - `/docker-compose/grafana/` → Grafana
    - `/docker-compose/prometheus/` → Prometheus
    - `/docker-compose/pgadmin/` → PgAdmin
    - `/docker-compose/redis-insight/` → Redis Insight
    - `/docker-compose/litellm/` → LiteLLM Proxy

### 2. API Backend
- **Domínio**: `api.vou-falar-com-meu-socio.lcdev.click`
- **Rotas**:
    - `/` → Backend (Node.js API)
- **Notas**: Configurado com CORS restrito para aceitar requisições apenas do domínio principal.
