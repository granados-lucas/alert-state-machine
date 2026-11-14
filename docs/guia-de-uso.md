# Guia de uso: criar alertas e ligá-los às suas ferramentas de monitoramento

Este guia é para quem opera o Global Alerts. Ele explica o que é cada coisa, como colocar a aplicação no ar, **como criar alertas** e **como ligar cada alerta a uma ferramenta** (Datadog, Amazon CloudWatch, AppDynamics ou qualquer outra) por um **webhook único**; para o Datadog há também a API (silenciar e reconciliar). As seções 4.1 a 4.5 usam o Datadog como exemplo; a 4.6 mostra as outras e como trocar de ferramenta.

> **Estado da validação:** tudo aqui foi testado contra o Datadog **simulado**. A integração com o Datadog real ainda não foi executada; os pontos que dependem disso estão marcados com ⚠. Valide com um monitor de teste antes de usar em produção.

## 1. Como as peças se encaixam

| Conceito | O que é |
|---|---|
| **Monitor** | O monitor ou alarme da ferramenta de origem. No Datadog, identificado pelo **ID numérico** (URL `.../monitors/<ID>`); no CloudWatch, pelo ARN do alarme; no AppDynamics, por `aplicação/regra de saúde`. |
| **Alerta** | O monitor dentro do Global Alerts: uma máquina de estados (`ok`, `warn`, `alert`, `no_data`) com histórico. A chave é **fonte + ID do monitor**: o mesmo monitor nunca vira dois alertas, e o mesmo ID em fontes diferentes são alertas diferentes. |
| **Aplicação** | O sistema a que o alerta pertence. Vem da tag **`service:`** do monitor. |
| **Jornada** | Um fluxo de negócio (ex.: "Compra") formado por aplicações. A saúde da jornada é o pior estado dos alertas das aplicações dela, ponderado pela prioridade (ver "Prioridade e saúde"). |
| **Remediação** | Uma chamada (webhook ou API) que a aplicação faz quando o alerta entra em certos estados. |

```text
Monitor (Datadog, CloudWatch, AppDynamics…) ──(webhook único: muda de estado)──▶ Global Alerts ──▶ alerta, aplicação, jornada, histórico
        ▲                                                                              │
        └──(só Datadog, pela API: silenciar, listar para reconciliar)───────────────────┘
```

Todo alerta **nasce em "Sem dados"** (`no_data`) e só muda quando chega o primeiro evento do Datadog (ou uma reconciliação). Um alerta que você cria e que ainda não recebeu nenhum webhook, portanto, aparece em "Sem dados": isso é esperado.

## 2. Colocar a aplicação no ar

```bash
docker compose up --build        # banco + migrações + aplicação em http://localhost:3000
```

Em produção, defina estas variáveis (nomes em `.env.example`; **nunca** versione valores reais):

| Variável | Para quê | Obrigatória |
|---|---|---|
| `DATABASE_URL` | PostgreSQL | sim |
| `WEBHOOK_SECRET` | segredo do **webhook único**, o mesmo para qualquer ferramenta (≥ 16 caracteres). **Sem ele o webhook responde 401 a tudo** | sim, para receber eventos |
| `CLOUDWATCH_TOPIC_ARNS` | só CloudWatch: ARNs de tópico do SNS aceitos (separados por vírgula); vazio = qualquer tópico que conheça o segredo | não |
| `AUTH_USER_HEADER` | cabeçalho com a identidade do usuário, preenchido pelo SSO (padrão `x-forwarded-email`); só alimenta a auditoria | recomendada |
| `DD_API_KEY`, `DD_APP_KEY` | chaves da API do Datadog (silenciar e reconciliar) | só para essas funções |
| `DD_SITE` | site do Datadog: `datadoghq.com` (padrão), `datadoghq.eu`, `us3.datadoghq.com`, `us5.datadoghq.com`, `ap1.datadoghq.com`, `ap2.datadoghq.com`, `uk1.datadoghq.com`, `ddog-gov.com`, `us2.ddog-gov.com` | só com as chaves |
| `DD_API_BASE_URL` | substitui o destino da API (testes). **Deixe vazio no uso real**: no `compose.yaml` o padrão aponta para o Datadog *simulado* | não |
| `REMEDIATION_ALLOWED_HOSTS` | destinos permitidos para remediação (`host` ou `host:porta`, separados por vírgula). Vazio = nenhuma remediação sai | só com remediação |

