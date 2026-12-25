# Reconstrução em três repositórios (Go, React/Next.js, Terraform/AWS) — plano

> **Status (2026-12-25): em execução.** Fase 1 (domínio puro em Go) portada em `global-alerts-api`; o resto não começou. Premissas marcadas com **(a confirmar)** precisam de uma resposta antes da fase indicada.

**Objetivo:** reconstruir o Global Alerts seguindo a recomendação da organização: backend e frontend em repositórios separados, mais um repositório de infraestrutura. Este repositório (`alert-state-machine`) fica como **referência executável** até a paridade e depois é arquivado.

## Decisões já tomadas

| Assunto | Decisão | Origem |
|---|---|---|
| Backend | Go | pedido do usuário |
| Frontend | React com Next.js | pedido do usuário |
| Infraestrutura | Terraform na AWS | pedido do usuário |
| Repositórios | `granados-lucas/global-alerts-api`, `global-alerts-web`, `global-alerts-infra` (privados, vazios, criados em 2026-12-25) | pedido do usuário |
| Nuvem e orquestração | AWS, EKS (Kubernetes), conta ainda não existe | pedido do usuário, 2026-12-25 |
| Banco | DynamoDB no lugar de PostgreSQL | pedido do usuário, 2026-12-25; **ver o risco abaixo** |
| Reescrever, não refatorar aqui | O domínio e os casos de uso em TypeScript seriam descartados; refatorá-los aqui seria trabalho perdido | análise |

## Escolhas propostas (a confirmar; o usuário disse "tanto faz" para Go)

- **API:** Go, `net/http` com `chi`, `pgx` e `sqlc` para consultas tipadas, `goose` para migrações, `slog` para logs, `prometheus/client_golang` para métricas. Contrato **OpenAPI primeiro** (arquivo versionado no repositório da API).
- **Web:** Next.js (App Router) e React 19, Tailwind 4, `@xyflow/react`. Sem acesso a banco. Fala com a API por um cliente gerado do OpenAPI e repassa o cabeçalho de identidade do SSO.
- **Infra (AWS):** EKS (api, web, avaliador de combinações e reconciliador como Deployment/CronJob), AWS Load Balancer Controller com TLS, ECR, DynamoDB, Secrets Manager, CloudWatch, estado do Terraform em S3 com trava. Região, contas por ambiente e SSO na frente do balanceador: **(a confirmar na fase 6; a conta AWS ainda não existe)**.

## O que já existe e vale reaproveitar

- `reconstrucao/` (14 documentos): produto, regras de negócio, banco, API, integrações, telas, testes e plano de construção, sem depender do código. É a especificação.
- `drizzle/0000` a `0008`: SQL do esquema, incluindo o trigger de `audit_log` só de inserção e as colunas das combinações. Base das migrações do Go.
- `simulator/`: só usa HTTP, não importa código da aplicação, tem oráculo independente e cenários (carga, silêncio, reconciliação, combinações, outras fontes). É o **teste de aceite** do backend Go, sem mudança.
- `src/components`, `src/app` e `docs/design.md`: base para portar a interface.
- Testes TypeScript (341): servem de lista de casos a portar para testes em tabela em Go.

## Estrutura dos repositórios

- **`global-alerts-api`:** `cmd/api`, `cmd/evaluator`, `cmd/reconciler`; `internal/domain` (máquina de estados, combinações, saúde, silêncio: puro, sem I/O); `internal/providers/{datadog,cloudwatch,appdynamics,generic}`; `internal/service` (recebe o banco por parâmetro); `internal/http`; `migrations/`; `openapi/openapi.yaml`; `simulator/` (copiado deste repositório); `Dockerfile`.
- **`global-alerts-web`:** `src/app`, `src/components`, `src/api` (cliente gerado); `Dockerfile`.
- **`global-alerts-infra`:** `modules/` (rede, banco, serviço ECS, segredos, observabilidade), `envs/<ambiente>/`, pipelines. Os `Dockerfile` ficam nos repositórios das aplicações.

## Lacunas do contrato atual (fase 0 confirma lendo cada página)

Hoje 14 das 17 páginas leem o banco direto (`listAlerts(database())`). A API tem 23 rotas, quase todas de escrita ou listagem. Provavelmente faltam endpoints de leitura para: detalhe de aplicação (`/applications/[name]`), tela `/status`, grafo da máquina de estados (a tabela de estados é dado único), mudanças recentes e páginas `/docs`. As rotas existentes que o Go deve reproduzir sem mudar o comportamento: `alerts` (+ mute, unmute, remediations), `applications`, `combinations` (+ automations, evaluate), `journeys` (+ applications), `reconciliation`, `mute-operations` (+ recover), `webhooks`, `health` (+ live), `metrics`.

## Fases

Cada fase termina com um critério conferível. Não avançar sem conferir.

**Fase 0: Contrato.** Escrever `openapi.yaml` com as rotas atuais e os endpoints de leitura que faltam. Decidir onde vivem os `/docs` (recomendado: no repositório web). **Aceite:** OpenAPI valida; cada página do original mapeada para endpoints; revisão pelo usuário.

