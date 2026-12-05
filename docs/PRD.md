# Avolkyng AI — Product Requirements Document (PRD) v1.2

*Versão 1.2 · Status: pronto para a fase 0 (teste de demanda) e o planejamento técnico do MVP · Modelo: SaaS B2C com assinatura · Dezembro de 2026*

**O que mudou da v1.0:** posicionamento focado em comida brasileira, paywall antecipado, meta calórica no onboarding, novos métodos de registro (voz, texto, código de barras), orçamento como recurso central, registro via WhatsApp (somente após o lançamento), arquitetura técnica definida e riscos de LGPD, saúde e anúncios tratados.

**O que mudou da v1.1:** paywall com trial no lugar do plano gratuito aberto, plano anual como principal, fase 0 de teste de demanda antes de construir, SEO e conteúdo como canais além do Meta Ads, gatilho de retenção que pode antecipar o WhatsApp, economia por assinante com metas de CAC, requisitos legais e fiscais, e lançamento reduzido ao P0.

---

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

## 5. Escopo do MVP e prioridades

| Prioridade | Funcionalidade |
| --- | --- |
| **P0 (essencial)** | Autenticação, onboarding com meta calórica, dashboard "faltam X", análise por foto com base TACO, correção e confirmação, diário alimentar, paywall com trial, plano anual e assinatura, controle de franquia de IA |
| **P1 (logo após o P0, ainda no beta)** | Registro por texto e voz, código de barras, refeições salvas e "repetir ontem", registro de peso, sequência de dias (streak), meta de água, resumo semanal |
| **P2 (pós-beta)** | Planejador com orçamento e lista de compras, assistente guiado, histórico comparativo, lembretes |
| **Futuro** | Registro por WhatsApp (após o lançamento), painel para nutricionistas, treino, integrações com dispositivos |

O chat aberto de IA **não** entra no MVP como conversa livre. Ele é substituído por ações guiadas (ver seção 6.9).

**Fase 0 (antes do P0):** landing page, anúncios e pré-venda anual para medir custo por cadastro e disposição de pagar (seção 3.1). O primeiro lançamento contém somente o P0; os itens P1 e P2 entram depois dos primeiros assinantes.

## 6. Requisitos funcionais

### 6.1 Autenticação e conta

- Cadastro, login e logout por e-mail e senha (Better Auth).
- Verificação de e-mail e recuperação de senha por e-mail transacional.
- Gerenciamento de sessão com cookies seguros.
- Confirmação de maioridade (18+) no cadastro.
- Exclusão de conta com apagamento dos dados pessoais, incluindo imagens, conforme LGPD.
- Controle de acesso: todo dado é acessível apenas pelo próprio usuário.

### 6.2 Onboarding inteligente

Questionário curto, em etapas, com barra de progresso. Dados coletados:

- Objetivo principal e secundários.
- Idade, sexo, altura, peso atual e, se aplicável, peso desejado (necessários para a meta calórica; coletados com consentimento explícito).
- Nível de atividade física.
- Preferências alimentares, restrições e alergias.
- Rotina alimentar e alimentos habituais.
- Orçamento aproximado semanal para alimentação.

**Meta calórica e de proteína:**

- Calculada por fórmula geral reconhecida (por exemplo Mifflin-St Jeor com fator de atividade) e apresentada como **estimativa inicial**, com aviso de que não substitui avaliação profissional.
- Limites de segurança: piso calórico mínimo, limite de velocidade de perda ou ganho de peso e bloqueio de metas extremas. Os valores exatos devem ser revisados por um nutricionista consultor antes do lançamento.
- O usuário pode ajustar a meta manualmente dentro dos limites.
- Perguntas de triagem (por exemplo gestação, diabetes, histórico de transtorno alimentar): quando houver sinal de risco, o app mostra orientação para procurar profissional e não gera meta de emagrecimento agressiva.

### 6.3 Dashboard

