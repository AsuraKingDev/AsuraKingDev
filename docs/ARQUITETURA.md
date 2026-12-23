# Etapa 1: arquitetura, banco, pastas e custos

Pesquisa de 23/12/2026. Situação: aguardando aprovação.

## 1. Arquitetura

Um único projeto Next.js hospedado na Vercel (região São Paulo), com banco, login e arquivos no Supabase (São Paulo) e pagamento no Stripe.

```mermaid
flowchart LR
  U[Navegador] -->|páginas, salvamento, download| N[Next.js na Vercel]
  U -->|login com Google| A[Supabase Auth]
  N --> A
  N --> D[(Postgres com RLS)]
  N --> F[Storage privado: fotos]
  N --> C[Chromium: gera o PDF]
  N -->|cria a cobrança| S[Stripe Checkout]
  U -->|paga| S
  S -->|webhook assinado| N
```

### Versões consultadas no npm

| Pacote | Versão | Observação |
|---|---|---|
| next / react | 16.5.3 / 19.3.1 | |
| typescript | 7.1.2 | Compatibilidade com Next e ESLint a confirmar na etapa 2 |
| tailwindcss / shadcn | 4.3.5 / 4.24.1 | |
| @supabase/supabase-js / ssr | 2.121.0 / 0.12.7 | |
| stripe | 23.4.0 | |
| @tiptap/react | 3.35.3 | Só extensões gratuitas |
| @dnd-kit/core | 6.3.1 | `@dnd-kit/react` ainda é 0.x, por isso não será usado |
| zod | 4.6.7 | |
| playwright-core / @sparticuz/chromium | 1.66.1 / 158.0.1 | Testados juntos, ver 1.2 |
| docx / vitest | 9.19.0 / 5.1.2 | |

### 1.1 Editor e salvamento

1. O currículo inteiro é um documento JSON validado por Zod. O modelo só define a aparência, por isso trocar de modelo não apaga conteúdo.
2. Cada alteração entra numa pilha de desfazer/refazer e atualiza a prévia na hora.
3. Após uma breve pausa, o navegador salva enviando o número da revisão que editou. Se outra aba já salvou uma revisão mais nova, o servidor recusa e o usuário escolhe qual manter: nada é sobrescrito em silêncio.
4. Se a internet cair, a alteração fica guardada no aparelho e é enviada na volta.
5. O histórico guarda uma cópia periódica e uma antes de cada restauração, com limite das 50 mais recentes por currículo.

O texto rico é guardado como JSON do TipTap, não como HTML. A renderização aceita só parágrafo, negrito, itálico, lista e link (`https`, `mailto`, `tel`), o que elimina a principal porta de XSS.

### 1.2 PDF igual à prévia

- Prévia e PDF usam **o mesmo componente React, as mesmas fontes hospedadas no projeto e a mesma função de paginação**. A paginação mede cada item e o move inteiro para a página seguinte; só divide um item maior que a página, entre parágrafos.
- No servidor, o Chromium abre esse HTML sem acesso à internet e imprime em A4.
- **Limite real:** Safari e Firefox podem medir letras com diferenças mínimas em relação ao Chromium e, raramente, quebrar uma linha em outro ponto. Para cobrir isso, proponho o botão **"Conferir versão final"**, que mostra as páginas do Chromium como imagem com marca d'água, antes de pagar. O arquivo PDF continua bloqueado.

Teste feito neste ambiente (4 CPUs, documento simples de 3 páginas, `@sparticuz/chromium`):

| Medida | Resultado |
|---|---|
| Tamanho instalado | 88 MB (limite da Vercel: 250 MB) |
| Primeira abertura do Chromium | 1,7 s |
| Cada PDF seguinte | cerca de 0,1 s |
| Memória do Chromium | cerca de 200 MB; 312 MB com 5 simultâneos |
| Saída | A4, 3 páginas, texto selecionável e fontes embutidas |

O teste **não** foi feito na Vercel. A primeira tarefa da etapa 4 será repeti-lo em um deploy real, com modelo e foto.

### 1.3 Pagamento e liberação

```mermaid
sequenceDiagram
  participant U as Usuário
  participant N as Servidor
  participant S as Stripe
  U->>N: Baixar por R$ 14,99 (envia só o id do currículo)
  N->>N: confere dono, compra ativa e sessão aberta
  N->>S: cria Checkout de 1499 centavos
  U->>S: paga
  S->>N: webhook assinado
  N->>N: grava evento e compra na mesma transação
  U->>N: pede PDF, DOCX ou TXT
  N->>N: confere a compra e gera o arquivo
```