**Segurança de implantação (importante):** a aplicação **não tem login**; o SSO corporativo deve ficar na frente e preencher o cabeçalho de identidade. Ela só pode ser alcançada através do SSO. A rota `/api/webhooks` precisa ficar **fora** do SSO (quem chama são as ferramentas) e é protegida pelo `WEBHOOK_SECRET`. Detalhes em `docs/architecture.md`.

## 3. Criar alertas

Há três caminhos. Escolha conforme a situação.

### 3.1 Descoberta automática (o mais simples)

Depois de ligar o webhook (seção 4), **o primeiro evento de cada monitor cria o alerta sozinho**, com o nome, as tags, a prioridade e a aplicação que o Datadog enviou. Não há nada a cadastrar. Use esta opção quando você só quer enxergar os monitores.

Desvantagem: o alerta só aparece depois que o monitor mudar de estado pelo menos uma vez. Para importar todos os monitores de uma vez, use a **reconciliação** (seção 7).

### 3.2 Pela tela (**Novo alerta**, `/alerts/new`)

Use quando quiser registrar o monitor **antes** do primeiro webhook ou configurar **remediação**.

| Campo | O que preencher |
|---|---|
| **Fonte do alerta** | A ferramenta de origem (Datadog, Amazon CloudWatch, AppDynamics ou Genérico). |
| **ID do monitor na fonte** | O ID do monitor na fonte escolhida (Datadog: o número da URL `.../monitors/<ID>`; CloudWatch: o ARN do alarme; AppDynamics: `aplicação/regra`). **Tem que ser o ID real**: é por ele que os webhooks encontram o alerta; a tela mostra a dica da fonte escolhida. |
| **Nome** | Qualquer nome. O Datadog o atualiza quando enviar eventos. |
| **Aplicação** | O mesmo valor da tag `service:` do monitor (ex.: `checkout`). |
| **Prioridade** (opcional) | P1 a P5. |
| **Tags** (opcional) | Separadas por vírgula. |
| **Link do monitor** (opcional) | URL `http(s)` do monitor no Datadog. |
| **Remediação automática** (opcional) | Ver seção 6. |

Ao salvar, você cai na página do alerta. Se o monitor já tinha sido descoberto por webhook, a tela responde **409** ("alert already exists"): nesse caso o alerta já existe; use a tela do alerta ou adicione a remediação pela API (3.3).

### 3.3 Pela API

Sem token: a autenticação é do SSO (o cabeçalho de identidade vai para a auditoria).

```bash
curl -X POST http://localhost:3000/api/alerts \
  -H "content-type: application/json" \
  -H "x-forwarded-email: voce@empresa.com" \
  -d '{
    "externalId": "1234567",
    "name": "Checkout: taxa de erro alta",
    "application": "checkout",
    "priority": 2,
    "tags": ["service:checkout", "env:prod"],
    "link": "https://app.datadoghq.com/monitors/1234567"
  }'
```

`provider` assume `datadog`; use `cloudwatch`, `appdynamics` ou `generic` para as outras fontes (qualquer outro valor responde `400`). Respostas: `201` criado, `400` entrada inválida (a resposta lista os campos), `409` já existe.

Outras operações (todas auditadas): `GET /api/alerts` (filtros `state`, `application`, `search`, `limit`, `before`), `GET /api/alerts/{id}`, `PATCH /api/alerts/{id}` (nome, prioridade, tags, link, `archived`), `DELETE /api/alerts/{id}` (arquiva; o histórico permanece) e `POST /api/alerts/{id}/remediations`.

## 4. Ligar um alerta ao Datadog: o webhook

Faça **uma vez** a configuração do webhook no Datadog e **uma vez por monitor** a referência a ele.

### 4.1 Configurar o webhook (uma vez)

No Datadog: **Integrations → Webhooks → New** (a integração Webhooks precisa estar instalada na conta).

