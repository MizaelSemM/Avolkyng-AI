<!-- Fonte: docs/PRD.md, seções 16 a 18. As seções 3.1 e 3.2 estão em 00-visao-e-publico.md. -->

> As seções 3.1 e 3.2 estão em [00-visao-e-publico.md](00-visao-e-publico.md).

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