| Evento do Stripe | Efeito |
|---|---|
| `checkout.session.completed`, pago | `paid`: libera |
| `checkout.session.completed`, não pago (Pix pendente) | continua `pending` |
| `checkout.session.async_payment_succeeded` | `paid`: libera |
| `checkout.session.async_payment_failed` | `failed`: pode tentar de novo |
| `checkout.session.expired` | `expired`: pode tentar de novo |
| `charge.refunded`, total | `refunded`: bloqueia downloads e link público |
| `charge.refunded`, parcial | registra o valor e mantém liberado |
| `charge.dispute.created` / `closed` | bloqueia durante a contestação; volta se ela for ganha |

- **Webhook repetido ou fora de ordem:** o id do evento é chave única, e um evento antigo não rebaixa um estado posterior (um "pago" atrasado não reabre uma compra reembolsada).
- **Cobrança duplicada:** o banco aceita só uma compra pendente ou paga por currículo. Dois cliques reutilizam a mesma sessão do Stripe.
- **Marca d'água:** aparece na tela e na impressão. A prévia ao vivo, porém, roda no navegador, e alguém com conhecimento técnico consegue removê-la dali. Isso vale para qualquer editor com prévia instantânea. O que o servidor garante é não entregar PDF, DOCX nem TXT sem pagamento.

### 1.4 Segurança

- **Login:** Supabase Auth, com limite próprio por IP e e-mail no nosso servidor, somado aos limites nativos do Supabase (que valem também para chamadas diretas a ele).
- **Limites de uso:** contadores no próprio Postgres, sem serviço extra.
- **Fotos:** JPEG, PNG ou WebP, até 5 MB, em bucket privado. Cada pasta pertence a um usuário, o servidor confere o tipo real do arquivo e as remove ao excluir a conta. O envio vai direto ao Storage por URL assinada, sem passar pelo limite de 4,5 MB das funções da Vercel.
- **Administração:** o papel fica em `app_metadata`, que o usuário não altera. O painel lê funções que retornam só totais e metadados, nunca conteúdo.
- **Exclusão de conta:** apaga currículos, versões, cartas, candidaturas e fotos. O registro financeiro permanece sem vínculo com o usuário; o prazo deve ser definido com seu contador.
- **Logs:** só ids, códigos de erro e duração.

## 2. Banco de dados

```mermaid
erDiagram
  auth_users ||--|| profiles : tem
  auth_users ||--o{ resumes : possui
  auth_users ||--o{ purchases : faz
  auth_users ||--o{ cover_letters : escreve
  auth_users ||--o{ job_applications : acompanha
  templates ||--o{ resumes : "dá aparência"
  resumes ||--o{ resume_versions : histórico
  resumes ||--o{ purchases : liberado_por
  resumes ||--o| resume_share_links : publica
  resumes ||--o{ cover_letters : acompanha
  resumes ||--o{ job_applications : usado_em
```

Toda tabela tem `created_at`; as editáveis têm `updated_at`. Ids são `uuid`, salvo indicação.

| Tabela | Colunas principais | Acesso do usuário (RLS) |
|---|---|---|
| `profiles` | `id` (= usuário), `full_name`, `terms_accepted_at`, `terms_version` | lê e edita o próprio |
| `templates` | `id` texto (ex.: `classico`), `name`, `description`, `is_active`, `sort_order` | todos leem os ativos |
| `resumes` | `user_id`, `title`, `template_id`, `data` jsonb, `schema_version`, `revision`, `photo_path` | lê, cria, edita e exclui os próprios |
| `resume_versions` | `resume_id`, `user_id`, `revision`, `template_id`, `data` jsonb, `schema_version`, `reason` | lê as próprias; servidor grava |
| `purchases` | `user_id`, `resume_id`, `amount_cents`, `currency`, `status`, `stripe_session_id`, `stripe_payment_intent_id`, `refunded_cents`, `disputed_at`, `paid_at`, `expires_at`, `refund_policy_version` | **só lê** as próprias |
| `stripe_events` | `id` texto (id do Stripe), `type`, `processed_at` | nenhum |
| `resume_share_links` | `resume_id` único, `token` único (256 bits aleatórios), `revoked_at` | só lê os próprios; servidor cria e revoga |
| `cover_letters` | `user_id`, `resume_id`, `title`, `data` jsonb | total nas próprias |
| `job_applications` | `user_id`, `resume_id`, `company`, `role`, `status`, `applied_at`, `url`, `notes` | total nas próprias |
| `rate_limits` | `key`, `window_start`, `count` | nenhum |

Acrescentei `resume_share_links` e `rate_limits` às tabelas sugeridas. O código do modelo fica no projeto; `templates` guarda só o catálogo que o painel administrativo liga e desliga.

**Regras garantidas pelo próprio banco**

