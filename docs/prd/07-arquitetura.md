<!-- Fonte: docs/PRD.md, seção 8. -->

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
