# Chatwoot na VPS — Docker híbrido com Nginx Proxy Manager

Este guia registra o passo a passo alinhado à **nossa realidade**: VPS com **Docker**, **Nginx Proxy Manager (NPM)**, **PostgreSQL** e **Redis** já em uso, sem subir um segundo Postgres/Redis só para o Chatwoot.

Referências oficiais:

- [Deploy com Docker (produção)](https://developers.chatwoot.com/self-hosted/deployment/docker)
- [Variáveis de ambiente](https://developers.chatwoot.com/self-hosted/configuration/environment-variables)

---

## 1. Visão do cenário

| Componente | Uso |
|------------|-----|
| **Nginx Proxy Manager** | Proxy reverso público (HTTPS, domínio `chat.provertech.com.br` → host `172.17.0.1:3000` ou equivalente). |
| **PostgreSQL** | Banco já existente (ex.: container `pgvector/pgvector:pg16`); criar **banco e usuário dedicados** ao Chatwoot. |
| **Redis** | Instância já existente (ex.: `redis:7-alpine`); o Chatwoot **precisa** de Redis para filas e tempo real. |
| **Docker Compose** | Subir apenas **Rails (web)** e **Sidekiq (worker)** com imagens oficiais; **não** duplicar Postgres/Redis do template oficial se já temos os nossos. |

O Chatwoot em produção usa **PostgreSQL** como banco relacional e **Redis** para cache, filas e canais. Isso coincide com a [documentação oficial](https://developers.chatwoot.com/self-hosted/deployment/docker).

Para o desenho de **redes Docker** (mesma rede que Postgres/Redis, hostnames `postgres` / `redis-proverchat`, NPM), ver **[vps-docker-networks-and-chatwoot.md](./vps-docker-networks-and-chatwoot.md)**.

---

## 2. Pré-requisitos na VPS

- Docker e **Docker Compose v2** (`docker compose`).
- Domínio apontando para a VPS (ex.: `chat.provertech.com.br`).
- NPM publicando **80/443** e um **Proxy Host** para o Chatwoot.
- Porta **3000** no host (ou na rede Docker) disponível para o container **Rails**, onde o NPM encaminha o tráfego.

Versões mínimas sugeridas pela doc oficial: Docker ≥ 20.10.x e Compose v2 (verificar com `docker --version` e `docker compose version`).

---

## 3. Banco de dados PostgreSQL

### 3.1 Criar banco e usuário dedicados

No **mesmo** servidor PostgreSQL que já utilizamos (sem misturar com `n8n_production`, `evolution_api_v2`, etc.):

1. Criar um usuário exclusivo (ex.: `chatwoot`).
2. Criar um banco exclusivo (ex.: `chatwoot_production`).
3. Conceder permissões ao usuário apenas nesse banco.

Executar os SQLs com um superuser/admin (ajustar senhas e nomes conforme política interna):

```sql
CREATE USER chatwoot WITH PASSWORD 'SENHA_FORTE_AQUI';
CREATE DATABASE chatwoot_production OWNER chatwoot;
GRANT ALL PRIVILEGES ON DATABASE chatwoot_production TO chatwoot;
```

Para o Chatwoot criar o schema na primeira preparação, normalmente é necessário permitir privilégios no schema `public` (detalhes podem variar conforme versão do Postgres; se `db:chatwoot_prepare` falhar por permissão, revisar `GRANT` em `public` conforme mensagem de erro).

### 3.2 Conectividade a partir dos containers Chatwoot

Definir no `.env` o host alcançável **de dentro** do container Rails/Sidekiq:

- Se o Postgres estiver em **outro container na mesma rede Docker**, usar o **nome do serviço/container** como host (ex.: hostname do stack n8n, **não** `localhost` do container Chatwoot).
- Se o Postgres estiver exposto no **host** em `0.0.0.0:5432`, muitas vezes usa-se o IP do gateway da bridge (**172.17.0.1** no Linux padrão) **ou** `extra_hosts` / rede `host` — validar com `docker compose run --rm rails ping` / teste de conexão conforme nossa topologia real.

Documentar aqui o hostname/IP que **funcionou** após o teste: _______________________

---

## 4. Redis

O Chatwoot depende do Redis para Sidekiq e recursos em tempo real.

### 4.1 Rede

- **Ideal:** colocar os serviços **Rails**, **Sidekiq** e o container **Redis** na **mesma rede Docker** e usar o nome do serviço Redis como host na URL.
- Se o Redis estiver publicado apenas como `127.0.0.1:6379` no host, containers em bridge **podem** não conseguir acessar via `172.17.0.1:6379` dependendo do bind. Nesse caso: **unir à mesma rede** que o Redis ou ajustar publicação/rede conforme teste.

Documentar a `REDIS_URL` (ou variáveis equivalentes do `.env` oficial) que usamos: _______________________

---

## 5. Arquivos oficiais na VPS

Criar um diretório só para o Chatwoot (ex.: `/opt/chatwoot` ou `~/chatwoot`):

```bash
sudo mkdir -p /opt/chatwoot
sudo chown "$USER:$USER" /opt/chatwoot
cd /opt/chatwoot
```

Baixar o template de ambiente e o compose de **produção** (branch `develop` como na doc; para versão fixa, alinhar com a tag de imagem desejada):

```bash
wget -O .env https://raw.githubusercontent.com/chatwoot/chatwoot/develop/.env.example
wget -O docker-compose.yaml https://raw.githubusercontent.com/chatwoot/chatwoot/develop/docker-compose.production.yaml
```

---

## 6. Adaptar o `docker-compose.yaml`

Objetivo: manter serviços **rails** (app) e **sidekiq** (worker) [e quaisquer dependências obrigatórias que o arquivo oficial ainda liste, como `base` se existir], e **remover** ou **não subir** os serviços **postgres** e **redis** embutidos, já que usamos os nossos.

Passos:

1. Abrir `docker-compose.yaml` e identificar serviços `postgres`, `redis` (nomes podem variar levemente por versão).
2. Remover esses serviços **ou** deixá-los comentados, ajustando `depends_on` nos serviços Rails/Sidekiq para não dependerem deles.
3. Garantir que **rails** exponha a aplicação na porta que o NPM usa (ex.: mapeamento `127.0.0.1:3000:3000` no serviço web, como na doc — NPM aponta para `172.17.0.1:3000` ou IP do host na porta 3000).
4. Definir **rede Docker**: preferencialmente uma rede nomeada compartilhada com Redis/Postgres se forem acessados por nome de container.

> **Compose antigo:** se a VPS usar `docker-compose` (v1), trocar `docker compose` por `docker-compose` nos comandos abaixo.

---

## 7. Configurar o `.env`

1. Copiar valores da documentação de [environment variables](https://developers.chatwoot.com/self-hosted/configuration/environment-variables).
2. Preencher **credenciais PostgreSQL** (host, porta, usuário, senha, nome do banco) apontando para o banco **dedicado**.
3. Preencher **Redis** (`REDIS_URL` ou o conjunto de variáveis que o `.env.example` oficial indicar naquela versão).
4. Definir URL pública da instalação (ex.: `FRONTEND_URL=https://chat.provertech.com.br`) para links, e-mail e integrações corretas.
5. Configurar **SMTP** e demais variáveis obrigatórias para produção (e-mail transacional, storage, chaves de segurança `SECRET_KEY_BASE`, etc.) conforme a doc.

Atualizar **senhas** em qualquer trecho do compose que ainda referencie Postgres/Redis locais removidos (evitar valores órfãos).

---

## 8. Imagem: CE (Community) vs padrão

- **Community Edition (FOSS):** na doc, tags como `latest-ce` ou `vX.Y.Z-ce`.
- **Imagem padrão:** tags como `latest` (conteúdo pode diferir da CE).

Ajustar as tags **image:** no `docker-compose.yaml` conforme a política que adotarmos.

---

## 9. Primeira inicialização do banco

Conforme a [documentação oficial](https://developers.chatwoot.com/self-hosted/deployment/docker), usar **`db:chatwoot_prepare`** na primeira vez (não usar só `db:migrate` como primeiro passo):

```bash
cd /opt/chatwoot
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
```

Se falhar, anotar o erro (permissão Postgres, host inalcançável, Redis, variável faltando) e corrigir `.env` / rede.

---

## 10. Subir os serviços

```bash
docker compose up -d
```

Verificar:

```bash
docker compose ps
curl -I http://127.0.0.1:3000/api
```

Esperado para o `curl`: resposta **HTTP 200** (como sugerido na doc).

---

## 11. Nginx Proxy Manager (NPM)

### 11.1 Proxy Host

- **Domínio:** `chat.provertech.com.br` (ou o que estiver em uso).
- **Destino:** IP do host acessível a partir do NPM (ex.: `172.17.0.1`) e **porta 3000**, esquema **http** interno.
- **SSL:** Let's Encrypt no NPM.
- **WebSockets:** habilitar suporte a WebSocket no host (opções do NPM / “Websockets Support” conforme a versão).

### 11.2 Headers com underscore (obrigatório para a API Chatwoot)

A [documentação do Chatwoot](https://developers.chatwoot.com/self-hosted/deployment/docker) exige que o proxy não remova headers com underscore; no Nginx isso é `underscores_in_headers on;`.

No NPM, usar a aba **Advanced** (ou equivalente) do Proxy Host e incluir snippet compatível com a versão do NPM, por exemplo:

```nginx
underscores_in_headers on;
```

Se a interface gerar bloco `location` próprio, colar o snippet onde o Nginx aceitar diretivas válidas para aquele contexto (validar com “Save” e teste; em dúvida, consultar a documentação do NPM para “custom nginx configuration”).

### 11.3 Timeouts e upload

O exemplo oficial do Nginx usa `proxy_read_timeout` alto e `client_max_body_size 0` para uploads. Replicar no NPM via **Advanced** se houver timeouts em anexos ou conversas longas.

---

## 12. Pós-instalação

1. Acessar `https://chat.provertech.com.br` e concluir o assistente / super admin.
2. Validar canais (e-mail, widget, WhatsApp, etc.) conforme integrações que formos usar.
3. Registrar neste documento qualquer desvio (porta, rede, nomes de serviço) que tenha sido necessário na nossa VPS.

---

## 13. Atualização (upgrade)

Conforme a doc:

```bash
cd /opt/chatwoot
# Ajustar tag de imagem no compose se não usarmos rolling latest
docker compose pull
docker compose up -d
docker compose run --rm rails bundle exec rails db:chatwoot_prepare
```

O `db:chatwoot_prepare` aplica migrações necessárias após atualizar imagens.

---

## 14. Console Rails (manutenção)

Exemplo da doc (nome do container pode variar; conferir com `docker ps`):

```bash
docker exec -it <nome_do_container_rails> sh -c 'RAILS_ENV=production bundle exec rails c'
```

Ou o comando com `$(basename $(pwd))-rails-1` da doc, se o nome do projeto/pasta bater com o prefixo gerado pelo Compose.

---

## 15. Checklist rápido

- [ ] Usuário e banco PostgreSQL **dedicados** ao Chatwoot  
- [ ] `.env` com URL pública correta (`https://chat.provertech.com.br`)  
- [ ] Redis acessível dos containers Rails/Sidekiq  
- [ ] `docker-compose.yaml` sem Postgres/Redis duplicados; redes corretas  
- [ ] `db:chatwoot_prepare` executado com sucesso  
- [ ] `docker compose up -d` e `curl` em `/api` OK  
- [ ] NPM com SSL, WebSockets e `underscores_in_headers on`  
- [ ] SMTP e segredos de produção configurados  

---

## 16. Histórico de alterações neste documento

| Data | Autor | Notas |
|------|--------|--------|
| 2026-05-12 | — | Versão inicial baseada na doc oficial e na infraestrutura descrita (NPM, Docker, Postgres, Redis existentes). |

---

*Documento gerado para uso interno. Ajustar caminhos, nomes de banco e rede conforme a configuração real validada na VPS.*
