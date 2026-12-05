<!-- Fonte: docs/PRD.md, seções 1 a 4. -->

## 1. Visão e posicionamento

O Avolkyng AI ajuda brasileiros a registrar e entender o que comem com o mínimo de esforço: uma foto, um áudio ou uma mensagem. A IA identifica os alimentos, mas os números nutricionais vêm de uma base de dados confiável (Tabela TACO e outras fontes), e não são inventados pelo modelo.

> **Posicionamento:** o contador de calorias feito para a comida brasileira. Tire uma foto, veja o que comeu e coma bem gastando menos.

**Proposta de valor:** organização alimentar prática, honesta sobre a incerteza das estimativas e adaptada à realidade e ao bolso do brasileiro.

**Diferenciais frente aos concorrentes globais:**

1. Base e reconhecimento centrados em pratos brasileiros (prato feito, marmita, açaí, pão de queijo, delivery).
2. Macros calculados por base de dados, com faixa de estimativa e nível de confiança.
3. Nutrição com orçamento: custo por refeição, proteína mais barata, lista de compras.
4. Registro por WhatsApp, planejado para depois do lançamento.
5. Cobrança transparente, Pix e cancelamento simples.

## 2. Público de lançamento

O produto atende vários objetivos (emagrecer, ganhar peso, ganhar massa, manter, comer melhor), mas **o lançamento e os anúncios focam um único público**:

- **Público inicial (ICP):** adultos de 18 a 45 anos que querem emagrecer ou ganhar massa, preocupados com o orçamento, que já tentaram contar calorias e desistiram pelo trabalho de registrar.
- Os demais objetivos continuam disponíveis no produto, sem campanha própria no início.
- O usuário escolhe um objetivo principal e pode escolher objetivos secundários. Os objetivos não são categorias rígidas.
- Usuários menores de 18 anos não são atendidos (bloqueio no cadastro).

## 3. Objetivos de negócio

| Objetivo | Meta inicial |
| --- | --- |
| Primeiros assinantes pagantes | 50 assinantes ativos |
| Validar disposição a pagar | Testar 2 a 3 variações de preço e plano anual |
| Ativação | Primeira análise de refeição em até 24 horas após o cadastro |
| Retenção | Acompanhar D1, D7 e D30 desde o beta |
| Custo de IA controlado | Custo de IA por usuário ativo abaixo de um teto a definir após medição real |
| Validar Meta Ads | CAC e payback medidos com dados reais |
| Validação de demanda (fase 0) | Pré-venda anual e custo por cadastro medidos antes do desenvolvimento completo |

Ordem de grandeza para planejamento (premissas a validar na fase 0 e no beta): com 5% de conversão de cadastro para pago, são necessários cerca de 1.000 cadastros para 50 assinantes. Com custo de R$ 4 por cadastro, o CAC estimado é de cerca de R$ 80. O plano anual (R$ 149 a R$ 179) paga o anúncio no ato da compra; no mensal, o retorno leva cerca de 4 meses.

### 3.1 Teste de demanda (fase 0)

Antes de construir o produto completo, o Avolkyng AI valida se as pessoas pagam.

- Landing page com demonstração da análise de um prato brasileiro.
- Anúncios no Meta por 1 a 2 semanas, medindo custo por cadastro.
- Pré-venda anual com desconto e lista de espera.
- Critério para seguir: número mínimo de pré-vendas e custo máximo por cadastro, definidos antes de subir o primeiro anúncio (seção 17).
- Se o critério não for atingido, ajustar a mensagem, o preço ou o público antes de desenvolver o P0 completo.

### 3.2 Economia por assinante (premissas ilustrativas)

| Item | Valor de exemplo |
| --- | --- |
| Custo por cadastro | R$ 4 |
| Conversão de cadastro para pago | 5% |
| CAC resultante | cerca de R$ 80 |
| Margem mensal por assinante (plano mensal) | cerca de R$ 20 |
| Payback no plano mensal | cerca de 4 meses |
| Payback no plano anual (R$ 149) | no ato da compra |

Os valores são hipóteses e devem ser substituídos pelos números reais da fase 0 e do beta. O custo por análise de foto precisa ficar bem abaixo da margem do plano, com teto de análises por usuário.

## 4. Princípios do produto

1. **Atrito mínimo:** cada passo a menos no registro aumenta o uso.
2. **Honestidade nos números:** estimativas aparecem como faixas, com confiança e possibilidade de correção.
3. **A IA identifica, a base calcula:** o modelo não é fonte de valores nutricionais.
4. **Educação, não prescrição:** o Avolkyng AI organiza e sugere; não substitui nutricionista.
5. **Monetização cedo e transparente:** o paywall entra antes do lançamento e a cobrança é clara.
6. **Arquitetura modular:** novos módulos (como treino) entram sem misturar regras.