| Campo | Valor |
|---|---|
| **Name** | `global-alerts` (é o nome que os monitores vão citar) |
| **URL** | `https://<endereço-do-global-alerts>/api/webhooks` (a mesma para qualquer ferramenta) |
| **Custom Headers** | `{"X-Webhook-Secret": "<o valor de WEBHOOK_SECRET>"}` |
| **Payload** | o JSON abaixo, **exatamente** (cole como está) |
| **Encode as form** | desmarcado |

```json
{
  "source": "datadog",
  "event_id": "$ID",
  "monitor_id": "$ALERT_ID",
  "monitor_name": "$ALERT_TITLE",
  "transition": "$ALERT_TRANSITION",
  "alert_type": "$ALERT_TYPE",
  "priority": "$ALERT_PRIORITY",
  "tags": "$TAGS",
  "last_updated": "$LAST_UPDATED",
  "link": "$LINK"
}
```

Dicas:
- O campo `"source": "datadog"` diz à aplicação qual tradutor usar. É a **única** coisa que muda entre ferramentas (seção 4.6).
- Marque o segredo como variável **oculta** no Datadog (custom variables → *hide from view*), para não ficar visível na configuração.
- O endereço precisa ser alcançável **pelo Datadog** (internet pública ou uma rota permitida) e usar **HTTPS**.
- O Datadog dá timeout em 15 s e só reenvia em erro 5xx (até 5 vezes). A aplicação responde rápido e devolve 2xx para duplicatas, então reenvios são seguros.

### 4.2 Fazer cada monitor notificar o webhook

Em **cada monitor** que deve aparecer no Global Alerts:

1. **Cite o webhook na mensagem do monitor:** `@webhook-global-alerts`.
2. **Coloque a tag `service:<aplicação>`** no monitor (ex.: `service:checkout`). É dela que vem a aplicação do mapa. Sem `service:` (nem `app:` ou `application:`), o alerta cai na aplicação `unassigned`.

> ⚠ **Cuidado com condicionais na mensagem.** Se você colocar o `@webhook-global-alerts` só dentro de `{{#is_alert}}...{{/is_alert}}`, a aplicação **nunca saberá da recuperação** e o alerta ficará em "Alerta" para sempre. Cite o webhook **fora de condicionais**, ou dentro de todos os blocos (alerta, aviso, recuperação e sem dados). Esse comportamento das variáveis de mensagem é conhecimento geral do Datadog, não verificado nas páginas lidas.
>
> ⚠ Para o monitor emitir o estado "Sem dados", a opção de notificar quando faltam dados precisa estar ligada no monitor.

### 4.3 Como o Datadog e o Global Alerts se encontram

| Datadog envia | Global Alerts usa para |
|---|---|
| `monitor_id` (`$ALERT_ID`) | achar o alerta (é o **ID do monitor**: o campo "ID do monitor" do cadastro) |
| `event_id` (`$ID`) | idempotência: o mesmo evento não gera duas transições |
| `transition` / `alert_type` | decidir o novo estado (tabela de equivalência na tela **Máquina de estados**) |
| `last_updated` | ordenar: evento mais antigo que o último aplicado é descartado |
| `tags` | aplicação (`service:`), tags do alerta |
| `monitor_name`, `priority`, `link` | nome, prioridade e link do alerta |

Se o monitor ainda não existe como alerta, ele é criado; se existe (por cadastro manual), é atualizado. Os dois casos usam o mesmo ID, por isso o ID tem de ser exato.

### 4.4 Testar a ligação

**Sem o Datadog** (confere segredo, formato e criação do alerta):

```bash
curl -i -X POST https://<endereço>/api/webhooks \
  -H "content-type: application/json" \
  -H "x-webhook-secret: <WEBHOOK_SECRET>" \
  -d '{"source":"datadog","event_id":"teste-1","monitor_id":"1234567","monitor_name":"Teste","transition":"Triggered","alert_type":"error","priority":"P2","tags":"service:checkout","last_updated":"1767225600000","link":""}'
```

