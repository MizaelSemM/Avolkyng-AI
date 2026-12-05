# Decisões em aberto

Este arquivo reúne o que ainda precisa de decisão antes de virar código. A fonte original é `docs/PRD.md`; nenhuma decisão aqui altera o PRD sem aprovação.

## Itens da seção 17 do PRD

Cópia integral de `docs/PRD.md`, seção 17:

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

## Observações da organização

Foram levantadas 25 observações ao dividir o PRD. Destas, 2 bloqueiam a Fase 0, 2 bloqueiam a Fase 1, 2 estão adiadas e 19 ficam para resolver depois (3 resolvidas e 2 com decisão provisória). A numeração O1–O25 é a da análise de organização e não corresponde à numeração da seção 17.

> Atualização: O19 e O21 foram adiados (sem pré-venda por enquanto; sem CNPJ). O20 e O25 continuam em aberto até a landing de lista de espera. O23 e O18 têm decisões provisórias. O15 e O17 permanecem em aberto.

### Bloqueiam a Fase 0

**O20. Pré-requisitos legais fora da Fase 0**
- **Origem:** §11.4 e §15 (Fase 0).
- **O que decidir:** para a landing de lista de espera, definir termos de uso, política de privacidade e verificação do nome no INPI, domínio e redes sociais. CNPJ/MEI fica para quando houver cobrança.
- **Por que bloqueia:** a §11.4 exige termos e privacidade publicados antes do primeiro anúncio e nome verificado antes de investir em anúncios.
- **Status:** em aberto até a landing de lista de espera.

**O25. Consentimento de pixel/PostHog e taxonomia de eventos**
- **Origem:** §12 (landing page) e §13 (eventos).
- **O que decidir:** mecanismo de consentimento para pixel e PostHog na landing de lista de espera; eventos mínimos dessa landing; depois, eventos para peso, água, texto/voz/código de barras, franquia esgotada, reembolso e exclusão de conta.
- **Por que bloqueia:** a landing page precisa instalar pixel e eventos de conversão com consentimento; sem isso, a Fase 0 não roda de forma compatível com a LGPD. A taxonomia completa pode ficar para depois.
- **Status:** em aberto até a landing de lista de espera.

### Bloqueiam a Fase 1

**O13. Retenção de imagens versus `MealAnalysis`**
- **Origem:** §6.4, §8.5 e §17.5.
- **O que decidir:** se `MealAnalysis` guarda a imagem, uma referência ou apenas metadados; prazo de retenção; rotina de exclusão; o que permanece depois de apagar a imagem.
- **Por que bloqueia:** define o modelo de dados e o uso do `StorageProvider` na Fase 1.
- **Status:** em aberto.

**O15. Exclusão de conta versus retenção fiscal**
- **Origem:** §6.1, §11.1 e §11.4.
- **O que decidir:** o que é apagado, anonimizado ou retido após a exclusão de conta; como conciliar o direito à exclusão com a guarda fiscal, contábil e de comprovantes de pagamento.
- **Por que bloqueia:** afeta o modelo de dados, o fluxo de exclusão e a política de privacidade da Fase 1.
- **Status:** em aberto.

### Adiados

**O19. Critério de sucesso da Fase 0**
- **Origem:** §3.1, §15 (Fase 0) e §17.10.
- **O que decidir (quando a pré-venda voltar):** número mínimo de pré-vendas e custo máximo por cadastro, antes de subir o primeiro anúncio; também o critério de seguir, ajustar ou parar.
- **Status:** adiado (sem pré-venda por enquanto; sem CNPJ).

**O21. Demonstração e pré-venda da Fase 0**
- **Origem:** §3.1 e §15 (Fase 0).
- **O que decidir (quando a pré-venda voltar):** se a demonstração da análise é real ou simulada; preço e desconto da pré-venda; reembolso; prazo de entrega; termos; como cobrar, considerando a necessidade de CNPJ/MEI.
- **Status:** adiado (sem pré-venda por enquanto; sem CNPJ).

### Resolver depois

**O1. Nome e local do arquivo-fonte**
- **Origem:** pasta `docs/`.
- **Resolução:** o export foi renomeado para `docs/PRD.md` (decisão 1-A), com conteúdo idêntico e checksum preservado.
- **Status:** resolvido.

**O2. Sobreposição das seções 3.1 e 3.2**
- **Origem:** mapeamento dos arquivos de `docs/prd/`.
- **Resolução:** as seções 3.1 e 3.2 ficam em `00-visao-e-publico.md`; `12-riscos-decisoes-e-futuro.md` aponta para lá (decisão 2-A).
- **Status:** resolvido.

**O3. Cabeçalho e changelog sem destino**
- **Origem:** cabeçalho do PRD (mudanças da v1.0 e da v1.1).
- **Resolução:** o cabeçalho e o changelog ficam somente em `docs/PRD.md`; o README registra a versão.
- **Status:** resolvido.

**O4. Dashboard mistura P0 e P1**
- **Origem:** §5 e §6.3.
- **O que decidir:** o dashboard P0 deve mostrar apenas a análise por foto ou já exibir streak, meta de água e atalhos para voz, texto e código de barras? A §6.3 descreve o produto final ou o P0?
- **Fase alvo:** antes da Fase 2.
- **Status:** em aberto.

**O5. Diário e peso misturam prioridades**
- **Origem:** §5, §6.6 e §6.7.
- **O que decidir:** refeições salvas e "repetir ontem" são P1; alimentos próprios e medidas corporais não têm prioridade explícita. Definir o que entra no P0/P1.
- **Fase alvo:** antes da Fase 2.
- **Status:** em aberto.

