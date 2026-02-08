# Vou Falar Com Meu Sócio - Infraestrutura

> **Nota:** Este repositório contém uma **Prova de Conceito (PoC)**. Ele serve como base exploratória e experimental para o desenvolvimento do projeto final "Vou Falar Com Meu Sócio", que também será disponibilizado em repositórios públicos futuramente.
>
> **Repositórios Relacionados:**
> - [Frontend](https://github.com/CRFLuiz/POC-vou-falar-com-meu-socio-frontend)
> - [Backend](https://github.com/CRFLuiz/POC-vou-falar-com-meu-socio-backend)
> - [Infraestrutura](https://github.com/CRFLuiz/POC-vou-falar-com-meu-socio-infra)

Este repositório contém a configuração de infraestrutura como código (IaC) para o projeto "Vou Falar Com Meu Sócio".
A stack é baseada em Docker e Docker Compose, incluindo serviços de banco de dados, monitoramento, proxy reverso e a orquestração dos containers da aplicação.

## 📋 Pré-requisitos
- Docker & Docker Compose
- Git

## 🚀 Como Rodar

1.  **Clone este repositório**:
    ```bash
    git clone <URL_DO_REPOSITORIO>
    cd poc-infra
    ```

2.  **Configure o Ambiente**:
    ```bash
    cp .env.example .env
    ```
    Preencha as variáveis no arquivo `.env` (Credenciais de banco, API Keys, Domínios).

3.  **Clone os repositórios da aplicação (Opcional)**:
    Se você deseja rodar a aplicação completa localmente com build a partir do fonte, clone os repositórios do backend e frontend em pastas irmãs a esta (`../poc-backend` e `../poc-frontend`) OU ajuste o `docker-compose.yml` para usar imagens pré-buildadas (se disponíveis).
    
    *Nota: O `docker-compose.yml` padrão assume que as pastas `../poc-backend` e `../poc-frontend` existem para montar volumes de desenvolvimento.*

4.  **Suba a Stack**:
    ```bash
    docker-compose up -d --build
    ```

## 📚 Documentação
- [Guia de Deploy Completo](docs/DEPLOY.md)
- [Catálogo de Serviços](docs/SERVICES.md)
- [Observabilidade](docs/OBSERVABILITY.md)
- [Automação (SSL/DNS)](docs/AUTOMATION.md)

## 🛠️ Stack
- **Proxy**: Nginx
- **DB**: PostgreSQL 15
- **Cache**: Redis
- **Monitoramento**: Prometheus, Grafana, cAdvisor
- **Tools**: PgAdmin, Redis Insight
- **AI Gateway**: LiteLLM (Incluso na infra, mas não utilizado nesta PoC. Planejado para a versão final para gestão centralizada de custos e uso de LLMs).
