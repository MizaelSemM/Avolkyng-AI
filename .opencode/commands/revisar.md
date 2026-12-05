---
description: Revisa as mudanças atuais contra AGENTS.md e o PRD
agent: plan
---

Revise as mudanças atuais (incluindo arquivos não rastreados) contra `AGENTS.md` e os arquivos relevantes de `docs/prd/`. Consulte também `docs/decisoes-em-aberto.md`.

Não altere arquivos. Aponte riscos por severidade, com arquivo e linha quando possível, especialmente:

- arquitetura Route Handler -> Use Case -> Service e DTOs com Zod;
- regra de negócio em Route Handler;
- IA identificando alimentos e macros calculados pela TACO;
- dados de saúde ou imagens em logs, Sentry ou PostHog;
- segredos no código;
- textos fora do português do Brasil;
- custo de IA: chamadas desnecessárias, falta de cache, franquia e modelo;
- segurança: autenticação, autorização por usuário, validação, rate limit e webhooks;
- testes e critérios de aceite.
