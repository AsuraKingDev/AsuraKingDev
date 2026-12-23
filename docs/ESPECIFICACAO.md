# Especificação: site de criação de currículos

Nome do site: [NOME DO SITE]
Idioma: português do Brasil. Moeda: BRL.
Público: pessoas procurando emprego, muitas usando só o celular.

## Objetivo

O usuário cria a conta, monta o currículo com liberdade total de edição, vê o resultado em tempo real, paga R$ 14,99 uma única vez e baixa o currículo em PDF.

## Restrições

- Não usar IA nem qualquer API paga por uso. O Stripe é a única exceção.
- Não criar plano grátis, assinatura, mensalidade nem outros preços.
- Se alguma função exigir um serviço pago, avisar e pedir aprovação antes.

## Stack

- Next.js (App Router), TypeScript, Tailwind CSS e shadcn/ui
- Supabase: Postgres, Auth e Storage
- Stripe Checkout e webhooks
- TipTap (texto rico), dnd-kit (arrastar e soltar), Zod (validação)
- PDF gerado no servidor com Chromium/Playwright

Usar versões estáveis atuais e consultar a documentação oficial. Antes de escolher a hospedagem, confirmar que ela suporta a geração de PDF com Chromium e informar os custos e limites.

## 1. Login e conta

- Cadastro com e-mail e senha, confirmação de e-mail e login com Google
- Recuperação e troca de senha
- Senhas gerenciadas só pelo Supabase Auth, nunca em tabela própria
- Rotas protegidas e limite de tentativas de login
- Página da conta: dados, compras, exportar dados e excluir conta

## 2. Pagamento

Produto único: 1 currículo por R$ 14,99, pagamento único.

### Antes de pagar

- Com a conta criada, o usuário monta o currículo e vê a prévia com marca d'água
- O preço de R$ 14,99 aparece na página inicial, na página de preço e no editor, desde o começo
- O download fica bloqueado, com botão "Baixar por R$ 14,99"

### Depois de pagar

- Libera somente aquele currículo, sem marca d'água
- Edições, trocas de modelo e downloads desse currículo são ilimitados
- Outro currículo, inclusive uma cópia, exige um novo pagamento de R$ 14,99

### Regras técnicas

- Stripe Checkout em modo de pagamento único (`payment`), com cartão e também Pix, se disponível na conta Stripe
- Valor definido no servidor: 1499 centavos. Nunca aceitar preço enviado pelo navegador
- Vincular cada pagamento ao usuário e ao currículo
- Liberar somente por webhook com assinatura verificada, nunca pela página de sucesso
- Webhooks idempotentes, registrando os eventos processados
- Tratar pagamento pendente, aprovado, recusado, expirado e reembolsado. Reembolso total bloqueia novos downloads
- Impedir cobrança duplicada do mesmo currículo
- Verificar a compra no servidor a cada download
- Aplicar a marca d'água também na impressão pelo navegador
- Mostrar a política de reembolso antes da compra

## 3. Editor (parte mais importante)

Desktop: edição à esquerda e prévia A4 à direita. Celular: abas "Editar" e "Visualizar".

### Conteúdo, tudo editável

- Foto opcional (recorte, formato, ocultar), nome, cargo, contatos e links
- Resumo, experiência, formação, habilidades, idiomas, cursos, certificados, projetos, voluntariado e referências
- Seções personalizadas ilimitadas
- Renomear, ocultar, duplicar, excluir e reordenar qualquer seção ou item
- Nenhum campo obrigatório para salvar
- Texto rico: negrito, itálico, listas e links

### Design, tudo editável

- Fontes, tamanhos, cores, espaçamentos, margens e alinhamento
- 1 ou 2 colunas, com seções movidas entre elas
- Ícones, divisores e estilo dos títulos e do cabeçalho
- Trocar de modelo sem perder conteúdo

### Experiência

- Salvamento automático com indicador de status
- Desfazer e refazer, histórico de versões e zoom
- Quebras de página visíveis, sem cortar itens ao meio
- Vários currículos por conta, cada um com status "Rascunho" ou "Liberado"
- Corretor ortográfico nativo do navegador ativado

