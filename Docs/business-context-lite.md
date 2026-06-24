# Pulse+ IA — Copiloto de Suporte para a Clear IT

## 1. Dor real do cliente e visão geral do produto

**Dor real:** não é a demora em si — é a **dependência de conhecimento disperso e tribal**. Cada analista L1 reconstrói o diagnóstico do zero a cada chamado, porque a informação está espalhada (FreshService, KBs internos, portais de fabricante, múltiplos sites de busca) e sem padronização. Isso aparece como o problema central da 1ª e 2ª fase do atendimento: "diagnóstico do zero", "conhecimento tribal", "falta de padronização na descrição do chamado".

**Visão geral do produto:** um Copiloto de IA para Analistas de Suporte, integrado ao FreshService, que interpreta logs, consulta automaticamente as bases internas e externas, identifica casos similares, sugere diagnóstico e gera rascunho de resposta — substituindo a busca manual por entrega inteligente e imediata de conhecimento.

## 2. Quem sofre e como isso impacta os indicadores

| Quem sofre | Como sofre |
|---|---|
| Analistas L1 (sobretudo juniores) | Triagem lenta, diagnóstico do zero, dificuldade de escalonar corretamente |
| Analistas L2/L3 | Escalonamentos indevidos que poderiam ser evitados |
| Gestão de Produtos/Projetos | Problemas estruturais de processo |
| Clientes da Clear IT | Espera maior pela resolução |

**Indicadores afetados:**
- TMR/MTTR elevado
- Queda no FCR (resolução no primeiro contato)
- Mais escalonamento para L2/L3
- Risco de descumprir SLA
- Mais reabertura de chamados
- Queda em CSAT/NPS
- Downtime do cliente
- Custo operacional inflado (mais horas de trabalho, respostas mais lentas e heterogêneas)

## 3. Isso resolve o problema certo e entrega valor?

Sim — ataca a causa raiz (conhecimento disperso), não só o sintoma (tempo de resposta). Entrega valor por:

- Reduzir tempo de pesquisa manual e reaproveitar conhecimento de tickets antigos
- Aumentar autonomia do L1 e assertividade do diagnóstico
- Direcionar corretamente o escalonamento por nível
- Padronizar a comunicação com o cliente
- Reduzir MTTR e melhorar a experiência final

## 4. Investigação (perguntas em aberto antes de avançar)

- Qual é o TMR atual (por fase e por nível de analista)?
- Qual é o TMA dos analistas L1/L2/L3?
- Qual o aproveitamento real das múltiplas fontes hoje (FreshService, KBs internos, portais de fabricante)? Quanto desse conteúdo já resolveria o chamado se fosse encontrado a tempo?
- Quanto do conhecimento hoje é "tribal" (só na cabeça de alguns analistas) vs. documentado?

## 5. Especificação e regras

**História de usuário:**
> Como analista L1, preciso reduzir minha dependência de múltiplas fontes de informação dispersas e o tempo de consulta a elas, para diagnosticar e responder chamados com mais rapidez e consistência.

**Inegociáveis:**
- Caráter consultivo (a IA sugere, o analista decide)
- Segurança
- LGPD

**Critérios de aceite (MVP):**
- Comprovação do fluxo de inteligência ponta a ponta (log → consulta às bases → diagnóstico sugerido → rascunho de resposta)
- Integração funcional com o FreshService
- Métricas de qualidade e resolução acompanhadas (ex.: redução de TMR, aumento de FCR)