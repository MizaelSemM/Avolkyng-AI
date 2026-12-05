<!-- Fonte: docs/PRD.md, seções 14 e 15. -->

## 14. Requisitos não funcionais

- Interface responsiva e mobile-first; considerar PWA instalável.
- Acessibilidade básica (contraste, tamanhos de toque, rótulos).
- Segurança de autenticação, proteção contra força bruta e rate limiting.
- Controle de acesso por usuário em todas as rotas.
- Validação de todas as entradas (Zod) e de todas as respostas de IA.
- Registro de erros (Sentry) e monitoramento de disponibilidade.
- Metas de desempenho a definir nos testes: tempo de carregamento do dashboard e tempo de análise de foto.
- Backups do banco e plano de recuperação.
- Exclusão de dados mediante solicitação.
- Arquitetura preparada para expansão modular.
- Internacionalização preparada (português do Brasil primeiro).

## 15. Roadmap

**Fase 0 — Teste de demanda (antes de construir)**

- Landing page com demonstração e página de pré-venda.
- Meta Ads por 1 a 2 semanas e medição do custo por cadastro.
- Pré-venda anual com desconto e lista de espera.
- Decisão de seguir, ajustar ou parar conforme o critério definido na seção 17.

**Fase 1 — Fundação**

- Projeto Next.js, TypeScript, Tailwind e shadcn/ui, design system.
- Banco (Supabase + Prisma), ambientes, CI, Sentry e PostHog.
- Better Auth, e-mail transacional, consentimentos e LGPD básica.
- Carga da base TACO e modelo de alimentos.

**Fase 2 — Núcleo**

- Onboarding com meta calórica e limites de segurança.
- Dashboard "faltam X", diário e cadastro de alimentos.
- Análise por foto com cálculo pela base, correção e confirmação.
- Conjunto de testes de pratos brasileiros e medição de custo por análise.

**Fase 3 — Monetização antecipada**

- Planos, paywall com trial, plano anual e mensal, Pix e cartão, webhooks e controle de franquia.
- Testes de preço e cobrança transparente, com reembolso em até 7 dias.
- **Beta fechado pagante** com os inscritos da pré-venda; definição das metas de retenção D7 e D30.

**Fase 4 — Lançamento**

- Landing page definitiva e Meta Ads com um público e um ângulo, primeiros assinantes (somente P0).
- Vídeos curtos e páginas de SEO a partir da TACO.
- Programa de convite com recompensa.
- Ajustes por retenção, custo de IA e feedback.

**Fase 5 — Atrito zero e retenção**

- Texto, voz, código de barras, refeições salvas, peso, streak e resumo semanal.
- Orçamento básico (custo por refeição e proteína mais barata).
- Lembretes e revisão da retenção D7 e D30 contra as metas do beta.

**Fase 6 — Expansão do produto**

- Registro por WhatsApp, lembretes, planejador com lista de compras e assistente guiado.
- Gatilho: se a retenção D7 ficar abaixo da meta, o WhatsApp antecipa para a fase 5.
- Avaliar painel para nutricionistas.