- Saudação personalizada e objetivo selecionado.
- Calorias e macros consumidos versus meta ("faltam X kcal e Y g de proteína").
- Refeições do dia e progresso do registro.
- Sequência de dias e meta de água.
- Atalho principal para registrar (foto, voz, texto, código de barras).
- Sugestões simples para fechar o dia (por exemplo "faltam 25 g de proteína: opções baratas").
- Todos os indicadores aparecem como estimativas, nunca como medições exatas.

### 6.4 Análise de refeição por foto (funcionalidade principal)

**Fluxo:**

1. O usuário tira ou escolhe uma foto.
2. O cliente redimensiona e comprime a imagem antes do envio.
3. O backend valida tipo, tamanho e limites de uso (franquia e rate limit).
4. A imagem vai para armazenamento privado.
5. O módulo de IA envia a imagem a um modelo multimodal com saída estruturada: lista de alimentos, porção estimada em gramas ou medidas caseiras, e confiança por item.
6. Cada alimento é associado a um item da base (TACO, base própria e produtos industrializados). Os macros são **calculados pela base** a partir da porção.
7. A tela mostra a faixa de calorias, macros, confiança e perguntas de refinamento (por exemplo "tinha óleo ou azeite?", "tamanho do prato?").
8. O usuário confirma ou corrige alimentos e quantidades.
9. O sistema salva a refeição e registra a correção para melhorar sugestões futuras ("Meus alimentos").

**Regras:**

- Quando a foto não permite identificar ingredientes ou porções, o app informa a incerteza e pede ajuda ao usuário, sem inventar precisão.
- Fotos que não são de comida são rejeitadas com mensagem amigável e não consomem franquia.
- A análise deve ter resposta percebida em poucos segundos; a meta de tempo será definida nos testes (seção 13).
- Imagens originais são apagadas após um prazo definido (sugestão inicial: 30 dias, ou imediatamente se o usuário preferir). Mantêm-se apenas os dados estruturados da refeição.

### 6.5 Registro por texto, voz e código de barras (P1)

- **Texto:** "2 ovos mexidos e 1 pão com manteiga" é interpretado e associado à base.
- **Voz:** áudio transcrito e tratado como texto.
- **Código de barras e rótulo:** consulta a base de produtos (por exemplo Open Food Facts e cadastro próprio). Produto não encontrado permite entrada manual.
- Todos os métodos terminam na mesma tela de confirmação e correção.

### 6.6 Diário alimentar

- Registrar café da manhã, almoço, jantar, lanches e outras refeições.
- Editar e excluir refeições.
- Refeições salvas e "repetir ontem".
- Histórico por dia e resumo nutricional diário.
- Cadastro de alimentos próprios do usuário.

### 6.7 Peso e medidas (P1)

- Registro de peso com data e gráfico de evolução.
- Lembrete opcional semanal.
- Medidas corporais opcionais.
- A meta calórica pode ser recalculada quando o peso mudar, com confirmação do usuário.

### 6.8 Orçamento e planejador (P2)

- Custo estimado por refeição e por semana, com preços de referência editáveis pelo usuário.
- "Proteína mais barata da semana".
- Lista de compras semanal com custo aproximado.
- Sugestões "com o que tenho em casa" (por texto ou foto da despensa).
- Substituição de alimentos respeitando preferências e restrições.
- Finalidade educativa e organizacional. O planejador usa a palavra "sugestão" e **não** emite dieta individualizada.

### 6.9 Assistente Avolkyng AI (guiado, P2)

- Ações guiadas em vez de chat livre no início, por exemplo: "o que como com 30 g de proteína e R$ 10?", "troque este ingrediente", "explique macros".
- Se o chat livre for liberado depois, deve recusar orientações clínicas (doenças, medicamentos, suplementação terapêutica, transtornos alimentares) e direcionar a nutricionista ou médico.
- Respostas devem usar a base de dados para números e registrar a pergunta para análise de qualidade.
- Limite de mensagens por plano, para controlar custo.

### 6.10 Retenção e engajamento

