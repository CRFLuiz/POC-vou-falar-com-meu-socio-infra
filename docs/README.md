# Documentação de Infraestrutura

Bem-vindo à documentação de DevOps e Infraestrutura.

## 📋 Visão Geral
A infraestrutura é totalmente containerizada utilizando **Docker** e orquestrada via **Docker Compose**. Ela inclui não apenas a aplicação, mas uma stack completa de observabilidade, banco de dados e automação.

## 🚀 Estrutura da Documentação
- [Serviços e Rede](SERVICES.md): Detalhes de cada container e portas.
- [Observabilidade](OBSERVABILITY.md): Prometheus, Grafana e cAdvisor.
- [Automação e Scripts](AUTOMATION.md): Scripts de DNS e SSL.
- [Deploy](DEPLOY.md): Como subir a stack em produção.

## 🛠️ Stack de Infra
- **Proxy Reverso**: Nginx
- **Banco de Dados**: PostgreSQL 15
- **Cache**: Redis
- **Monitoramento**: Prometheus, Grafana, cAdvisor
- **Gestão**: PgAdmin, Redis Insight
- **LLM Proxy**: LiteLLM
- **Automação**: Containers efêmeros para Certbot/AWS CLI