## 4. Modelos

Criar 8 modelos realmente diferentes: clássico, moderno, minimalista, executivo, criativo, tecnologia, primeiro emprego e compatível com ATS. Todos usam a mesma estrutura de dados e estão incluídos nos R$ 14,99.

## 5. Exportação

- PDF em A4 idêntico à prévia, com texto selecionável, nunca como imagem
- DOCX e TXT incluídos na compra
- Link público opcional para currículos pagos: desativado por padrão, endereço não adivinhável, noindex e opção de revogar

## 6. Recursos extras, sem IA

Implementar só depois que o núcleo estiver funcionando:

- Comparação com a vaga: o usuário cola o anúncio e um algoritmo próprio mostra as palavras-chave ausentes
- Checklist de qualidade por regras: contato ausente, datas inconsistentes, texto longo demais, seções vazias. Sem prometer contratação
- Biblioteca de frases e exemplos prontos por profissão, escritos no próprio projeto e editáveis
- Carta de apresentação com modelos preenchíveis e o mesmo visual do currículo
- Títulos das seções em português, inglês e espanhol; o conteúdo é traduzido pelo usuário
- Painel de candidaturas: enviado, entrevista, proposta, recusado
- QR code para portfólio ou LinkedIn
- Painel administrativo: usuários, vendas, receita e modelos, sem exibir o conteúdo dos currículos

## 7. Páginas

Início, modelos, preço, perguntas frequentes, login, cadastro, painel, editor, conta, termos, privacidade, reembolso e contato. Não inventar depoimentos, números de usuários ou logos de empresas.

## 8. Design

- Identidade própria e profissional, sem aparência de template genérico
- Mostrar o editor e os modelos reais na página inicial
- Mobile first, modo claro e escuro (o currículo mantém suas cores)
- Acessibilidade WCAG AA, navegação por teclado e estados de carregamento, vazio e erro

## 9. Segurança e LGPD

- Row Level Security em todas as tabelas: cada usuário acessa só os próprios dados
- O usuário não pode alterar o status de pagamento
- Validação no servidor, sanitização do texto rico e proteção contra XSS
- Uploads com limite de tipo e tamanho, em armazenamento privado
- Limite de uso em login e geração de PDF
- Chaves secretas só no servidor, em variáveis de ambiente e fora do Git
- Consentimento para cookies não essenciais, exportação e exclusão de dados
- Não registrar conteúdo de currículos nos logs

## 10. Banco de dados

Tabelas sugeridas: `profiles`, `resumes` (conteúdo e design em JSONB versionado), `resume_versions`, `templates`, `purchases`, `stripe_events`, `cover_letters` e `job_applications`. Incluir migrações, índices, políticas RLS e dados de exemplo.

## 11. Etapas

1. Arquitetura, esquema do banco e estrutura de pastas
2. Autenticação e banco
3. Editor, prévia e salvamento
4. Modelos e PDF
5. Stripe e liberação do currículo
6. Páginas públicas
7. Recursos extras
8. Testes finais e publicação

Ao fim de cada etapa: rodar o projeto e os testes, corrigir os erros, resumir o que foi feito e aguardar aprovação. Não deixar botões falsos nem funções simuladas sem avisar.

## 12. Critérios de aceite

- Criar conta, editar, sair e voltar sem perder dados
- PDF igual à prévia, inclusive com 2 ou mais páginas
- Sem pagamento, o servidor recusa PDF, DOCX e TXT
- Um pagamento de teste de R$ 14,99 libera só o currículo comprado
- Webhook repetido não gera compra duplicada
- Duplicar um currículo pago cria um rascunho bloqueado
- Um usuário não consegue abrir o currículo privado de outro
- Editor totalmente utilizável em tela de 360 px
- Testes automatizados de login, edição, PDF e pagamento

Entregar também `.env.example` e um README com a configuração de Supabase, Stripe, webhooks e publicação.
