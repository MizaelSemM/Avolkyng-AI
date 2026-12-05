<!-- Fonte: docs/PRD.md, seção 9. -->

## 9. Estratégia de IA

- **Separação de responsabilidades:** o modelo identifica alimentos e estima porções; a base calcula nutrientes.
- **Saída estruturada e validada:** formato fixo, com confiança por item e lista de dúvidas.
- **Faixa de estimativa:** a interface mostra intervalo, não número único, quando a confiança é baixa.
- **Aprendizado por correção:** correções do usuário alimentam "Meus alimentos" e a avaliação de qualidade, sem treinar modelos com dados de usuário sem consentimento específico.
- **Conjunto de testes interno:** montar um conjunto de fotos de pratos brasileiros com gramagem conhecida para medir erro antes do lançamento e a cada troca de modelo ou prompt.
- **Guardrails:** recusa de conteúdo clínico, de dietas extremas e de pedidos fora do escopo; encaminhamento a profissional quando necessário.
- **Versionamento:** cada análise guarda versão do modelo e do prompt, para investigar problemas e comparar custo e qualidade.
- **Custo:** meta de custo por análise definida após medição real, com alertas quando o custo médio por usuário passar do teto.
