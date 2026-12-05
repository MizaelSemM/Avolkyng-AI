<!-- Fonte: docs/PRD.md, seções 6.1 a 6.3. -->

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