Resposta esperada: `200 {"status":"applied","alertId":…,"state":"alert"}`. Repetir o mesmo comando devolve `{"status":"duplicate"}`.

**Com o Datadog:** provoque a mudança de estado de um monitor de teste (ou use o teste de notificação do editor do monitor, se a sua conta tiver) e confira em **Alertas** que o alerta mudou e, no detalhe, que a auditoria tem a mudança de estado (ator `system:datadog`).

### 4.5 Respostas do webhook e o que fazer

| Resposta | Significado | Ação |
|---|---|---|
| `200` `applied` / `unchanged` / `stale` / `ignored` / `duplicate` | processado (estado mudou / igual / evento antigo / sem efeito / repetido) | nada |
| `401` | segredo ausente ou errado (ou `WEBHOOK_SECRET` não configurado) | conferir o cabeçalho `X-Webhook-Secret` e a variável |
| `400` | JSON inválido ou campos obrigatórios ausentes | conferir o payload; ver a armadilha das aspas abaixo |
| `413` | corpo maior que 64 KB | não deve ocorrer com o payload recomendado |
| `400` `unknown source` | `source` com valor que não existe (ex.: `newrelic`) | usar `datadog`, `appdynamics` ou `generic` (o CloudWatch dispensa o campo) |
| `500` | falha interna (ex.: banco fora do ar) | o Datadog reenvia sozinho |

> ⚠ **Aspas no nome do monitor.** A documentação do Datadog não diz se ele escapa aspas e barras nos valores do payload. Um nome de monitor com `"` pode gerar JSON inválido: a aplicação responde 400, o Datadog **não** reenvia (4xx) e o evento se perde. Evite aspas em nomes de monitores e use a reconciliação (seção 7) como rede de segurança.

### 4.6 Outras fontes e como trocar de ferramenta

**Há um webhook só**: `POST /api/webhooks`, com um segredo só (`WEBHOOK_SECRET`) para qualquer ferramenta. Quem informa a fonte é o campo `source` do corpo. Para trocar de ferramenta (ou ligar uma segunda), **a URL e o segredo continuam os mesmos**: você só muda o modelo de payload da ferramenta nova.

| Fonte | `source` | Como a ferramenta chama | Guia |
|---|---|---|---|
| Datadog | `datadog` | integração Webhooks com o payload da seção 4.1 | `docs/integrations/datadog.md` |
| AppDynamics | `appdynamics` | ação de requisição HTTP com o modelo do guia | `docs/integrations/appdynamics.md` |
| CloudWatch | dispensado | assinatura HTTPS do SNS com `https://sns:<segredo>@host/api/webhooks` (o SNS não permite personalizar o corpo nem os cabeçalhos; o envelope dele é reconhecido) | `docs/integrations/cloudwatch.md` |
| Qualquer outra | `generic` (ou omitido) | JSON canônico: você já informa o estado (`ok`, `warn`, `alert`, `no_data`) | `docs/integrations/generic.md` |

Sem `source`, o corpo é tratado como **genérico** (ou como CloudWatch, se for um envelope do SNS). Um `source` desconhecido responde `400 unknown source`.

No cadastro manual (**Novo alerta**) escolha a **fonte**; o ID do monitor depende dela (número no Datadog, ARN no CloudWatch, `aplicação/regra` no AppDynamics). O mesmo ID em fontes diferentes são alertas diferentes, então **trocar de ferramenta cria alertas novos**; os da ferramenta antiga ficam parados até serem arquivados. A tela **Máquina de estados** mostra como cada fonte é traduzida para os estados daqui. Silenciar e reconciliar só existem para o Datadog. ⚠ Os adaptadores novos foram escritos a partir da documentação e **não foram testados com as ferramentas reais**.

## 5. Organizar: aplicações e jornadas

- A **aplicação** é criada automaticamente a partir da tag `service:`.
- Para agrupar aplicações em um fluxo de negócio, use **Nova jornada** (`/journeys/new`): nome, descrição e as aplicações (marque as existentes ou digite novas separadas por vírgula). Uma aplicação pode estar em **várias** jornadas.
- Pela API: `POST /api/journeys` com `{"name":"Compra","description":"...","applications":["checkout","payments"]}`; troque as aplicações com `PUT /api/journeys/{id}/applications`.
- O mapa (`/`) mostra cada jornada com a cor do pior estado entre os alertas das aplicações dela (com o rebaixamento por prioridade) e o índice de saúde. Aplicações fora de qualquer jornada aparecem no grupo "Sem jornada".

