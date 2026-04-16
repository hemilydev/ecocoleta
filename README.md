# EcoColeta ♻️

Plataforma web para solicitação, agendamento e rastreamento de coletas de materiais recicláveis.

> Projeto Integrador de Módulo — ADS 4º Período · PUC Goiás · 2026/1

---

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Frontend | React 18 + TailwindCSS + Socket.io-client |
| Backend | Spring Boot 3 (Java 21) |
| Mensageria | RabbitMQ 3 |
| Banco de dados | PostgreSQL 15 |
| Tempo real | WebSocket (STOMP/SockJS) |
| Qualidade | SonarQube + JaCoCo + ESLint |
| Infraestrutura | Docker + Docker Compose |

---

## Estrutura do repositório

```
ecocoleta/
├── frontend/                  # Aplicação React
│   ├── public/
│   ├── src/
│   │   ├── assets/            # Imagens, ícones
│   │   ├── components/        # Componentes reutilizáveis
│   │   │   ├── ui/            # Design system (Button, Input, Badge...)
│   │   │   ├── StatusTimeline.jsx
│   │   │   └── SolicitacaoCard.jsx
│   │   ├── pages/             # Telas da aplicação
│   │   │   ├── Login.jsx
│   │   │   ├── NovaSolicitacao.jsx
│   │   │   ├── Acompanhamento.jsx
│   │   │   └── admin/
│   │   │       └── PainelAdmin.jsx
│   │   ├── hooks/             # Custom hooks (useWebSocket, useAuth...)
│   │   ├── services/          # Chamadas à API REST
│   │   ├── context/           # AuthContext, WebSocketContext
│   │   └── App.jsx
│   ├── .eslintrc.js
│   └── package.json
│
├── backend/                   # API Spring Boot
│   ├── src/
│   │   ├── main/java/com/ecocoleta/
│   │   │   ├── application/           # Use Cases (portas de entrada)
│   │   │   │   ├── solicitacao/
│   │   │   │   │   ├── CriarSolicitacaoUseCase.java
│   │   │   │   │   └── ListarSolicitacoesUseCase.java
│   │   │   │   ├── agendamento/
│   │   │   │   │   └── AgendarColetaUseCase.java
│   │   │   │   └── coleta/
│   │   │   │       └── AtualizarStatusUseCase.java
│   │   │   ├── domain/                # Entidades e regras de negócio
│   │   │   │   ├── Solicitacao.java
│   │   │   │   ├── Agendamento.java
│   │   │   │   ├── Coleta.java
│   │   │   │   ├── StatusColeta.java  # Enum de estados
│   │   │   │   └── events/
│   │   │   │       └── StatusAtualizadoEvent.java
│   │   │   ├── infrastructure/        # Adaptadores (Driven)
│   │   │   │   ├── persistence/
│   │   │   │   │   ├── SolicitacaoRepository.java
│   │   │   │   │   └── ColetaRepository.java
│   │   │   │   └── messaging/
│   │   │   │       └── RabbitMQPublisher.java
│   │   │   └── adapters/              # Controllers REST (Driving)
│   │   │       ├── SolicitacaoController.java
│   │   │       ├── AgendamentoController.java
│   │   │       └── AuthController.java
│   │   └── test/
│   │       └── java/com/ecocoleta/
│   │           ├── application/       # Testes unitários dos use cases
│   │           └── adapters/          # Testes de integração dos controllers
│   ├── build.gradle
│   └── Dockerfile
│
├── worker/                    # Worker Service (Consumer RabbitMQ)
│   ├── src/main/java/com/ecocoleta/worker/
│   │   ├── consumer/
│   │   │   └── StatusEventConsumer.java
│   │   └── websocket/
│   │       └── StatusWebSocketEmitter.java
│   └── Dockerfile
│
├── docs/                      # Documentação do projeto
│   ├── diagramas-c4.html      # Diagramas C4 interativos
│   ├── plano-de-testes.md
│   ├── roteiro-pitch-5min.md
│   └── figma-link.md          # Link para o protótipo no Figma
│
├── docker-compose.yml         # Sobe todo o ambiente local
├── docker-compose.test.yml    # Ambiente para testes de integração
└── README.md
```

---

## Como rodar pela primeira vez

### O que você precisa ter instalado

Apenas o **Docker Desktop** — ele já inclui o Docker Compose.

- [Download Docker Desktop](https://www.docker.com/products/docker-desktop/) (Windows, Mac ou Linux)

> Não é necessário instalar Java, Node.js, PostgreSQL ou RabbitMQ. Tudo roda dentro do Docker.

---

### Passo a passo

**1. Clone o repositório**

```bash
git clone https://github.com/seu-usuario/ecocoleta.git
cd ecocoleta
```

**2. Suba todos os serviços**

```bash
docker compose up -d --build
```

Esse comando baixa as imagens, compila o backend e o frontend, e sobe os containers. Na primeira vez pode demorar alguns minutos.

**3. Verifique se tudo está rodando**

```bash
docker compose ps
```

Todos os serviços devem aparecer com status `Up` ou `healthy`:

| Container | Status esperado |
|---|---|
| ecocoleta-postgres-1 | Up (healthy) |
| ecocoleta-rabbitmq-1 | Up (healthy) |
| ecocoleta-backend-1 | Up |
| ecocoleta-worker-1 | Up |
| ecocoleta-frontend-1 | Up |

**4. Crie o usuário de teste**

O banco começa vazio, então é necessário registrar uma conta antes de fazer login. Rode o comando abaixo no terminal:

```bash
curl -X POST http://localhost:8080/api/auth/registro \
  -H "Content-Type: application/json" \
  -d '{"email":"usuario@teste.com","senha":"123456"}'
```

No Windows (PowerShell):

```powershell
Invoke-WebRequest -Uri http://localhost:8080/api/auth/registro `
  -Method POST `
  -ContentType "application/json" `
  -Body '{"email":"usuario@teste.com","senha":"123456"}'
```

**5. Acesse o sistema**

Abra o navegador em **http://localhost:3000** e faça login com:

| Campo | Valor |
|---|---|
| E-mail | `usuario@teste.com` |
| Senha | `123456` |

---

### URLs de acesso

| Serviço | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API Backend | http://localhost:8080/api |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| RabbitMQ Management | http://localhost:15672 · usuário `guest` · senha `guest` |

---

### Parar o ambiente

```bash
docker compose down
```

Para parar e apagar os dados do banco também:

```bash
docker compose down -v
```

---

### Rodar testes (opcional)

```bash
# Testes unitários e de integração (backend)
cd backend
./gradlew test

# Relatório de cobertura (JaCoCo)
./gradlew jacocoTestReport
# Relatório em: backend/build/reports/jacoco/test/html/index.html

# Lint do frontend
cd frontend
npm run lint
```

---

## Fluxo de estados da coleta

```
Pendente → Agendado → Coletor a caminho → Em coleta → Concluído
                                                     ↘ Cancelado
```

---

## Branches

| Branch | Propósito |
|---|---|
| `main` | Código estável, pronto para entrega |
| `develop` | Integração das features |
| `feature/nome-da-feature` | Desenvolvimento de cada funcionalidade |
| `hotfix/nome-do-fix` | Correções urgentes em produção |

---

## Integrantes

| Nome |
|---|
| Gabriel Brito Falcão |
| Hemily Barbuda de Jesus Ramos |
| Sophia Eduarda Lima |
