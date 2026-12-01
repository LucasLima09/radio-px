# Radio PX

Rádio comunicador push-to-talk: os usuários entram em canais, seguram o botão
para falar e todos do canal ouvem a fala em fila. A central também acompanha a
posição dos motoristas a partir dos **Orbits**, beacons BLE que transmitem um
sinal assinado com id, hora e localização.

O repositório reúne três aplicações:

| Pasta | O que é | Stack |
|-------|---------|-------|
| [`backend/`](backend) | API REST + WebSocket, fila de áudios, Orbits e painel embutido | Go, chi, PostgreSQL, JWT |
| [`front_mobile/`](front_mobile) | App do usuário (canais, fala, perfil, Orbits) | Flutter |
| [`admin_vue/`](admin_vue) | Painel administrativo servido em `/admin` | Vue 3, Vite, Pinia, Leaflet |

## Como funciona

- **Canais e fala**: o app abre um WebSocket em `/ws`, entra no canal e envia
  cada fala como um áudio (`clip_start` → bytes → `clip_end`). A central guarda
  os áudios numa fila em memória por canal e avisa os participantes
  (`clip_new`, `recording_start`, `peer_joined`...). Quem entra depois ainda
  recebe as falas recentes, dentro do tempo e do tamanho configurados.
- **Orbits e localização**: o Orbit transmite por BLE um sinal assinado com
  Ed25519. O app de quem passa perto confere a assinatura e repassa o sinal à
  central (com fila offline), que confere de novo com `ORBIT_PUBLIC_KEY`. Não há
  cadastro: o primeiro sinal válido cria o Orbit. A hora usada é a do sinal e
  da central, não a do celular.
- **Painel admin**: visão geral, mapa ao vivo, usuários, canais, histórico de
  posições e Orbits. Detalhes em [`backend/ADMIN.md`](backend/ADMIN.md).

## Pré-requisitos

- Docker e Docker Compose (caminho mais simples para o backend)
- Go 1.26+ (build local e simulador de Orbit)
- Node.js 20+ e npm (painel)
- Flutter com Dart SDK 3.12+ (app)
- Linux com BlueZ, apenas para o simulador de Orbit

## Começando

### 1. Backend

```bash
cd backend
cp .env.example .env   # ajuste JWT_SECRET, ORBIT_PUBLIC_KEY, ADMIN_USER_IDS
make web               # compila o painel Vue que vai embutido no binário
make dev               # Postgres + API com hot reload (Air) em :8080
```

As migrations rodam sozinhas na subida da API. Confira com
`curl http://localhost:8080/health`.

Outros comandos úteis (`make help` lista todos):

| Comando | Ação |
|---------|------|
| `make up` / `make down` | sobe em segundo plano / derruba os containers |
| `make logs` | acompanha os logs |
| `make psql` | abre o `psql` no banco |
| `make reset-db` | apaga o volume do banco e recria tudo |
| `make build` | gera `bin/radio-px` localmente |
| `make orbit-sim` | gera o simulador de Orbit em `bin/orbit-sim` |
| `make fmt` / `make vet` | formatação e análise estática |

### 2. Painel admin

O painel já é servido pelo backend em `http://localhost:8080/admin`. Para
desenvolver com hot reload:

```bash
cd admin_vue
npm install
npm run dev     # http://localhost:5173/admin/
npm run test    # vitest
```

Para liberar o acesso, defina `ADMIN_USER_IDS` com o UUID da sua conta ou
altere o `role` dela para `admin` (veja [`backend/ADMIN.md`](backend/ADMIN.md)).

### 3. App mobile

```bash
cd front_mobile
flutter pub get
flutter run --dart-define=SERVER_URL=http://<ip-da-maquina>:8080
flutter test
```

O endereço do `SERVER_URL` é aplicado na instalação; depois ele pode ser
trocado no app em **Configurar servidor**. Mais detalhes da arquitetura em
[`front_mobile/README.md`](front_mobile/README.md).

### 4. Simulando um Orbit

```bash
cd backend
make orbit-sim
./bin/orbit-sim                          # mostra a chave pública e começa a transmitir
./bin/orbit-sim -lat -28.45 -lng -52.19  # transmite outra posição
./bin/orbit-sim -forge                   # assinatura falsa: o app deve ignorar
./bin/orbit-sim -dry-run                 # só mostra um sinal, sem transmitir
```

Copie a chave pública exibida para `ORBIT_PUBLIC_KEY` no `.env` e reinicie a API.

## Configuração do backend

| Variável | Padrão | Descrição |
|----------|--------|-----------|
| `HTTP_PORT` | `8080` | porta HTTP |
| `DATABASE_URL` | — | conexão PostgreSQL |
| `JWT_SECRET` | — | segredo dos tokens (mínimo 16 caracteres) |
| `ACCESS_TOKEN_TTL` | `15m` | validade do access token |
| `REFRESH_TOKEN_TTL` | `168h` | validade do refresh token |
| `ADMIN_USER_IDS` | — | UUIDs com acesso ao painel, separados por vírgula |
| `ORBIT_PUBLIC_KEY` | — | chave pública Ed25519 (base64) dos Orbits |
| `CLIP_TTL` | `20m` | tempo que um áudio fica disponível no canal |
| `CLIP_MAX` | `200` | máximo de áudios na fila de um canal |
| `CLIP_MAX_BYTES` | `5242880` | tamanho máximo de um áudio |
| `CLIP_MAX_QUEUE_BYTES` | `67108864` | memória total da fila de um canal |

## API

Todas as rotas ficam em `/api/v1`. As autenticadas usam
`Authorization: Bearer <access_token>`.

| Método | Rota | Descrição |
|--------|------|-----------|
| `POST` | `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` | autenticação |
| `GET` / `PATCH` | `/profile` | perfil do usuário |
| `GET` / `POST` | `/channels` | lista e cria canais |
| `GET` | `/channels/{id}` | detalhes do canal |
| `POST` | `/channels/{id}/join` | entra no canal (com senha, quando houver) |
| `POST` | `/locations` | repassa sinais de Orbits recebidos pelo app |
| `GET` | `/orbits` | chave pública e nomes dos Orbits conhecidos |
| `*` | `/admin/*` | rotas do painel (exigem admin) |
| `GET` | `/ws` | WebSocket dos canais |
| `GET` | `/health` | verificação de saúde |

## Estrutura do backend

```
backend/
├── cmd/
│   ├── server/          ponto de entrada da API
│   └── orbit-sim/       simulador de Orbit via BLE (BlueZ)
├── internal/
│   ├── domain/          entidades e contratos (user, channel, location, orbit, admin)
│   ├── application/     casos de uso (auth, channel)
│   └── infrastructure/  HTTP, WebSocket, Postgres, JWT, config e painel embutido
└── migrations/          migrations SQL embutidas no binário
```

## Produção

O `Dockerfile` tem um estágio `runner` com o binário estático em uma imagem
`scratch`:

```bash
cd backend
make web
docker build --target runner -t radio-px .
docker run -p 8080:8080 --env-file .env radio-px
```

Use um `JWT_SECRET` forte e próprio. Não reutilize o valor de desenvolvimento.