### Prioridade e saúde (o peso do alerta)

A **prioridade** do alerta (P1 a P5; no Datadog, 1 é a mais alta) é o seu **peso**: P1=16, P2=8, P3=4, P4=2, P5=1; alerta sem prioridade conta como P3. Ela define dois resultados em cada aplicação e jornada:

- **Cor:** o pior estado dos alertas, com **rebaixamento**: um alerta em Alerta só deixa o item **vermelho** se for P1, P2, P3 ou sem prioridade; P4 e P5 em Alerta deixam **âmbar**. A tela mostra quantos foram rebaixados.
- **Índice de saúde (0 a 100%)**: média ponderada pelo peso (ok 0, sem dados 25%, aviso 50%, alerta 100% de desconto). Um P1 em Alerta derruba o índice muito mais que um P5.

Onde a prioridade vem: do campo **Prioridade** no cadastro, do `priority` do webhook (`$ALERT_PRIORITY`) ou do `PATCH /api/alerts/{id}`; mudar a prioridade muda a cor na próxima leitura. Defina a prioridade nos monitores do Datadog para o mapa refletir a importância de cada um.

## 6. Remediação: acionar outra ferramenta quando o alerta mudar de estado

Configure no cadastro do alerta (seção "Remediação automática") ou por `POST /api/alerts/{id}/remediations`.

| Campo | Detalhe |
|---|---|
| **Tipo** | `webhook` (POST com o payload padrão) ou `api` (método, headers e corpo próprios) |
| **URL** | `http(s)`, **sem usuário/senha na URL**, e o host **tem que estar em `REMEDIATION_ALLOWED_HOSTS`**; senão a execução é registrada como "pulada" |
| **Dispara ao entrar em** | um ou mais estados (padrão: Alerta) |
| **Timeout** | 100 ms a 15 s (padrão 5 s) |
| **Headers** (tipo `api`) | JSON. **Segredos nunca em texto**: use `env:NOME` (a aplicação lê a variável `NOME` do ambiente na hora de chamar). Header sensível (`authorization`, `*token*`, `*key*`, `*secret*`, `cookie`, `password`) com valor literal é recusado |
| **Corpo** (tipo `api`) | modelo com `{{alert.id}}`, `{{alert.name}}`, `{{alert.application}}`, `{{alert.state}}`, `{{alert.previous_state}}`, `{{alert.priority}}`, `{{alert.link}}`, `{{alert.tags}}` (valores já escapados para JSON; você escreve as aspas) |

Payload padrão do tipo `webhook`:

```json
{ "source": "global-alerts", "alert": { "id": 1, "name": "…", "application": "checkout", "state": "alert", "previous_state": "ok", "priority": 2, "tags": ["…"], "link": "…" }, "firedAt": "2026-…" }
```

Cada execução (sucesso, falha ou pulada, com status HTTP e duração) aparece no detalhe do alerta e na auditoria. Uma tentativa por disparo, sem retry automático.

## 7. Silenciar monitores e reconciliar (usam a **API** do Datadog)

Pré-requisito: `DD_API_KEY`, `DD_APP_KEY` (e `DD_SITE`) configurados e `DD_API_BASE_URL` **vazio**. Sem as chaves, esses recursos ficam desligados (a tela avisa).

**Criar as chaves (Datadog):** uma chave de API e uma chave de aplicação, de preferência de uma conta de serviço, com o menor escopo possível: `monitors_write` para silenciar e `monitors_read` para listar (reconciliar). ⚠ Os cabeçalhos usados são `DD-API-KEY` e `DD-APPLICATION-KEY` (esquema usual; não verificado nas páginas lidas).

