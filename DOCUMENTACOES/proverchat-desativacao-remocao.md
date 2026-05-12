# Desativar ou remover ProverChat / Atendechat — liberar URL para Chatwoot

Este guia está alinhado aos manuais em `W:\Documentos\ProverChat`, em especial o fluxo **PM2 + Docker (Redis) + PostgreSQL + Nginx Proxy Manager** descrito em `DOCUMENTOS/Descobertas/vps-installation-manual.md`.

**Objetivo:** parar o sistema atual que ocupa **porta 3000** (e possivelmente **8080** na API), liberar **`chat.provertech.com.br`** no NPM para o Chatwoot, e opcionalmente remover vestígios (banco, código, uploads).

---

## O que o manual indica que está a correr

| Componente | Identificação típica |
|------------|----------------------|
| **Painel (URL do chat)** | PM2 `proverchat-frontend` — `serve` na porta **3000** (é o que o NPM costuma proxyar para `chat.provertech.com.br`). |
| **API** | PM2 `proverchat-api` — backend Node na porta do `.env` (ex.: **8080**). |
| **Redis** | Contentor Docker **`redis-proverchat`** (`redis:7-alpine`, muitas vezes `127.0.0.1:6379`). |
| **PostgreSQL** | Base **`proverchat_dev`** no Postgres já existente (ex.: contentor `n8n-production-postgres-1`). |
| **Código** | Pasta tipo **`~/proverchat`** ou **`/root/proverchat`** (clone Git). |

Se a instalação tiver sido feita com o **instalador Atendechat** (`instalador-atendechat.md`), o menu pode ter opção de **eliminar instância** (Redis, Nginx em ficheiros, base, pasta, PM2). Na VPS com **NPM** em vez de Nginx em ficheiros, o fluxo costuma ser o mesmo em PM2 + Redis + DB, ajustando o proxy à mão.

---

## Fase A — Só desativar (reversível; liberta portas e URL no NPM)

Fazer na VPS por SSH.

### A.1 Parar processos PM2

```bash
pm2 status
```

Parar (mantém entradas no PM2; podes voltar a `start`):

```bash
pm2 stop proverchat-api
pm2 stop proverchat-frontend
pm2 save
```

Confirmar que **nada** escuta na **3000** e na porta da API:

```bash
ss -tlnp | grep -E ':3000|:8080'
```

*(Ajusta `8080` se no teu `.env` do backend estiver outra `PORT`.)*

### A.2 Nginx Proxy Manager

1. Abrir o **Proxy Host** de `chat.provertech.com.br`.
2. **Opção conservadora:** desativar o host (“Disable”) até o Chatwoot estar pronto — evita apontar para serviço parado.
3. **Opção quando Chatwoot estiver no ar:** editar o **Forward Port** / destino para o novo serviço (continua a ser comum usar **3000** no host se o Rails do Chatwoot mapear `127.0.0.1:3000:3000`).

**Não** remover ainda o certificado SSL se fores reutilizar o mesmo domínio no mesmo host.

### A.3 Redis e Postgres nesta fase

- **Não** apagar o contentor **`redis-proverchat`** se fores **reutilizar o mesmo Redis** para o Chatwoot. Ajusta o Chatwoot para outro **índice lógico** Redis (ex.: `redis://.../1`) se quiseres isolar chaves do antigo stack, ou mantém política interna acordada.
- **Não** é obrigatório apagar a base **`proverchat_dev`** só para “desativar”; o Chatwoot deve usar **outra base** (ex. `chatwoot_production`).

Com isto, o URL deixa de servir o painel antigo e as **portas ficam livres** para o novo stack.

---

## Fase B — Remoção completa (após backup; irreversível nos dados)

Só depois de **backup** (`pg_dump` da `proverchat_dev` e cópia de pastas de uploads se existirem no projeto).

### B.1 Remover processos PM2

```bash
pm2 delete proverchat-api
pm2 delete proverchat-frontend
pm2 save
```

### B.2 (Opcional) Parar e remover Redis dedicado ao ProverChat

**Atenção:** só se **nenhum** outro serviço na VPS usar esse Redis. Se o Chatwoot for usar este mesmo contentor, **não** removes o contentor — apenas deixas de apontar o ProverChat para ele.

```bash
docker stop redis-proverchat
docker rm redis-proverchat
```

### B.3 (Opcional) Eliminar base PostgreSQL

Dentro do contentor Postgres (adaptar utilizador/senha/nome do contentor ao teu ambiente):

```bash
docker exec -e PGPASSWORD='SENHA' -it n8n-production-postgres-1 \
  psql -U UTILIZADOR_ADMIN -d postgres -c "DROP DATABASE proverchat_dev;"
```

*(Se houver ligações ativas, pode ser necessário terminar sessões ou usar `WITH (FORCE)` em versões recentes do Postgres — consultar doc Postgres se falhar.)*

### B.4 (Opcional) Remover código e artefactos

```bash
# Exemplo — confirma o caminho real na VPS
rm -rf ~/proverchat
# ou
# rm -rf /root/proverchat
```

Se existirem pastas de **mídia/uploads** fora do repo (definidas no backend), remove-las só após backup.

### B.5 NPM

- Remover ou desativar **Proxy Hosts** só usados por esta stack (ex.: subdomínio da API `chatapi.*` ou `api.*` se não servirem mais).
- Manter ou recriar **`chat.provertech.com.br`** para o Chatwoot.

---

## Referência: instalador Atendechat (se tiver sido esse o caminho)

Em `DOCUMENTOS/Descobertas/instalador-atendechat.md`, o menu interativo menciona:

- **Opção 2** — Eliminar instância (Redis, Nginx, base, pasta em `/home/deploy/<instância>`, PM2).
- **Opção 3 / 4** — Bloquear / desbloquear com `pm2 stop` / `pm2 start` no backend.

Se tiveres ainda o pacote do instalador na VPS, podes usar a opção de remoção **desde que** revises o que apaga (Nginx em ficheiros vs. a tua realidade com **NPM**).

---

## Checklist antes de subir o Chatwoot

- [ ] `pm2 stop` ou `delete` nos processos `proverchat-*`
- [ ] Porta **3000** (e porta da API antiga) livres
- [ ] NPM: `chat.provertech.com.br` desativado ou já a apontar para o destino Chatwoot
- [ ] Postgres: base **nova** para Chatwoot; decisão tomada sobre `proverchat_dev` (manter backup / dropar)
- [ ] Redis: contentor mantido para Chatwoot **ou** URL Redis definida no `.env` do Chatwoot
- [ ] `curl -I http://127.0.0.1:3000/api` (ou rota equivalente) após o Chatwoot estar no ar

---

## Histórico

| Data | Notas |
|------|--------|
| 2026-05-13 | Documento criado com base em `vps-installation-manual.md` e `instalador-atendechat.md` em ProverChat. |