- `purchases`: índice único parcial em `resume_id` quando `status` é `pending` ou `paid`; `amount_cents = 1499` e `currency = 'brl'` por restrição.
- "Rascunho" ou "Liberado" **não é uma coluna**: é calculado de `purchases` (`paid` e sem contestação). Assim não há campo que o usuário possa adulterar, e a cópia nasce bloqueada naturalmente.
- `purchases.user_id` e `resume_id` viram nulos na exclusão; a compra não some.
- Em tabelas filhas, a política confere também que o `resume_id` pertence ao mesmo usuário.
- Índices: `resumes (user_id, updated_at desc)`, `resume_versions (resume_id, revision desc)`, `purchases (user_id, created_at desc)`, únicos nos ids do Stripe, `job_applications (user_id, status)`, `cover_letters (user_id)`.

### Formato de `resumes.data`

```jsonc
{
  "schemaVersion": 1,
  "content": {
    "locale": "pt-BR",              // idioma dos títulos: pt-BR, en, es
    "header": {
      "name": "", "role": "",
      "photo": { "visible": false, "shape": "circle", "crop": null },
      "contacts": [{ "id": "…", "type": "phone", "value": "", "visible": true }]
    },
    "sections": [{
      "id": "…",
      "type": "experience",         // ou summary, education, skills, custom…
      "title": null,                // null = título padrão do idioma
      "visible": true,
      "column": "main",             // main ou side
      "items": [{ "id": "…", "visible": true, "fields": {}, "body": null }]
    }]
  },
  "design": {
    "columns": 1, "fontHeading": "…", "fontBody": "…", "fontSizePt": 10.5,
    "colors": {}, "marginsMm": {}, "spacing": {}, "align": "left",
    "headerStyle": "…", "titleStyle": "…", "divider": "…", "icons": true
  }
}
```

A ordem das listas é a ordem na página. A coluna é guardada mesmo quando o modelo tem uma só, para não perder a organização. Todo texto pode ficar vazio.

## 3. Estrutura de pastas

```text
├── CLAUDE.md, README.md, .env.example
├── docs/
├── public/fonts/                  fontes usadas na prévia e no PDF
├── supabase/
│   ├── migrations/                tabelas, índices e RLS
│   ├── tests/                     testes das políticas
│   └── seed.sql                   dados de exemplo
├── src/
│   ├── app/
│   │   ├── (site)/                início, modelos, preço, FAQ, textos legais, contato
│   │   ├── (auth)/                login, cadastro, recuperar senha
│   │   ├── (app)/                 painel, editor/[id], conta, cartas, candidaturas
│   │   ├── admin/
│   │   ├── c/[token]/             link público do currículo
│   │   └── api/
│   │       ├── resumes/[id]/export/   PDF, DOCX e TXT
│   │       ├── checkout/
│   │       └── webhooks/stripe/
│   ├── features/
│   │   ├── resume/
│   │   │   ├── schema/            Zod, valores iniciais e conversões
│   │   │   ├── render/            componente único, paginação e texto rico
│   │   │   ├── templates/         os 8 modelos
│   │   │   ├── editor/            formulários, arrastar, histórico, salvamento
│   │   │   └── export/            pdf, docx, txt
│   │   ├── billing/               preço, checkout, webhook, regra de acesso
│   │   ├── account/
│   │   ├── cover-letters/, applications/, job-match/, quality/, phrases/
│   │   └── admin/
│   ├── components/ui/             shadcn/ui
│   └── lib/                       supabase, stripe, env, limites, logs
└── tests/
    ├── unit/
    └── e2e/                       login, edição, PDF e pagamento
```

## 4. Hospedagem e custos

### Comparação

| Opção | Chromium | São Paulo | Custo fixo | Avaliação |
|---|---|---|---|---|
| **Vercel Pro** | Sim, com `@sparticuz/chromium` | Sim | US$ 20/mês, com US$ 20 de crédito de uso | **Recomendada**: um projeto só, menos manutenção |
| Vercel Hobby | Sim | Preço de São Paulo só no Pro | US$ 0 | Proibida para uso comercial |
| Google Cloud Run | Sim, em Docker | Sim, mas sem domínio próprio direto nessa região | Uso + balanceador de carga | Mais configuração; o balanceador anula a economia |
| Render, 2 GB | Sim, em Docker | Não encontrei | US$ 25/mês | Alternativa se quiser preço fixo |

Limites da Vercel Pro: função de até 250 MB, até 4 GB de memória, 300 s por padrão (até 800 s) e resposta de 4,5 MB sem streaming. O PDF será enviado por streaming.

### Custo mensal previsto

