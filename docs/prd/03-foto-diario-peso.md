<!-- Fonte: docs/PRD.md, seções 6.4 a 6.7. -->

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
