# Automação de Infraestrutura

Utilizamos um container utilitário (`socio-infra-tools`) para executar tarefas administrativas sem poluir o host com dependências.

## Scripts Disponíveis

Os scripts de automação foram movidos para uma estrutura mais organizada:
- **Scripts Shell**: `poc-infra/scripts/`
- **Configuração do Container**: `poc-infra/infra-tools/`

### 1. `create_dns_record.sh`
Atualiza ou cria um registro DNS tipo A no Route53 apontando para o IP público atual.
- **Uso**: `/scripts/create_dns_record.sh <dominio>`

### 2. `create_ssl_cert.sh`
Gera certificados SSL (Let's Encrypt) para o domínio e wildcard (`*.dominio`) usando desafio DNS via Route53.
- **Uso**: `/scripts/create_ssl_cert.sh <dominio>`

### 3. `entrypoint.sh`
Orquestrador localizado em `poc-infra/infra-tools/entrypoint.sh` que roda os dois scripts acima em sequência.

## Como Executar

O container de ferramentas usa o profile `tools` do Docker Compose, então ele não sobe por padrão.

### Rodar Automação Completa (DNS + SSL)
```bash
DOMAIN_NAME=vou-falar-com-meu-socio.lcdev.click docker-compose --profile tools up --build infra-tools
```
*Nota: A flag `--build` é recomendada na primeira execução para garantir que a imagem seja construída com a arquitetura correta (x86_64 ou ARM64).*

Isso irá:
1. Detectar a arquitetura da CPU e baixar o AWS CLI correto.
2. Subir o container.
3. Atualizar o DNS no Route53.
4. Gerar os certificados.
5. Salvar os certificados no volume compartilhado com o Nginx (`./volumes/nginx/certs`).
6. Encerrar o container.

### Rodar Script Específico
```bash
docker-compose --profile tools run --rm infra-tools /scripts/create_dns_record.sh sub.dominio.com
```
