<!-- Fonte: docs/PRD.md, seção 7. -->

## 7. Registro por WhatsApp (somente após o lançamento)

Esta funcionalidade não faz parte do MVP nem do lançamento. Só começa depois que o app estiver no ar e que pagamento, retenção e custo de IA tiverem sido validados. Exceção: se a retenção D7 do beta ficar abaixo da meta (ver 6.10), os lembretes por WhatsApp podem ser antecipados.

**Ideia:** o usuário registra refeições conversando com o Avolkyng AI no WhatsApp (foto, áudio ou texto), recebe a estimativa com botões "confirmar" e "corrigir", e o registro cai no mesmo diário do app.

**Requisitos:**

- Integração com a API oficial do WhatsApp Business Platform (via provedor oficial).
- Vínculo do número à conta por código ou link de verificação, com consentimento explícito.
- Webhook que confirma o recebimento rapidamente e processa a análise em segundo plano (fila).
- Fluxo de confirmação e correção por botões.
- Resumo diário e lembretes via templates aprovados pela Meta.
- Limite de mensagens por usuário e proteção contra abuso.
- Opt-out simples a qualquer momento.
- Aviso sobre tratamento de dados de saúde por esse canal.

**A validar antes de construir:** custo atual por conversa/mensagem, regras de templates e janela de atendimento, e margem por assinante com o canal ativo.