- Sequência de dias e conquistas simples.
- Resumo semanal automático (por exemplo "você bateu a proteína em 5 de 7 dias").
- Lembretes opcionais por e-mail ou notificação web.
- Metas de uso do app (registrar pelo menos 2 refeições por dia).

**Gatilho de retenção:** se a retenção D7 do beta ficar abaixo da meta definida na fase 3, ou se menos de 2 refeições por usuário ativo forem registradas por dia, os lembretes e o registro por WhatsApp sobem de prioridade, antes do planejador e do assistente guiado.

### 6.11 Assinaturas e paywall

- Sem plano gratuito permanente: após o onboarding o usuário vê o paywall e inicia um trial de 5 a 9 dias (duração a testar). Antes disso, pode usar 1 a 3 análises por foto gratuitas para ver o valor.
- Variações de trial a testar: trial com cartão cadastrado e primeiro mês por R$ 1 ou R$ 4,90, porque no Brasil pedir cartão reduz o início do trial.
- Plano Premium: análises por foto dentro da franquia mensal, registro por voz, texto e código de barras, histórico completo, orçamento e planejador, assistente guiado.
- Plano anual pré-selecionado (faixa de R$ 149 a R$ 179), com o mensal como alternativa (R$ 19,90 a R$ 24,90). Os valores são hipóteses a testar.
- Cobrança transparente: o valor realmente cobrado é o destaque, sem "equivalente semanal" enganoso; renovação informada; cancelamento em poucos cliques; e-mail antes da renovação anual.
- Formas de pagamento: cartão e Pix, com recorrência quando suportada pelo provedor.
- Reembolso em até 7 dias após a compra, conforme o direito de arrependimento do Código de Defesa do Consumidor.
- Franquia de análises definida só depois de medir o custo real por requisição, com teto por usuário para proteger a margem.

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

## 8. Arquitetura técnica

### 8.1 Stack escolhida

| Camada | Tecnologia |
| --- | --- |
| Frontend | Next.js (App Router) + React |
| Linguagem | TypeScript |
| UI | Tailwind CSS + shadcn/ui |
| Formulários e validação | React Hook Form + Zod |
| Backend | Next.js Route Handlers |
| Arquitetura de código | Services + Use Cases + DTOs |
| ORM | Prisma |
| Banco de dados | Supabase PostgreSQL |
| Armazenamento de imagens | Supabase Storage (bucket privado) |
| Autenticação | Better Auth |
| IA | API de modelo multimodal |
| Pagamentos | Mercado Pago ou Stripe (atrás de uma interface própria) |
| Hospedagem | Vercel |
| Analytics | PostHog |
| Monitoramento | Sentry |

**Componentes que a stack ainda não cobre e precisam ser escolhidos:**

- E-mail transacional (verificação, recuperação de senha, avisos de cobrança).
- Rate limiting e controle de franquia (por exemplo Redis serverless).
- Fila ou jobs em segundo plano (necessário para resumos e tarefas longas e, depois do lançamento, para o WhatsApp).
- Provedor de transcrição de voz (pode ser o mesmo da IA multimodal).
- Fonte e carga inicial da base de alimentos (TACO e produtos industrializados).

### 8.2 Organização em módulos

O projeto é dividido em módulos independentes, para que futuramente um módulo de treinos seja adicionado sem misturar regras com a nutrição:

- **Frontend:** páginas, componentes, formulários.
- **Application Layer:** Route Handlers, Use Cases, validação Zod, Services.
- **Nutrition:** refeições, alimentos, diário, planejamento, orçamento.
- **AI Engine:** análise de imagem, interpretação de texto e voz, assistente, avaliação de qualidade.
- **Billing:** planos, assinaturas, pagamentos, franquias, webhooks.
- **Identity:** usuários, perfil, consentimentos, permissões.
- **Messaging (após o lançamento):** WhatsApp, lembretes e notificações.
- **Infraestrutura:** Supabase PostgreSQL, Prisma, Storage, Vercel.

