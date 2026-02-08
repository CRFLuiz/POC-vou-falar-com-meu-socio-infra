# Guia de Deploy e Inicialização Completo

Este guia descreve o processo passo a passo para inicializar a aplicação "Vou Falar Com Meu Sócio" do zero, utilizando a infraestrutura containerizada baseada em Docker.

## 📋 Pré-requisitos do Sistema

Antes de começar, certifique-se de que sua máquina host (servidor ou local) atende aos seguintes requisitos:

1.  **Sistema Operacional**: Linux (Ubuntu 20.04+ recomendado), macOS ou Windows (via WSL2).
2.  **Docker**: Versão 20.10.0 ou superior.
    *   Verifique: `docker --version`
3.  **Docker Compose**: Versão 2.0.0 ou superior (preferencialmente V2, `docker compose`).
    *   Verifique: `docker compose version`
4.  **Git**: Para clonar o repositório.
5.  **AWS CLI** (Opcional, apenas se for gerenciar DNS manualmente fora do container): Versão 2+.

---

## 🚀 Passo a Passo de Inicialização

### 1. Clonar o Repositório
Baixe o código fonte para sua máquina:
```bash
git clone https://github.com/seu-usuario/vou-falar-com-meu-socio.git
cd vou-falar-com-meu-socio
```

### 2. Configuração de Ambiente (.env)
A aplicação necessita de variáveis de ambiente sensíveis.
Navegue até a pasta de infraestrutura e crie/edite o arquivo `.env`:

```bash
cd poc-infra
cp .env.example .env # Se existir um exemplo, caso contrário crie um novo
```

**Conteúdo necessário no `.env` (poc-infra/):**
```env
# Configuração de Banco de Dados
POSTGRES_USER=user
POSTGRES_PASSWORD=password
POSTGRES_DB=vou_falar_db

# Chaves de API para IA (OpenRouter)
OPENROUTER_API_KEY=sk-or-v1-....

# Configuração AWS (Para automação de DNS/SSL)
# Se estiver usando Instance Profile, AWS_ACCESS_KEY_ID e SECRET não são necessários
AWS_DEFAULT_REGION=us-east-1
DOMAIN_NAME=vou-falar-com-meu-socio.lcdev.click

# Senhas de Serviços Admin
PGADMIN_DEFAULT_EMAIL=admin@admin.com
PGADMIN_DEFAULT_PASSWORD=admin
GF_SECURITY_ADMIN_PASSWORD=admin
```

> **Atenção**: O arquivo `docker-compose.yml` também carrega variáveis dos arquivos `../poc-backend/.env` e `../poc-frontend/.env`. Certifique-se de que eles existam ou que as variáveis necessárias estejam duplicadas/sobrescritas no `.env` da infra.

### 3. Configuração de DNS e SSL (Primeira Execução)
Antes de subir o Nginx (que espera certificados), precisamos gerá-los.

Execute o container de ferramentas de automação:
```bash
# Isso irá criar o registro DNS no Route53 e gerar os certificados SSL
# Nota: Adicione --build para garantir suporte à sua arquitetura (x86/ARM)
DOMAIN_NAME=vou-falar-com-meu-socio.lcdev.click docker-compose --profile tools up --build infra-tools
```

**Verificação de Sucesso:**
*   Aguarde o container finalizar (Exit 0).
*   Verifique se os certificados foram criados:
    ```bash
    ls -l volumes/nginx/certs/live/vou-falar-com-meu-socio.lcdev.click/
    ```
    Você deve ver `fullchain.pem` e `privkey.pem`.

### 4. Build e Start dos Serviços
Agora vamos subir a stack completa (Frontend, Backend, Banco, Monitoramento).

```bash
docker-compose up -d --build
```
*   `-d`: Roda em background (detached).
*   `--build`: Força a reconstrução das imagens para garantir código atualizado.

### 5. Verificação de Saúde (Health Check)
Aguarde alguns minutos para que todos os serviços inicializem. Verifique o status:

```bash
docker-compose ps
```

**Resultado Esperado:**
Todos os serviços (`socio-frontend`, `socio-backend`, `socio-postgres`, etc.) devem estar com status `Up (healthy)`.
Se algum estiver `starting` ou `unhealthy`, aguarde mais um pouco.

### 6. Validação de Conectividade

#### A. Acesso Público
Abra seu navegador e acesse:
*   **Aplicação**: `https://vou-falar-com-meu-socio.lcdev.click`
    *   Deve carregar a interface React.
*   **API Health**: `https://api.vou-falar-com-meu-socio.lcdev.click/`
    *   Deve retornar uma resposta do Express (ex: "Cannot GET /" ou similar, confirmando que o servidor responde).

#### B. Ferramentas Internas
Acesse através do proxy reverso:
*   **Grafana**: `https://vou-falar-com-meu-socio.lcdev.click/docker-compose/grafana/`
    *   Login: `admin` / `admin` (ou a senha definida no .env)
*   **Prometheus**: `https://vou-falar-com-meu-socio.lcdev.click/docker-compose/prometheus/`
*   **PgAdmin**: `https://vou-falar-com-meu-socio.lcdev.click/docker-compose/pgadmin/`

---

## 🔧 Troubleshooting Comum

### 1. Nginx em Loop de Reinicialização
**Sintoma**: `socio-nginx` fica reiniciando (`Restarting`).
**Causa Provável**: Certificados SSL não encontrados.
**Solução**:
*   Verifique os logs: `docker-compose logs nginx`
*   Se o erro for "cannot load certificate", refaça o passo 3 (Configuração de DNS e SSL).

### 2. Erro de Conexão com Banco de Dados
**Sintoma**: Backend falha ao iniciar ou dá erro de conexão.
**Causa**: Postgres ainda não estava pronto.
**Solução**: O `depends_on: service_healthy` deve prevenir isso, mas se ocorrer, verifique os logs do banco:
```bash
docker-compose logs postgres
```

### 3. Erro 502 Bad Gateway no Navegador
**Sintoma**: Nginx responde com 502.
**Causa**: O serviço upstream (Frontend ou Backend) está fora do ar.
**Solução**:
*   Verifique se os containers `socio-frontend` e `socio-backend` estão rodando: `docker-compose ps`
*   Verifique os logs do serviço que falhou.

### 4. Erros de Permissão em Volumes
**Sintoma**: Containers de banco de dados ou grafana falham ao criar arquivos.
**Solução**:
Ajuste as permissões das pastas de volume locais:
```bash
sudo chown -R 1000:1000 volumes/
```

## 🧹 Manutenção

### Atualizar Aplicação
Para atualizar o código do Frontend ou Backend:
1.  `git pull`
2.  `docker-compose up -d --build backend frontend` (Reconstrói apenas os serviços alterados).

### Ver Logs em Tempo Real
```bash
docker-compose logs -f --tail=100
```
Ou de um serviço específico:
```bash
docker-compose logs -f backend
```

### Parar Tudo
```bash
docker-compose down
```
Para remover volumes (CUIDADO: Apaga dados do banco!):
```bash
docker-compose down -v
```
