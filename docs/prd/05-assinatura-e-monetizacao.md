<!-- Fonte: docs/PRD.md, seções 6.11 e 10. -->

### 6.11 Assinaturas e paywall

- Sem plano gratuito permanente: após o onboarding o usuário vê o paywall e inicia um trial de 5 a 9 dias (duração a testar). Antes disso, pode usar 1 a 3 análises por foto gratuitas para ver o valor.
- Variações de trial a testar: trial com cartão cadastrado e primeiro mês por R$ 1 ou R$ 4,90, porque no Brasil pedir cartão reduz o início do trial.
- Plano Premium: análises por foto dentro da franquia mensal, registro por voz, texto e código de barras, histórico completo, orçamento e planejador, assistente guiado.
- Plano anual pré-selecionado (faixa de R$ 149 a R$ 179), com o mensal como alternativa (R$ 19,90 a R$ 24,90). Os valores são hipóteses a testar.
- Cobrança transparente: o valor realmente cobrado é o destaque, sem "equivalente semanal" enganoso; renovação informada; cancelamento em poucos cliques; e-mail antes da renovação anual.
- Formas de pagamento: cartão e Pix, com recorrência quando suportada pelo provedor.
- Reembolso em até 7 dias após a compra, conforme o direito de arrependimento do Código de Defesa do Consumidor.
- Franquia de análises definida só depois de medir o custo real por requisição, com teto por usuário para proteger a margem.

## 10. Monetização

- Assinatura recorrente com trial e paywall logo após o onboarding, sem plano gratuito permanente. Benchmarks de apps por assinatura mostram conversão cerca de 5x maior com paywall rígido do que com freemium; os dados vêm de apps de loja e devem ser confirmados na versão web.
- Plano anual como principal (R$ 149 a R$ 179) e mensal de R$ 19,90 a R$ 24,90 em teste A/B. Referência de preço no Brasil: streamings de entrada custam de R$ 19,90 a R$ 25,90 por mês.
- Pix e cartão; recorrência conforme o provedor.
- **Escolha entre Mercado Pago e Stripe:** comparar taxas, suporte a Pix e recorrência, qualidade da API de assinaturas, webhooks e conciliação. Implementar atrás da interface `BillingProvider` para não travar a decisão.
- Como o produto é web, evita-se a taxa das lojas de aplicativos.
- Conformidade com o Código de Defesa do Consumidor: informação clara, cancelamento fácil, comprovantes e reembolso em 7 dias.
- Margem por assinante = receita menos taxa de pagamento, custo de IA, custo de WhatsApp (quando o canal for ativado) e infraestrutura. Acompanhar mensalmente, junto com o payback do CAC por plano.