### 8.3 Camadas e responsabilidades

- **Route Handler:** recebe a requisição, autentica, valida a entrada com Zod e chama um Use Case. Não contém regra de negócio.
- **Use Case:** uma ação do sistema (por exemplo `AnalyzeMealPhoto`, `ConfirmMeal`, `StartSubscription`). Orquestra Services e aplica regras.
- **Service:** lógica reutilizável de um módulo (por exemplo `NutritionCalculator`, `FoodMatcher`, `QuotaService`).
- **DTO:** contratos de entrada e saída entre camadas; o modelo do banco nunca vai direto ao cliente.
- **Provedores atrás de interfaces:** `AIProvider`, `BillingProvider`, `StorageProvider`, `MessagingProvider`. Trocar Mercado Pago por Stripe, ou um modelo de IA por outro, não deve exigir mudar os Use Cases.

### 8.4 Decisões e cuidados técnicos

- **Better Auth com Prisma e Supabase:** o Supabase é usado como Postgres e Storage; a autenticação fica no Better Auth. Como o acesso ao banco passa pelo backend (Prisma), a autorização por usuário é feita nos Use Cases e testada; avaliar também políticas de segurança no banco como defesa extra.
- **Prisma em ambiente serverless:** usar conexão com pooling e limitar conexões por função.
- **Limites de tempo na Vercel:** análises de IA podem demorar; configurar tempo máximo adequado e resposta progressiva, e mover tarefas longas (relatórios e, depois do lançamento, WhatsApp) para fila. Conferir os limites vigentes do plano contratado.
- **Upload de imagens:** compressão no cliente, URL assinada ou envio autenticado, bucket privado, validação de tipo e tamanho no servidor.
- **IA com saída estruturada:** o modelo devolve JSON validado por Zod; respostas inválidas são rejeitadas ou refeitas e nunca chegam ao usuário sem validação.
- **Cache e custo:** reutilizar refeições salvas, usar modelo mais barato como primeira tentativa quando possível e medir custo por requisição desde o primeiro dia.
- **Pagamentos:** webhooks idempotentes e verificação de assinatura; fonte da verdade do plano é o banco, atualizado pelos webhooks.
- **Observabilidade:** Sentry para erros (sem dados de saúde nos logs), PostHog para eventos de produto, painel de custo de IA.
- **Ambientes:** desenvolvimento, preview e produção separados, com segredos fora do código.

### 8.5 Modelo de dados principal (resumo)

- `User`, `Session`, `Account` (Better Auth)
- `Profile` (objetivo, medidas, atividade, restrições, orçamento)
- `Consent` (tipo, versão do texto, data, revogação)
- `Goal` (meta calórica e de macros, origem: fórmula ou ajuste manual)
- `Food` (base TACO, produtos, alimentos do usuário; macros por 100 g, medidas caseiras)
- `Meal` (usuário, data, tipo de refeição, origem: foto, texto, voz, barcode; WhatsApp entra após o lançamento)
- `MealItem` (alimento, quantidade, macros calculados, confiança)
- `MealAnalysis` (imagem, resposta bruta da IA, versão do prompt/modelo, custo, correções do usuário)
- `SavedMeal`, `WeightEntry`, `WaterEntry`
- `Plan` e `Subscription`, `Payment`, `UsageQuota`
- `PriceReference` e `ShoppingList` (orçamento)
- `MessagingLink` (número verificado, opt-in e opt-out)
- `AuditLog` (ações sensíveis e exclusão de conta)

### 8.6 Endpoints principais (Route Handlers)

- `POST /api/meals/analyze-photo`, `POST /api/meals/analyze-text`, `POST /api/meals/analyze-barcode`
- `POST /api/meals` (confirmar), `PATCH /api/meals/:id`, `DELETE /api/meals/:id`
- `GET /api/diary?date=`, `GET /api/dashboard`
- `POST /api/weight`, `GET /api/progress`
- `POST /api/billing/checkout`, `POST /api/billing/webhook`, `POST /api/billing/cancel`
- `POST /api/account/export`, `DELETE /api/account`
- `POST /api/whatsapp/webhook` (somente após o lançamento)

