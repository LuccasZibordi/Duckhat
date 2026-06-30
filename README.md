# DuckHat

![Status](https://img.shields.io/badge/status-active-brightgreen)
![Frontend](https://img.shields.io/badge/frontend-Flutter-54C5F8)
![Backend](https://img.shields.io/badge/backend-Spring_Boot-6DB33F)
![Database](https://img.shields.io/badge/database-MySQL-4479A1)

> Plataforma academica de agendamento de servicos, conectando aplicativo mobile, API REST e banco de dados para gerenciar clientes, estabelecimentos, catalogo, chat, agenda e notificacoes.

---

## Stacks & Ferramentas

- **Front-end:** Flutter + Dart
- **Back-end:** Java 17, Spring Boot, Spring Security, JWT, Spring Data JPA
- **Banco de dados:** MySQL 8.4
- **Ambiente local:** Docker Compose + Adminer
- **Testes:** Flutter Test, Maven Surefire, H2
- **Documentacao:** Markdown + diagramas e materiais em `docs/`

---

## Funcionalidades

- **Autenticacao:** cadastro, login e recuperacao de senha
- **Cliente:** busca de servicos, agendamento, agenda e chat
- **Estabelecimento:** perfil publico, servicos, disponibilidade e agenda
- **Catalogo:** pesquisa por categoria, termo, endereco, CEP ou localizacao
- **Comunicacao:** conversas entre cliente e prestador
- **Notificacoes:** feed e preferencias de notificacao

---

## Requisitos

Antes de rodar o projeto, tenha instalado:

- **Flutter SDK** no `PATH`
- **Dart SDK** compativel com o Flutter instalado
- **Java 17**
- **Docker** e **Docker Compose**
- **Android Studio** ou outro ambiente com emulador/dispositivo configurado
- **ADB** para testes em celular fisico
- Opcional: **Git Bash** ou **WSL** para usar `backend/run-local.sh`

Portas padrao do projeto:

- **App / API Flutter:** definida por `--dart-define=API_BASE_URL`
- **Backend Spring Boot:** `http://localhost:8081`
- **MySQL:** `localhost:3307`
- **Adminer:** `http://localhost:8080`

---

## Como rodar localmente

### 1. Clonar e instalar dependencias do app

```bash
git clone https://github.com/seu-usuario/duckhat.git
cd duckhat
flutter pub get
```

### 2. Subir o banco de dados

Crie o arquivo de ambiente:

```bash
cp database/.env.example database/.env
```

Suba MySQL e Adminer:

```bash
docker compose -f database/compose.yaml --env-file database/.env up -d
```

Se quiser popular o banco com dados de desenvolvimento:

```bash
docker compose -f database/compose.yaml --env-file database/.env exec -T mysql mysql -u duckhat_user -pduckhat_pass duckhat < database/seed/001_seed_dev.sql
docker compose -f database/compose.yaml --env-file database/.env exec -T mysql mysql -u duckhat_user -pduckhat_pass duckhat < database/seed/002_seed_barbie_services.sql
docker compose -f database/compose.yaml --env-file database/.env exec -T mysql mysql -u duckhat_user -pduckhat_pass duckhat < database/seed/003_seed_plumbing_provider.sql
```

### 3. Configurar e iniciar o backend

Crie o arquivo de ambiente do backend:

```bash
cp backend/.env.example backend/.env
```

Inicie a API:

```bash
cd backend
./run-local.sh
```

Se estiver no Windows sem Git Bash/WSL, rode manualmente:

```powershell
cd backend
./mvnw.cmd spring-boot:run
```

Health check:

```text
GET http://localhost:8081/api/health
```

### 4. Rodar o app Flutter

Desktop, web ou simulador apontando para a API local:

```bash
flutter run --dart-define=API_BASE_URL=http://localhost:8081 --dart-define=DUCKHAT_LOGIN_EMAIL=login@duckhat.com --dart-define=DUCKHAT_LOGIN_PASSWORD=123456
```

No emulador Android, use `10.0.2.2`:

```bash
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8081 --dart-define=DUCKHAT_LOGIN_EMAIL=login@duckhat.com --dart-define=DUCKHAT_LOGIN_PASSWORD=123456
```

Em celular fisico via USB reverse:

```bash
adb reverse tcp:8081 tcp:8081
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8081 --dart-define=DUCKHAT_LOGIN_EMAIL=login@duckhat.com --dart-define=DUCKHAT_LOGIN_PASSWORD=123456
```

---

## Variaveis importantes

### Backend

- `SERVER_PORT`: porta da API
- `SPRING_DATASOURCE_URL`: conexao com o MySQL
- `SPRING_DATASOURCE_USERNAME`: usuario do banco
- `SPRING_DATASOURCE_PASSWORD`: senha do banco
- `JWT_SECRET`: segredo dos tokens JWT
- `APP_AUTH_RETURN_RESET_CODE`: retorna codigo de redefinicao no payload para testes locais
- `APP_EMAIL_*`: configuracoes SMTP para recuperacao de senha real

### Flutter

- `API_BASE_URL`: URL base do backend
- `DUCKHAT_LOGIN_EMAIL`: usuario de apoio para fluxos de desenvolvimento
- `DUCKHAT_LOGIN_PASSWORD`: senha de apoio para fluxos de desenvolvimento
- `GEOAPIFY_API_KEY`: chave de geocodificacao e busca externa
- `DUCKHAT_ENABLE_DEV_LOGIN`: habilita botoes de login de desenvolvimento

Exemplo com Geoapify:

```bash
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8081 --dart-define=DUCKHAT_LOGIN_EMAIL=login@duckhat.com --dart-define=DUCKHAT_LOGIN_PASSWORD=123456 --dart-define=GEOAPIFY_API_KEY=SUA_CHAVE
```

---

## Testes e validacao

Frontend:

```bash
flutter analyze
flutter test
```

Backend:

```bash
cd backend
./mvnw test
```

Checklist rapido antes de entregar:

```bash
dart format lib test
flutter analyze
flutter test
cd backend && ./mvnw test
git diff --check
```

---

## Estrutura de Pastas

```text
duckhat
|-- assets/        # imagens, fontes e icones
|-- backend/       # API Spring Boot
|-- database/      # compose, scripts init, migrations e seeds
|-- docs/          # documentacao tecnica e funcional
|-- lib/           # codigo Flutter
|-- test/          # testes automatizados do app
|-- web/           # configuracao alvo web
`-- README.md
```

---

## Fluxo recomendado de execucao

1. Subir o MySQL e o Adminer com Docker
2. Iniciar o backend Spring Boot na porta `8081`
3. Rodar o app Flutter apontando para `API_BASE_URL`
4. Testar login, busca, agendamento, chat e agenda

---

## Autores

| Nome | Funcao | GitHub |
| --- | --- | --- |
| **Miguel de Castilho Gengo** | Lider, Back-end e Banco de dados | [@Gengo250](https://github.com/Gengo250) |
| **Luccas Gomes Zibordi** | Front-end | [@LuccasZibordi](https://github.com/LuccasZibordi) |
| **Guilherme B. Mascaretti** | Documentacao | [@GuiMasca](https://github.com/GuiMasca) |
| **Bruno Vinicius Selingardi** | Front-end | [@brunoselingardi](https://github.com/brunoselingardi) |
| **Joao Vitor Bombo Guimaraes** | Banco de dados | [@JoaoVitorBomboGuimaraes](https://github.com/JoaoVitorBomboGuimaraes) |

---

## Observacoes

- O banco local padrao do projeto usa a porta `3307`
- O Adminer facilita a inspecao visual do banco em `http://localhost:8080`
- Para mudancas no schema, use novas migrations em `database/migrations`
- Para mais detalhes tecnicos do banco, consulte `database/README_DATABASE_WORKFLOW.md`