**O6. Premium vende recursos P1/P2**
- **Origem:** §5, §6.11 e §15.
- **O que decidir:** como o paywall do lançamento apresenta voz, texto, código de barras, orçamento, planejador e assistente guiado, que só chegam depois. "Em breve", fora do plano ou outro tratamento?
- **Fase alvo:** antes da Fase 3.
- **Status:** em aberto.

**O7. Ordem do paywall e das análises grátis**
- **Origem:** §6.11.
- **O que decidir:** a ordem entre onboarding, paywall, trial e 1 a 3 análises por foto gratuitas; o que o usuário vê primeiro.
- **Fase alvo:** antes da Fase 3.
- **Status:** em aberto.

**O8. Mecânica do trial**
- **Origem:** §6.11, §10 e §17.3/§17.4.
- **O que decidir:** duração do trial, cartão obrigatório ou não, primeiro mês a R$ 1 ou R$ 4,90, plano cobrado ao final, renovação e relação com o reembolso de 7 dias.
- **Fase alvo:** antes da Fase 3.
- **Status:** em aberto.

**O9. Franquia de IA é P0, mas o valor está em aberto**
- **Origem:** §5, §6.11 e §17.3.
- **O que decidir:** valor provisório da franquia no P0, regra de contagem (foto rejeitada conta?), teto por usuário e como medir o custo real antes do lançamento.
- **Fase alvo:** antes da Fase 3.
- **Status:** em aberto.

**O10. Margem exemplo da §3.2**
- **Origem:** §3.2 e §10.
- **O que decidir:** esclarecer a "margem mensal de cerca de R$ 20" com mensalidade de R$ 19,90 a R$ 24,90 e a definição de margem da §10; tratar como exemplo ilustrativo ou corrigir a premissa.
- **Fase alvo:** antes dos testes de preço (Fase 3).
- **Status:** em aberto.

**O11. Pix recorrente**
- **Origem:** §6.11 e §10.
- **O que decidir:** se o Pix não tiver recorrência no provedor escolhido, como funcionam mensalidade, renovação anual e cobrança.
- **Fase alvo:** antes da Fase 3.
- **Status:** em aberto.

**O12. Fotos rejeitadas e análises grátis**
- **Origem:** §6.4 e §6.11.
- **O que decidir:** como evitar abuso de análises grátis e de fotos rejeitadas, que não consomem franquia mas custam IA; definir rate limit e regra de contagem.
- **Fase alvo:** antes da Fase 2/3.
- **Status:** em aberto.

**O14. Correções do usuário versus treinamento**
- **Origem:** §6.4 e §9.
- **O que decidir:** separar personalização ("Meus alimentos") de treinamento de modelo; qual consentimento específico é necessário para usar correções em avaliação ou treino.
- **Fase alvo:** antes da Fase 2.
- **Status:** em aberto.

**O16. Campo "sexo" no onboarding**
- **Origem:** §6.2.
- **O que decidir:** o campo usado na fórmula Mifflin-St Jeor é sexo biológico? Quais opções existem e como tratar pessoas que não se encaixam? Como comunicar a finalidade.
- **Fase alvo:** antes da Fase 2 (onboarding).
- **Status:** em aberto.

**O17. Limites de segurança e triagem**
- **Origem:** §6.2, §11.2, §11.3 e §17.8.
- **O que decidir:** piso calórico, velocidade máxima de perda ou ganho, bloqueio de metas extremas e protocolo de triagem (gestação, diabetes, histórico de transtorno alimentar), com nutricionista consultor.
- **Fase alvo:** antes da Fase 2 (onboarding).
- **Status:** em aberto.

**O18. Consentimento, exportação e auditoria**
- **Origem:** §11.1, §8.5 e §8.6.
- **Decisão provisória:** consentimento versionado guardado na tabela `Consent`, com texto, versão e data; exportação em JSON sob solicitação.
- **Ainda em aberto:** fluxo de revogação, prazo de exportação e conteúdo/retenção do `AuditLog`.
- **Fase alvo:** Fase 1; revisar antes da implementação de LGPD.
- **Status:** decisão provisória.

**O22. Gatilho de retenção e "fase 2" do WhatsApp**
- **Origem:** §6.10, §15 (Fases 3, 5 e 6), §16 e §17.11.
- **O que decidir:** metas D7/D30 que acionam o gatilho; se o WhatsApp sobe para a Fase 5; e o que significa "fase 2" na tabela de riscos, provável inconsistência com a Fase 6.
- **Fase alvo:** antes do beta (Fase 3) e antes da Fase 5.
- **Status:** em aberto.

**O23. Provedores de e-mail, fila, rate limiting, transcrição e base de alimentos**
- **Origem:** §8.1, §17.6 e §17.7.
- **Decisão provisória:**
  - e-mail transacional via provedor com plano gratuito, a escolher no plano de implementação;
  - rate limiting no próprio banco no início;
  - fila não é necessária na Fase 1;
  - transcrição somente na Fase 4;
  - base de alimentos inicial = Tabela TACO, arquivo fornecido pelo responsável.
- **Ainda em aberto:** provedor de e-mail, provedor de transcrição, necessidade de fila quando o volume crescer e fonte complementar de produtos industrializados.
- **Fase alvo:** Fase 1 (provisório); transcrição na Fase 4.
- **Status:** decisão provisória.

**O24. Modelo de IA e teto de custo**
- **Origem:** §9, §8.4 e §17.2.
- **O que decidir:** modelo multimodal, modelo mais barato para a primeira tentativa, teto de custo por análise e alertas de custo por usuário.
- **Fase alvo:** antes da Fase 2 (análise por foto).
- **Status:** em aberto.