## 9. Estratégia de IA

- **Separação de responsabilidades:** o modelo identifica alimentos e estima porções; a base calcula nutrientes.
- **Saída estruturada e validada:** formato fixo, com confiança por item e lista de dúvidas.
- **Faixa de estimativa:** a interface mostra intervalo, não número único, quando a confiança é baixa.
- **Aprendizado por correção:** correções do usuário alimentam "Meus alimentos" e a avaliação de qualidade, sem treinar modelos com dados de usuário sem consentimento específico.
- **Conjunto de testes interno:** montar um conjunto de fotos de pratos brasileiros com gramagem conhecida para medir erro antes do lançamento e a cada troca de modelo ou prompt.
- **Guardrails:** recusa de conteúdo clínico, de dietas extremas e de pedidos fora do escopo; encaminhamento a profissional quando necessário.
- **Versionamento:** cada análise guarda versão do modelo e do prompt, para investigar problemas e comparar custo e qualidade.
- **Custo:** meta de custo por análise definida após medição real, com alertas quando o custo médio por usuário passar do teto.

## 10. Monetização

- Assinatura recorrente com trial e paywall logo após o onboarding, sem plano gratuito permanente. Benchmarks de apps por assinatura mostram conversão cerca de 5x maior com paywall rígido do que com freemium; os dados vêm de apps de loja e devem ser confirmados na versão web.
- Plano anual como principal (R$ 149 a R$ 179) e mensal de R$ 19,90 a R$ 24,90 em teste A/B. Referência de preço no Brasil: streamings de entrada custam de R$ 19,90 a R$ 25,90 por mês.
- Pix e cartão; recorrência conforme o provedor.
- **Escolha entre Mercado Pago e Stripe:** comparar taxas, suporte a Pix e recorrência, qualidade da API de assinaturas, webhooks e conciliação. Implementar atrás da interface `BillingProvider` para não travar a decisão.
- Como o produto é web, evita-se a taxa das lojas de aplicativos.
- Conformidade com o Código de Defesa do Consumidor: informação clara, cancelamento fácil, comprovantes e reembolso em 7 dias.
- Margem por assinante = receita menos taxa de pagamento, custo de IA, custo de WhatsApp (quando o canal for ativado) e infraestrutura. Acompanhar mensalmente, junto com o payback do CAC por plano.

## 11. Segurança, privacidade e limites profissionais

### 11.1 LGPD

- Dados de saúde, peso e hábitos alimentares são tratados como dados pessoais sensíveis: consentimento explícito, específico e revogável, com texto versionado.
- Política de privacidade clara, retenção mínima e exclusão de conta com apagamento de dados e imagens.
- Exportação dos dados do usuário mediante solicitação.
- Definir encarregado de dados e fluxo de resposta a titulares.
- Contratos e avaliação dos operadores que recebem dados (IA, pagamentos, analytics, e-mail e, depois do lançamento, WhatsApp).
- Não enviar dados identificáveis desnecessários a provedores de IA; avaliar a política de uso de dados de cada provedor.
- PostHog e Sentry configurados para não registrar imagens, textos de refeições ou dados de saúde em eventos e logs.
- Plano de resposta a incidentes, considerando que o mercado já teve casos de vazamento de dados em apps do setor.

### 11.2 Limites profissionais

- O Avolkyng AI é ferramenta de organização e educação alimentar. Não substitui nutricionistas, não faz diagnóstico e não emite prescrição dietética individualizada.
- Linguagem do produto usa "estimativa" e "sugestão".
- Revisão do texto de metas, avisos e do assistente por um nutricionista consultor antes do lançamento, e verificação das normas do conselho profissional aplicáveis.

### 11.3 Saúde e bem-estar do usuário