**Fase 1: Domínio puro em Go.** Máquina de estados, combinações (`and`, `or`, `at_least`, duração), saúde (pior estado com rebaixamento por prioridade, índice ponderado), silêncio (1 min a 7 dias). **Aceite:** testes em tabela portados dos TypeScript; `reconstrucao/02`, cenários 10 e de combinações.

**Fase 2: Banco e ingestão.** Começa pelo teste de viabilidade do DynamoDB (seção acima). Esquema a partir de `drizzle/` (modelo de dados, não SQL, se DynamoDB); ingestão idempotente e serializada por alerta (`FOR UPDATE`); auditoria com ator. **Aceite:** `reconstrucao/11`, cenários 1 a 9, 38 e 40, contra o banco real nos testes (DynamoDB Local ou PostgreSQL), sem simulação.

**Fase 3: Webhook e provedores.** Webhook único, autenticação por cabeçalho e Basic, adaptadores genérico, Datadog, CloudWatch (confirmação do SNS) e AppDynamics. **Aceite:** cenários 14 a 20.

**Fase 4: Jornadas, alertas, remediação.** CRUD de jornadas e alertas, mapa, remediação com allowlist, `env:NOME` e limite de concorrência. **Aceite:** cenários 11 a 13, 21 a 25, 39. **Primeiro marco:** o `simulator` (perfil `run`) termina com `OK: the main application matches the oracle` contra a API Go.

**Fase 5: Silêncio, reconciliação, combinações, observabilidade.** Silêncio atômico com recuperação, reconciliação, avaliador de combinações como processo próprio, `/health`, `/api/metrics`. **Aceite:** cenários 26 a 37 e 41; cenário de combinações do simulador com 0 divergências; 10 avaliações simultâneas da mesma combinação geram 1 transição.

**Fase 6: Infra.** Módulos Terraform (VPC, EKS, DynamoDB, ECR, segredos, observabilidade) e pipeline (lint, testes, build, plan; apply só com aprovação). **Aceite:** `terraform plan` limpo em um ambiente de homologação. Nenhum `apply` sem autorização específica (gera custo).

**Fase 7: Web (em paralelo a partir da fase 0).** Portar as 17 telas contra o cliente gerado, primeiro com dados simulados e depois contra a API Go. **Aceite:** telas conferidas num navegador real contra a stack Docker, incluindo 390 px sem rolagem horizontal.

**Fase 8: Paridade e corte.** Rodar os dois lados com o simulador, comparar, validar com ferramentas reais em homologação (pendência já existente em `PRODUCT.md`) e arquivar este repositório.

## Risco da escolha do DynamoDB (decidir na fase 2, com um teste de viabilidade)

O original depende de recursos relacionais: transação com trava de linha (`FOR UPDATE`) por alerta e por combinação, `audit_log` só de inserção garantido por trigger, junções e agregações para o mapa de jornadas e a saúde, busca de alertas por texto e paginação por cursor. No DynamoDB cada um vira um desenho próprio:

- **Idempotência e ordem por alerta:** escrita condicional com número de versão e `TransactWriteItems` (limite de 100 itens por transação).
- **Auditoria imutável:** sem trigger; usar política IAM que nega `UpdateItem` e `DeleteItem` na tabela de auditoria, mais DynamoDB Streams.
- **Mapa de jornadas e saúde:** sem junção nem `GROUP BY`; contadores por aplicação mantidos na escrita, ou consultas por índice secundário global.
- **Busca por texto em alertas:** o DynamoDB não faz; exige filtro em memória sobre um índice ou um serviço de busca.
- **Consistência:** leituras são eventualmente consistentes por padrão; as que alimentam decisões precisam pedir consistência forte.

Recomendação: antes de portar a ingestão (fase 2), fazer um teste de viabilidade de 1 a 2 dias com o fluxo mais difícil (webhook concorrente no mesmo alerta, com auditoria e avaliação de combinação). Se não passar nos critérios abaixo, usar Aurora PostgreSQL, que mantém o esquema atual. **Critérios:** 10 eventos simultâneos no mesmo alerta geram 1 transição e 1 auditoria; 10 avaliações simultâneas da mesma combinação geram 1 transição; o mapa de 50 aplicações e 300 alertas carrega em menos de 1 s.

## Riscos

- Reescrita reintroduz bugs já corrigidos (a revisão final das combinações achou 3 importantes). Mitigação: portar testes e rodar o simulador a cada fase.
- Mudanças de regra feitas neste repositório durante a reescrita precisam ser replicadas no Go. Mitigação: congelar regras novas até a fase 4, ou registrá-las em `reconstrucao/`.
- 14 páginas deixam de ler o banco direto: mais chamadas HTTP e possível lentidão. Mitigação: endpoints agregados por tela (um por página), definidos na fase 0.
- Concorrência (trava de linha, idempotência, ordem por alerta) é a parte mais difícil de portar. Mitigação: a fase 2 inclui teste concorrente contra o banco real.

## Não validado e fora do escopo deste plano

- Nenhuma das fontes reais (Datadog, CloudWatch, AppDynamics) foi testada com ferramentas reais, nem no original.
- Autenticação: o SSO continua na frente da aplicação (cabeçalho `AUTH_USER_HEADER`); autorização por papel continua pós-MVP.
- Prazo e custo da AWS não foram estimados.