| Item | Desenvolvimento | Lançamento |
|---|---|---|
| Vercel | US$ 0 (local) | US$ 20 |
| Supabase | US$ 0 (Free) | US$ 25 (Pro) |
| E-mail de login (Resend) | US$ 0 | US$ 0 até 100/dia e 3.000/mês |
| **Total fixo** | **US$ 0** | **US$ 45** |
| Opcional: domínio próprio no Supabase | n/a | + US$ 10 |

Mais o registro anual do domínio do site.

- **Supabase Free no lançamento não é recomendado:** o projeto pausa após 1 semana sem atividade, não tem backup e limita o banco a 500 MB. O Pro inclui 8 GB, 100 mil usuários ativos por mês e backup diário de 7 dias.
- **E-mail é obrigatório:** o envio embutido do Supabase é limitado a 2 por hora. Com mais de 100 cadastros ou recuperações de senha num dia, o Resend grátis para de enviar até o dia seguinte.
- **Custo de cada PDF:** cerca de US$ 0,0005, estimando 3 s com 2 CPUs e 4 GB em São Paulo (US$ 0,221 por hora de CPU e US$ 0,0183 por GB-hora). Mil PDFs custam perto de US$ 0,45, dentro do crédito.
- **Excedentes:** Vercel e Supabase cobram uso acima da franquia. O Supabase Pro vem com teto de gasto ativado; na Vercel, configuraremos um limite antes de publicar.

### Quanto sobra por venda

| Meio | Tarifa Stripe | Líquido de R$ 14,99 |
|---|---|---|
| Cartão nacional (3,99% + R$ 0,39) | R$ 0,99 | **R$ 14,00** |
| Pix (1,19%), se liberado | R$ 0,18 | **R$ 14,81** |

Com dólar hipotético a R$ 5,50, os US$ 45 equivalem a R$ 247,50: **18 vendas por mês no cartão** cobrem o custo fixo, sem contar impostos, IOF do seu cartão e reembolsos. Em reembolsos, fontes indicam que a tarifa original não volta; contestações de cartão são citadas a R$ 55 cada.

## 5. Riscos e pontos em aberto

1. **Pix pode exigir convite.** As páginas do Stripe divergem: uma diz que contas brasileiras aceitam Pix, outras marcam "invite only". Confira em Stripe > Configurações > Métodos de pagamento. O código servirá para os dois casos.
2. **Reembolso em 7 dias.** O art. 49 do CDC dá direito de arrependimento em compras pela internet, e há discussão sobre conteúdo digital já usado. Proposta: reembolso integral em até 7 dias, mesmo após baixar. Os textos legais precisam de revisão por advogado.
3. **Uma compra, várias pessoas.** Como a edição é ilimitada, alguém pode pagar uma vez e reescrever o currículo para outra pessoa. A especificação permite; não vou restringir.
4. **Login com Google** pode exibir o endereço do Supabase na tela de consentimento; o domínio opcional de US$ 10 deve resolver. A confirmar na etapa 2.
5. **Repositório público.** `AsuraKingDev/AsuraKingDev` é público e tem o nome que o GitHub usa para o README do perfil. Recomendo um repositório privado próprio.

## 6. Fontes

Preços e limites vieram de resultados de busca, pois este ambiente bloqueia o acesso direto à maioria dos sites. Alguns podem estar desatualizados: **confirme nas páginas oficiais antes de contratar**.

- Vercel: [preços](https://vercel.com/pricing), [limites](https://vercel.com/docs/functions/limitations), [São Paulo](https://vercel.com/docs/pricing/regional-pricing/gru1), [uso comercial](https://vercel.com/docs/limits/fair-use-guidelines)
- Supabase: [preços](https://supabase.com/pricing), [limites de e-mail](https://supabase.com/docs/guides/auth/rate-limits)
- Resend: [limites](https://resend.com/docs/knowledge-base/account-quotas-and-limits)
- Stripe: [preços no Brasil](https://stripe.com/en-br/pricing/local-payment-methods), [Pix](https://docs.stripe.com/payments/pix), [suporte por método](https://docs.stripe.com/payments/payment-methods/payment-method-support), [liberação por webhook](https://docs.stripe.com/checkout/fulfillment), [tarifas em 2026, fonte de terceiros](https://chargefy.io/blog/stripe-taxas-brasil-2026)
- Cloud Run: [preços](https://cloud.google.com/run/pricing), [regiões e domínios](https://docs.cloud.google.com/run/docs/locations)
- Render: [comparação que cita o preço](https://render.com/articles/railway-vs-fly-io)
- Direito de arrependimento: [ConJur](https://www.conjur.com.br/?p=478461), [Aurum](https://www.aurum.com.br/blog/direito-de-arrependimento/)
