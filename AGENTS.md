# Avolkyng AI

SaaS de nutrição com IA para o público brasileiro.
O usuário registra refeições por foto, áudio ou texto, acompanha metas e assina um plano com trial e opção anual.
A IA identifica alimentos; os valores nutricionais vêm da base TACO.

## Stack

Next.js (App Router) + TypeScript, Tailwind + shadcn/ui, React Hook Form + Zod, Prisma + Supabase PostgreSQL, Better Auth, Vercel, PostHog, Sentry.

## Arquitetura

- Route Handler -> Use Case -> Service. DTOs com Zod.
- Nenhuma regra de negócio em Route Handler.
- Provedores atrás de interfaces: `AIProvider`, `BillingProvider`, `StorageProvider` e `MessagingProvider` (pós-lançamento).
- Nunca chamar o SDK de um provedor direto de um Use Case.

## Regras inegociáveis

- A IA só identifica alimentos; os macros são calculados pela base TACO.
- Nunca registrar dados de saúde ou imagens em logs, Sentry ou PostHog.
- Segredos só em variáveis de ambiente, nunca no código.
- Textos e interface em português do Brasil.

## Fluxo de trabalho

- Planejar antes de codar; um passo pequeno por vez.
- Testar a cada passo.
- Fazer um commit pequeno por tarefa.
- Antes de cada tarefa, leia só os arquivos de `docs/prd/` relevantes (veja `docs/prd/README.md`), não o PRD inteiro.
- Se a tarefa depender de algo em `docs/decisoes-em-aberto.md`, pergunte antes de assumir.

## Documentação

- `docs/PRD.md`: fonte original; não editar.
- `docs/prd/`: PRD dividido por assunto.
- `docs/decisoes-em-aberto.md`: decisões pendentes.
- `docs/progresso.md`: checklist do roadmap.