- **Silenciar** (cartão "Silêncio no Datadog" na página do alerta): escolha a duração (15 min a 7 dias, **obrigatória**), o motivo (**obrigatório**, fica na auditoria) e, se quiser, um escopo (ex.: `host:app1`). Durante o silêncio o Datadog não envia notificações, então o estado aqui pode ficar desatualizado; ao silenciar e ao remover, a aplicação aplica o estado que o Datadog informa. O alerta continua contando na saúde da jornada, com a etiqueta "Silenciado".
- **Operação pendente:** se a aplicação cair depois de o Datadog aceitar o silêncio e antes de gravá-lo, a página do alerta mostra o aviso "operação sem desfecho gravado". Ela é concluída sozinha na próxima reconciliação (ou com `POST /api/mute-operations/recover`); enquanto isso, novos silêncios nesse alerta respondem `409` por até 1 minuto.
- **Reconciliar** (tela **Reconciliação**, ou `scripts/reconcile.mjs`): compara todos os alertas com o estado real dos monitores, corrige divergências (webhook perdido, monitor silenciado), **cria alertas dos monitores novos** (a forma mais rápida de importar tudo) e aponta os que sumiram. Comece **simulando** (a opção vem marcada). Respeita o limite de uso da API do Datadog. Para rodar periodicamente: `node scripts/reconcile.mjs --url http://app:3000 --every 300` (mais exemplos no README).

## 8. Conferir o resultado

| Onde | O que ver |
|---|---|
| **Mapa de jornadas** (`/`) | cor de cada jornada e aplicação; "Mudanças recentes" ao lado |
| **Alertas** (`/alerts`) | lista com filtros por estado, aplicação e nome |
| **Detalhe do alerta** | estado, **estado bruto lido no Datadog** (e aviso se divergir), jornadas, remediações e execuções, silêncio e a **auditoria completa** (quem, quando, antes/depois) |
| **Máquina de estados** (`/graph`) | transições e, para **cada fonte**, a tabela de equivalência com os estados dela |
| **Reconciliação** (`/reconciliation`) | histórico de execuções, resumo e limites de uso vistos |
| **Documentação** (`/docs`) | este manual e os guias de integração dentro da própria aplicação (a mesma versão que está rodando) |
| **Status** (`/status`) | saúde da própria aplicação: banco, último evento por fonte, silêncios pendentes, última reconciliação, remediações |

A tela **Status** (`/status`) mostra a saúde da própria aplicação: banco, quando cada fonte entregou o último evento, silêncios pendentes, última reconciliação e falhas de remediação. Para monitorá-la com o Prometheus, veja `docs/observability.md`.

## 9. Problemas comuns

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| Webhook devolve `401` | segredo diferente ou não configurado | igualar o cabeçalho `X-Webhook-Secret` e `WEBHOOK_SECRET` |
| O alerta existe mas fica em "Sem dados" | nenhum evento chegou: o `@webhook-global-alerts` não está na mensagem do monitor, ou o ID do cadastro não é o do monitor | conferir a mensagem do monitor e o ID; rodar uma reconciliação |
| O alerta foi criado, mas na aplicação `unassigned` | o monitor não tem a tag `service:` | adicionar a tag no monitor (o próximo evento move o alerta) |
| Dois alertas "iguais" | IDs de monitor diferentes | cada monitor do Datadog é um alerta; arquive o que sobrar |
| O alerta nunca volta para OK | o webhook só está dentro de `{{#is_alert}}` (sem recuperação) | citar o webhook fora de condicionais; reconciliar para corrigir agora |
| Estado diferente do Datadog | webhook perdido ou monitor silenciado | reconciliar; o detalhe do alerta mostra o estado bruto lido |
| Silenciar responde `503` | chaves do Datadog não configuradas | definir `DD_API_KEY` e `DD_APP_KEY` |
| Silenciar responde `502` | o Datadog recusou (403 sem permissão, 429 limite de uso, rede) | ver a mensagem; a tentativa fica na auditoria como falha |
| Silenciar responde `409` | há uma operação de silêncio em andamento ou pendente neste alerta | aguardar 1 minuto, ou `POST /api/mute-operations/recover` |
| Silenciar responde `404` | o monitor não existe no Datadog (ID errado) | corrigir o ID |
| Remediação "pulada" | host fora de `REMEDIATION_ALLOWED_HOSTS` | adicionar o host (com cuidado: é uma chamada de saída) |
| Reconciliação "Falhou: Datadog rate limit reached (429)" | cota da API esgotada | tentar de novo mais tarde; olhe o limite visto na tela; reduza a frequência |
| "a reconciliation is already running" | já há uma execução (ou uma travada, liberada em 30 min) | aguardar |

