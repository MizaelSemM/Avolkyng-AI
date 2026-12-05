<!-- Fonte: docs/PRD.md, seções 12 e 13. -->

## 12. Aquisição e Meta Ads

**Funil:** anúncio → landing page → cadastro → onboarding com meta → paywall com trial → assinatura.

**Criativos iniciais (um ângulo por vez):**

- Demonstração da análise de uma refeição brasileira por foto.
- "Quanto custa comer bem na semana" (orçamento).
- Registro rápido por voz ou texto (o WhatsApp só entra nos anúncios depois do lançamento do recurso).

**Cuidados com as políticas de anúncios de saúde:** sem antes e depois, sem texto que indique características pessoais de quem vê o anúncio (por exemplo peso ou condição de saúde), sem promessas de resultado e sem alegações médicas. Revisar criativos antes de subir.

**Landing page:** proposta clara em uma frase, demonstração curta, prova social quando existir, FAQ sobre precisão e privacidade, e política de cobrança visível. Instalar pixel e eventos de conversão com consentimento.

**Canais além do Meta Ads:**

- Vídeos curtos (Reels e TikTok) analisando pratos brasileiros, com demonstração do app.
- Páginas de SEO geradas a partir da tabela TACO (por exemplo "quantas calorias tem pão de queijo?"), cada uma com chamada para testar a análise por foto.
- Programa de convite com recompensa (por exemplo 1 mês grátis para quem convida e para o convidado).
- Parcerias com criadores e nutricionistas, com linguagem adequada às regras de anúncios de saúde.

**Teste de mensagem:** testar nos anúncios se "comida brasileira" converte mais que "calorias por foto", com pelo menos dois ângulos por semana, antes de investir em marca.

**Distribuição:** o produto nasce como web responsivo (PWA). Empacotar como app de loja (por exemplo com Capacitor) só depois de validar a demanda, pois as lojas dão descoberta orgânica, mas cobram taxa de 15% a 30%.

## 13. Métricas e eventos

**Métricas de negócio:** visitantes, cadastros, ativação (primeira análise em 24 horas), retenção D1, D7 e D30, início de trial, conversão de trial para pago, participação do plano anual, CAC, payback, MRR, churn, custo de IA por usuário ativo e margem de contribuição.

**Métricas de qualidade da IA:** taxa de correção por refeição, erro médio contra o conjunto de testes, tempo de resposta e taxa de falhas.

**Métricas de aquisição orgânica:** sessões e cadastros das páginas de SEO, convites enviados e aceitos, cadastros por canal e custo por cadastro por ângulo de anúncio.

**Eventos no PostHog (exemplos):** `signup_completed`, `onboarding_completed`, `goal_generated`, `photo_uploaded`, `analysis_completed`, `analysis_corrected`, `meal_confirmed`, `paywall_viewed`, `checkout_started`, `subscription_started`, `subscription_canceled`, `streak_reached`, `weekly_summary_opened`.

Testes A/B de preço e de ordem do paywall são suportados desde o início. Eventos adicionais: trial\_started, trial\_converted, annual\_selected, referral\_sent e seo\_page\_cta\_clicked.
