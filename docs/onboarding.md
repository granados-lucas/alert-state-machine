# Preparação local

## Pré-requisitos

- Node.js 24 (validado com 24.22.0; `@types/node` na linha 24) e pnpm 12 (`packageManager` em `package.json`).
- No Windows, o Node aqui é gerenciado por `fnm`. Se `node` não aparecer no PATH, rode `fnm env --shell power-shell | Out-String | Invoke-Expression` na sessão.
- Docker (Compose v2) para a stack completa; ou PostgreSQL local/autorizado para rodar fora do Docker.
- Para Claude Code: plugins Ponytail, Caveman, Superpowers e Context7 já instalados no usuário; ver `docs/setup.md`.

## Com Docker (recomendado)

```bash
docker compose up --build        # db + migrate + app em http://localhost:3000
docker compose --profile simulator up --build --abort-on-container-exit --exit-code-from simulator simulator
docker compose down -v           # apaga os dados
```

Os segredos padrão do `compose.yaml` são só para desenvolvimento local (portas em `127.0.0.1`); defina os seus em `.env` (veja `.env.docker.example`). A aplicação **não tem login**: o SSO corporativo fica na frente e preenche o cabeçalho `AUTH_USER_HEADER` (padrão `x-forwarded-email`) com a identidade, usada na auditoria; sem ele a ação é registrada como `anonymous`. O webhook único usa `WEBHOOK_SECRET` (header `X-Webhook-Secret`). Para chamar remediações, o destino precisa estar em `REMEDIATION_ALLOWED_HOSTS`.

## Primeira execução sem Docker

```bash
pnpm install
pnpm dev          # http://localhost:3000
```

Variáveis (nomes em `.env.example`; valores só em `.env.local`, que é ignorado pelo Git): `DATABASE_URL`, opcional `DATABASE_URL_UNPOOLED` (preferida para migrações), `AUTH_USER_HEADER`, `WEBHOOK_SECRET`, `REMEDIATION_ALLOWED_HOSTS` e `LOG_LEVEL`. Nada disso é necessário para `pnpm check`. As páginas consultam o banco: `pnpm dev` exige PostgreSQL (use `docker compose up db migrate`, porta 5433 no host).

## Banco de dados

Aponte `DATABASE_URL` para o PostgreSQL do compose (`postgresql://alerts:alerts-dev-password@localhost:5433/alerts`) ou outro local/autorizado, rode `pnpm db:generate`, revise o SQL em `drizzle/` e aplique com `pnpm db:migrate` apenas no destino correto. Nunca use produção como ambiente de teste.

## Verificar

`pnpm check` roda lint, tipos, lint tipado, auto-verificação das regras, testes com cobertura, testes do simulador e build, sem credenciais nem banco real. Resultado esperado: todos os passos com saída 0.

## Agentes

Leia [AGENTS.md](../AGENTS.md); [CLAUDE.md](../CLAUDE.md) importa o mesmo conteúdo. Skills e integrações configuradas estão em [setup.md](setup.md).

## Retomar em outro computador

Estado em 2026-11-14: a funcionalidade de **combinações de alertas** está implementada, testada e integrada na `main`. O que falta é validação com ferramentas reais e algumas melhorias menores (ver o Handoff do plano em `docs/superpowers/plans/2026-11-06-combinacoes-de-alertas.md`).

1. **Clonar e instalar:** `git clone https://github.com/granados-lucas/alert-state-machine` (branch `main`), instalar Node 24 (no Windows via `fnm`) e o pnpm da versão fixada em `packageManager` (`package.json`; o Corepack a habilita), depois `pnpm install`.
2. **Provar que a máquina está certa:** `pnpm check` (lint, tipos, lint tipado, regras, cobertura, testes do simulador e dos scripts, build). Esperado em 2026-11-14: 341 testes da aplicação (cobertura 97,1% de linhas, 94,2% de ramos), 21 do simulador e 11 dos scripts. Não precisa de banco nem de credenciais.
3. **Subir a stack:** `docker compose up --build` (banco, migrações, aplicação e o avaliador de combinações). Para ver dados: `docker compose --profile demo up -d`. Para a validação ponta a ponta: o comando do simulador acima; termina com `OK: the main application matches the oracle`.
4. **O que NÃO vem no Git (precisa ser refeito):**
   - arquivos de ambiente (`.env`, `.env.local`): copie de `.env.example` e `.env.docker.example`; segredos só no ambiente;
   - os dados do banco do Docker (volume local): recriados pelo simulador ou pelo modo demonstração;
   - a **memória nativa do Claude Code** e os plugins do usuário (Ponytail, Caveman, Superpowers, Context7): a memória é local à máquina; a fonte canônica são os `.md` versionados (`AGENTS.md` e `docs/`). Reinstale os plugins conforme `docs/setup.md`;
   - `.superpowers/` (registro local de execução do plano, ignorado pelo Git): as decisões que importavam foram copiadas para o Handoff do plano.
5. **Ordem de leitura:** `README.md` → `PRODUCT.md` (escopo, premissas e pendências) → `AGENTS.md` (acordos e convenções) → `docs/architecture.md` (código e decisões) → `docs/guia-de-uso.md` (manual) → `docs/setup.md` (evidências por fase) → desenho e plano das combinações em `docs/superpowers/`. O kit `reconstrucao/` descreve a aplicação sem depender do código (útil para recriá-la em outro ambiente).

## Problemas conhecidos

- `pnpm audit` (completo) reporta 1 advisory moderado de desenvolvimento, `esbuild` via `drizzle-kit` (GHSA-67mh-4wv8-2f99). O caminho vem de uma dependência transitiva do `drizzle-kit` 0.31.11 (`@esbuild-kit/*`, já marcada como obsoleta); a versão corrigida do esbuild exigiria um override forçado, que não foi aplicado. O audit de produção não tem vulnerabilidades. Revisar ao atualizar o `drizzle-kit`.
- pnpm 12 bloqueia scripts de instalação por padrão; `esbuild`, `sharp` e `unrs-resolver` estão com `allowBuilds: false` em `pnpm-workspace.yaml`. Build, testes e geração de SQL funcionam assim.
- No Windows, `pnpm lint` e outros comandos podem não imprimir nada quando passam (a saída é condensada por um hook): confira o **código de saída** em vez de esperar uma mensagem de sucesso.
- No Git Bash, argumentos que começam com `/` (por exemplo `/combinations`) são convertidos em caminhos do Windows: use `MSYS_NO_PATHCONV=1` ao passar URLs relativas a scripts.
- O Python pode não estar instalado: scripts de manutenção e de verificação são escritos em Node.
- Os avisos `LF will be replaced by CRLF` do Git no Windows são esperados e inofensivos.
- Se `docker compose up --build` travar (Docker Desktop sem resposta): encerre os processos do compose, rode `docker desktop restart` e refaça o build.
- Para medir a interface em celular (390 px) não use `--window-size` do Chrome headless (ele impõe uma largura mínima e corta a captura): use o protocolo de depuração (`Emulation.setDeviceMetricsOverride`) e compare `scrollWidth` com `innerWidth`.