- Piso calórico mínimo, limite de velocidade de perda de peso e bloqueio de metas extremas.
- Linguagem sem culpa, sem estímulo a jejuns extremos ou compensação alimentar.
- Detecção de sinais de risco (por exemplo relatos de restrição severa) com mensagem de apoio e encaminhamento a profissional.
- Opção de esconder calorias e focar em hábitos, para quem se sente mal com números.

### 11.4 Requisitos legais e fiscais

- CNPJ ou MEI para contratar os provedores de pagamento.
- Emissão de nota fiscal e definição do regime tributário com contador.
- Termos de uso e política de privacidade publicados antes do primeiro anúncio.
- Reembolso em até 7 dias para compras online.
- Conferir o nome Avolkyng AI no INPI, no domínio e nas redes sociais antes de investir em anúncios.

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

## 16. Riscos e mitigação

| Risco | Mitigação |
| --- | --- |
| Mercado saturado de contadores de calorias com IA | Foco em comida brasileira, orçamento; WhatsApp depois do lançamento |
| Imprecisão das estimativas | Base de dados calcula os macros, faixas de incerteza, correção pelo usuário, conjunto de testes |
| Custo de IA corroendo a margem | Medição por requisição, compressão de imagem, cache, franquias, alertas |
| Preço alto para o público | Testes de preço, plano anual, trial |
| Conversão baixa do trial para pago | Paywall após o onboarding, trial com demonstração clara do valor e 1 a 3 análises grátis |
| Vazamento ou uso indevido de dados de saúde | Minimização, consentimento, acesso restrito, logs sem dados sensíveis, plano de incidentes |
| Riscos a usuários vulneráveis (transtornos alimentares) | Limites de meta, triagem, linguagem cuidadosa, encaminhamento |
| Reprovação de anúncios de saúde | Criativos revisados pelas políticas, ângulos sem antes e depois |
| Custo e regras do WhatsApp | Validar antes de construir; fase 2 |
| Limites de tempo em ambiente serverless | Respostas progressivas e fila para tarefas longas |
| Dependência de um provedor de IA ou de pagamento | Interfaces de provedor e possibilidade de troca |
| Retenção baixa, típica de apps de saúde e fitness | Plano anual, streak, resumo semanal e gatilho para antecipar o WhatsApp |
| CAC maior que a margem do assinante | Teste de demanda na fase 0, anual primeiro, SEO e convites, teto de análises por usuário |

## 17. Decisões em aberto

1. Mercado Pago ou Stripe (critérios na seção 10).
2. Modelo de IA multimodal e custo por análise aceitável.
3. Duração do trial, número de análises grátis e franquia mensal do Premium.
4. Preço final do anual e do mensal.
5. Prazo de retenção das imagens (sugestão: 30 dias).
6. Provedores de e-mail, fila e rate limiting. O provedor de WhatsApp só será escolhido após o lançamento.
7. Fonte complementar de produtos industrializados além da TACO.
8. Nutricionista consultor para revisar metas, avisos e assistente.
9. Web e PWA no lançamento, com app de loja (por exemplo com Capacitor) após validar a demanda.
10. Critério de sucesso da fase 0: número mínimo de pré-vendas e custo máximo por cadastro.
11. Metas de retenção D7 e D30 que acionam o gatilho do WhatsApp.
12. CNPJ ou MEI e regime fiscal para emitir nota fiscal.

## 18. Fora do MVP e expansão futura

**Fora do MVP:**

- Treinos e personal trainer com IA.
- Integração com smartwatches e academias.
- Aplicativos nativos.
- Comunidade social e receitas em vídeo.
- Prescrição nutricional e acompanhamento clínico avançado.
- Chat de IA com conversa livre.

**Expansão após validação comercial:**

- Painel para nutricionistas acompanharem pacientes (canal de aquisição B2B2C).
- Módulo de treino integrado à alimentação.
- Integrações com dispositivos de atividade física.
- Planos avançados.

A expansão deve preservar a arquitetura modular descrita na seção 8.