## 10. Combinações de alertas (sinais combinados)

Um alerta sozinho diz pouco. Uma **combinação** observa de **1 a 20 alertas que já existem** e só dispara quando a regra que você escolheu vale. Isso junta, por exemplo, um alerta de comportamento de usuário (queda de conversão entre o ponto A e o ponto B) com um alerta de métrica da aplicação (latência alta no checkout): a causa e a consequência no mesmo disparo, para rodar uma automação específica para esse caso.

A combinação **não altera** o mapa de jornadas nem o índice de saúde (para não contar causa e consequência em dobro). Ela tem o próprio menu: **Combinações** (`/combinations`).

### 10.1 Regras

| Regra | Dispara quando |
|---|---|
| **E** | **todos** os alertas observados estão em alerta |
| **OU** | **pelo menos um** está em alerta |
| **Pelo menos N** | **N ou mais** estão em alerta (N entre 1 e o número de alertas escolhidos) |

- **Só o estado `alert` conta.** Aviso (`warn`), sem dados (`no_data`) e normal (`ok`) contam como "não alertando".
- Um alerta **silenciado** ou **arquivado** também **não conta**. Com a regra E, uma combinação que tem um alerta arquivado não consegue mais disparar (a tela avisa).
- **Duração (em minutos, opcional).** A regra precisa valer **sem interrupção** por esse tempo ("os 2 alertando por 2 minutos"). Se ela deixar de valer antes, a contagem **recomeça do zero**. Duração 0 dispara assim que a regra valer. Vale também para uma combinação de um único alerta ("este alerta por 5 minutos").

### 10.2 Estados da combinação

| Estado | Significa |
|---|---|
| **Normal** | a regra não vale |
| **Armando** | a regra vale, mas a duração ainda não se cumpriu (a tela mostra quanto falta). Não dispara automação |
| **Alerta** | a regra valeu pelo tempo exigido |

### 10.3 Criar e editar (tela)

1. Menu **Combinações** → **Nova combinação**.
2. Dê um nome, busque os alertas pelo nome e adicione os que quer observar.
3. Escolha a regra (e o N, se for "Pelo menos N") e a duração em minutos.
4. Opcional: marque **Acionar uma ferramenta** para cadastrar já uma automação (veja 10.4).

Em **Editar** você muda nome, descrição, regra, duração e a lista de alertas. Salvar **reavalia a combinação na hora** com a regra nova, e a alteração (antes e depois) fica na auditoria. **Arquivar** tira a combinação do mapa, mas guarda o histórico (dá para restaurar). Arquivar uma combinação que está em Alerta a **volta ao Normal sem disparar a automação**; ao restaurar, ela é reavaliada do zero (se a regra valer de novo, é um novo incidente e a automação dispara). Uma combinação com um alerta componente arquivado continua editável: só os alertas **adicionados** na edição precisam estar ativos.

### 10.4 Automação: o que acontece quando a combinação muda

Uma automação é uma **chamada de saída** (webhook com o payload padrão, ou API com método, cabeçalhos e corpo próprios), com **as mesmas regras de segurança da remediação** (seção 6): só destinos de `REMEDIATION_ALLOWED_HOSTS`, segredo apenas como `env:NOME`, sem credenciais na URL, sem redirecionamento, no máximo 4 chamadas ao mesmo tempo.

- **Quando dispara:** ao **entrar em Alerta** e/ou ao **voltar ao Normal** (você escolhe um ou os dois). Entrar em "Armando" nunca dispara, e voltar de "Armando" para "Normal" também não (nunca houve alerta).
- **Na página da combinação** você pode **adicionar**, **editar** (nome, tipo, URL, método, cabeçalhos, corpo, quando dispara, timeout) e **ativar/desativar** cada automação. Uma desativada não é chamada.
- **Payload padrão (webhook):**

