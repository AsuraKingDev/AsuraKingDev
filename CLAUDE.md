# Site de criação de currículos

Usuário monta o currículo, vê a prévia ao vivo, paga R$ 14,99 uma vez e baixa em PDF, DOCX e TXT.

- Requisitos: `docs/ESPECIFICACAO.md` (é a fonte da verdade)
- Decisões técnicas: `docs/ARQUITETURA.md`

## Forma de trabalho

- Uma etapa por vez (seção 11 da especificação). Ao fim: rodar projeto e testes, corrigir, resumir e **parar até o usuário aprovar**.
- Etapa atual: **1 entregue, aguardando aprovação**. Atualizar esta linha a cada etapa.
- Responder e escrever a interface em português do Brasil. Código e nomes de banco em inglês.
- Nada de botão falso ou função simulada sem avisar. Não inventar depoimentos, números ou logos.
- Consultar a documentação oficial antes de usar uma API; usar versões estáveis.

## Regras que não podem ser quebradas

- Sem IA e sem API paga por uso, exceto Stripe. Qualquer serviço pago novo exige aprovação prévia.
- Preço único: 1499 centavos (BRL), definido só no servidor. Sem planos, assinaturas ou outros preços.
- Uma compra libera um currículo. Cópia nasce bloqueada.
- Liberação só por webhook do Stripe com assinatura verificada e idempotente, nunca pela página de sucesso.
- PDF, DOCX, TXT e link público verificam a compra no servidor a cada acesso.
- RLS em todas as tabelas. O usuário nunca escreve em `purchases`, `stripe_events` ou `resume_share_links`.
- A chave secreta do Supabase só é usada em módulos com `import "server-only"`. Segredos fora do Git.
- Nunca registrar conteúdo de currículo em logs.
- Prévia e PDF usam o mesmo componente e a mesma paginação (`src/features/resume/render`). Não criar um segundo renderizador HTML.
- Mudança no banco só por nova migração em `supabase/migrations`, com teste de RLS.
- Mudança no formato do currículo exige aumentar `schemaVersion` e escrever a conversão.
- Tudo utilizável em 360 px, por teclado e em WCAG AA.

## Comandos

Ainda não existem: serão criados na etapa 2. Remover este aviso quando funcionarem.

```bash
npm run dev          # desenvolvimento
npm run build        # build de produção
npm run lint         # ESLint
npm run typecheck    # TypeScript
npm test             # testes unitários (Vitest)
npm run test:db      # políticas RLS
npm run test:e2e     # Playwright
npx supabase start   # banco local (requer Docker)
npm run db:reset     # recria o banco com migrações e exemplos
npm run db:types     # gera os tipos do banco
npm run stripe:listen # encaminha webhooks para o ambiente local
```
