# Redes Docker na VPS — como o Chatwoot encaixa com n8n, Evolution e Postgres

Documento interno: explica **por que** usamos certas redes e hostnames, alinhado à nossa VPS (Postgres do stack n8n, Redis `redis-proverchat`, NPM).

Relacionado: [chatwoot-vps-docker-hybrid.md](./chatwoot-vps-docker-hybrid.md).

---

## 1. Ideia básica (sem jargão a mais)

- Cada **container** é como um “computador pequeno” isolado.
- Dentro dele, **`localhost` / `127.0.0.1`** é **ele próprio**, não a VPS inteira nem outro container.
- Para um container falar com outro por **nome** (ex.: `postgres`), os dois precisam estar na **mesma rede Docker** (ou numa configuração avançada equivalente). O Docker fornece **DNS interno** com o nome do container (e às vezes aliases definidos no Compose).

Se estiverem em **redes diferentes**, o nome **não resolve** — aí entram alternativas (IP interno, gateway do host `172.17.0.1`, publicar porta no host, etc.), que são **segundo plano** quando acertamos a rede certa.

---

## 2. O nosso desenho (referência)

Valores concretos dependem do `docker network ls` / `docker inspect` na altura; o padrão que validámos foi:

| Container / serviço | Papel | Rede relevante |
|---------------------|--------|----------------|
| **`n8n-production-postgres-1`** | PostgreSQL (várias bases: n8n, Evolution, Chatwoot, …) | **`n8n-production_n8n_network`** — DNS interno inclui alias **`postgres`**. |
| **`n8n-production-n8n-1`** | n8n | **`n8n-production_n8n_network`** (+ rede do NPM, para proxy). |
| **`evolution-api-v2-evolution-api-1`** | Evolution API | Várias redes, incluindo **`n8n-production_n8n_network`**, para alcançar o **mesmo Postgres** por hostname interno. |
| **`redis-proverchat`** | Redis | Originalmente só **`bridge`**; para o Chatwoot ligou-se também a **`n8n-production_n8n_network`** (`docker network connect …`). |
| **Chatwoot** (`rails` / `sidekiq`) | App | Deve usar **`n8n-production_n8n_network`** como rede principal para falar com **`postgres`** e **`redis-proverchat`** por **nome**. |
| **`nginx-proxy-manager-app-1`** | NPM | Rede própria; o browser chega ao HTTPS aqui. O NPM encaminha para **IP da VPS / gateway Docker** e **porta** onde o Rails expõe (ex.: `172.17.0.1:3000`). |

Ou seja: **n8n** e **Evolution** falam com o Postgres porque estão na **mesma rede** que o container do Postgres e usam host **`postgres`** (ou nome completo) na porta **5432**. O Chatwoot **pode e deve** seguir o **mesmo padrão**: mesma rede + **base e utilizador próprios** (`chatwoot` / `chatwoot_production`), sem misturar schema com n8n ou Evolution.

---

## 3. Por que não insistir só em `127.0.0.1` entre containers

- **`127.0.0.1` dentro do Chatwoot** = o próprio container Chatwoot, **não** o Redis nem o Postgres.
- Redis publicado como **`127.0.0.1:6379`** no **host** atinge “só a máquina Linux” nesse endereço; **outros containers** nem sempre conseguem o mesmo caminho de forma fiável. Daí a solução: **Redis na mesma rede nomeada** que o Chatwoot + URL `redis://redis-proverchat:6379/…`.

Postgres com **`0.0.0.0:5432`** no host permite às vezes planos B via **`172.17.0.1:5432`** a partir da `bridge`; na nossa arquitetura o caminho **preferido** é **`postgres:5432`** na rede **`n8n-production_n8n_network`**.

---

## 4. Redis: base lógica `/0` vs `/1`

Numa mesma instância Redis, `…/0`, `…/1`, … são **compartimentos lógicos** (databases numeradas). Podemos apontar o Chatwoot para **`/1`** para não colidir com chaves antigas em **`/0`** (ex.: stack anterior), desde que a URL use o índice certo, por exemplo:

`redis://redis-proverchat:6379/1`

(Com password: `redis://:SENHA@redis-proverchat:6379/1`.)

---

## 5. Variáveis de ambiente (conceito)

No `.env` do Chatwoot (nomes exactos no `.env.example` oficial):

- **Postgres:** `POSTGRES_HOST=postgres`, `POSTGRES_PORT=5432`, utilizador e base do Chatwoot.
- **Redis:** `REDIS_URL` com host **`redis-proverchat`** e índice **`/1`** se for essa a política acordada.

O NPM e o `FRONTEND_URL` tratam do **URL público**; redes Docker tratam de **como os containers se encontram por dentro**.

---

## 6. Comandos úteis (só leitura / inspeção)

**Listar, para cada container, em que redes está:**

```bash
docker ps -a --format "{{.Names}}" | while read -r c; do
  printf '%s -> ' "$c"
  docker inspect "$c" --format '{{range $k, $_ := .NetworkSettings.Networks}}{{$k}} {{end}}'
  echo
done
```

**Ligar um container existente a uma rede extra** (exemplo já usado para o Redis):

```bash
docker network connect n8n-production_n8n_network redis-proverchat
```

**Confirmar redes do Redis:**

```bash
docker inspect redis-proverchat --format '{{json .NetworkSettings.Networks}}'
```

---

## 7. Resumo numa frase

**Mesma rede Docker que o Postgres + Redis acessíveis por nome + base dedicada ao Chatwoot** = mesmo padrão que n8n e Evolution usam para chegar ao PostgreSQL; o Chatwoot não é exceção, só precisa do **compose** e do **`.env`** coerentes com isso.

---

## Histórico

| Data | Notas |
|------|--------|
| 2026-05-13 | Criação do documento com base no levantamento da VPS (rede n8n, Postgres, Redis, NPM). |