```json
{
  "source": "global-alerts",
  "combination": {
    "id": 7, "name": "Checkout fora", "state": "alert", "previous_state": "pending",
    "rule": "and", "min_count": null, "duration_seconds": 120, "since": "2026-11-06T10:00:00.000Z",
    "components": [
      { "id": 12, "name": "Conversão A→B", "application": "checkout", "state": "alert", "since": "2026-11-06T09:58:10.000Z", "priority": 2 }
    ]
  },
  "firedAt": "2026-11-06T10:02:05.000Z"
}
```

- **Variáveis do modelo de corpo (modo API):** `{{combination.id}}`, `{{combination.name}}`, `{{combination.state}}`, `{{combination.previous_state}}`, `{{combination.rule}}` e `{{combination.components}}` (nomes separados por vírgula). Valores saem escapados para JSON.
- O resultado de cada chamada (sucesso, falha ou pulada) aparece na página da combinação e na auditoria.

### 10.5 O avaliador periódico (importante)

A aplicação reage a eventos, mas **"por 2 minutos" exige um relógio**: se a regra vale desde as 10:00 e nenhum evento novo chega, alguém precisa acordar a combinação às 10:02. É o serviço **`combination-evaluator`** do `docker compose` (script `scripts/evaluate-combinations.mjs`), que chama `POST /api/combinations/evaluate` a cada 30 segundos (`EVALUATE_EVERY`). Ele também percebe o fim de um silêncio.

- A combinação é reavaliada **na hora** a cada evento que muda o estado de um alerta (webhook, reconciliação ou a sincronização de estado que o silêncio faz). Silenciar ou reativar um alerta **sem mudar o estado dele**, arquivar um alerta e o fim de um silêncio não reavaliam na hora: o avaliador cobre isso em até ~30 s.
- **Atraso esperado:** o disparo por duração pode sair até ~30 s depois do tempo configurado.
- **Sem o avaliador, as combinações com duração ficam presas em "Armando".** A tela de combinações e a de Status avisam quando ele não roda há mais de 2 minutos; a métrica `global_alerts_combination_evaluator_last_run_timestamp_seconds` permite alertar no Prometheus.
- Fora do Docker: `node scripts/evaluate-combinations.mjs --url http://app:3000 --every 30` (sem `--every` roda uma vez).

### 10.6 Pela API

| Para quê | Chamada |
|---|---|
| Listar / criar | `GET /api/combinations` · `POST /api/combinations` (`name`, `rule`: `and`/`or`/`at_least`, `minCount`, `durationSeconds`, `alertIds`, `automations`) |
| Ler / alterar / arquivar | `GET`, `PATCH`, `DELETE /api/combinations/{id}` |
| Automações | `POST /api/combinations/{id}/automations` · `PATCH /api/combinations/{id}/automations/{automationId}` (qualquer campo, inclusive `enabled`) |
| Reavaliar tudo (usado pelo avaliador) | `POST /api/combinations/evaluate` |

### 10.7 Limites conhecidos

- Não há "histerese" na volta ao normal: uma combinação que oscila pode disparar a automação várias vezes.
- A automação roda **depois** da resposta; se o processo cair nesse intervalo, essa execução se perde (o mesmo vale para a remediação do alerta).
- O estado de cada alerta é o que a ferramenta de monitoramento enviou; um alerta sem evento recente fica no último estado conhecido (a reconciliação ajuda).
- Não existe combinação de combinações nem a regra "exatamente um".

## 11. Referências

- `docs/integrations/datadog.md`, `cloudwatch.md`, `appdynamics.md`, `generic.md`: estudo de cada fonte, equivalência de estados, limites e o que **não** foi verificado.
- `docs/observability.md`: saúde da própria aplicação (`/status`, `/api/metrics`, alertas sugeridos).
- `docs/architecture.md`: arquitetura, auditoria e segurança (SSO, remediação).
- `README.md`: Docker, simulador, modo demonstração e reconciliação periódica.
- `PRODUCT.md`: escopo, premissas e pendências.
