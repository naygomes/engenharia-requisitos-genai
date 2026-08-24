# Uso de IA Generativa na Atividade de Engenharia de Requisitos

**Projeto de referência:** Sistema de Gestão de Eventos (Eventus)

Este documento registra, de forma transparente, como a ferramenta de IA generativa foi utilizada na elaboração da análise de requisitos e dos artefatos de especificação do projeto Eventus.

---

## 1. Ferramenta de GenAI Utilizada

- **Ferramenta:** Claude (Anthropic), modelo **Sonnet**, acessado via interface de chat (claude.ai).
- **Modo de uso:** conversa interativa e iterativa, em múltiplas rodadas, a partir do documento de elicitação de requisitos fornecido pelo aluno.
- **Recursos utilizados dentro da ferramenta:** geração de texto e de artefatos visuais, via o módulo de visualização interno do Claude.

---

## 2. Como a IA Apoiou as Diferentes Etapas da Atividade

| Etapa                                                   | Apoio da IA                                                                                                                                                                                                                                                           |
| ------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Leitura e organização do documento de elicitação** | A IA reestruturou o texto bruto (colado em formato livre) em Markdown padronizado, preservando o conteúdo original sem adicionar ou remover informações.                                                                                                              |
| **2. Classificação dos requisitos**                     | A IA analisou o documento de elicitação e o classificou em Requisitos Funcionais (RF), Requisitos Não Funcionais (RNF) e Regras de Negócio (RN), atribuindo códigos de rastreabilidade e organizando por módulo (Participante, Organizador, Financeiro, Palestrante). |
| **3. Identificação de lacunas e ambiguidades**          | A IA cruzou as regras de negócio com os requisitos funcionais para apontar onde havia informação insuficiente, gerando perguntas objetivas para uma nova rodada de entrevistas.                                                                                       |
| **5. Elaboração dos artefatos**                         | A IA produziu, de forma detalhada: histórias de usuário com critérios de aceitação, casos de uso completo, um wireframe de baixa fidelidade.                                                                                                                          |
| **6. Rastreabilidade**                                  | A IA consolidou uma matriz relacionando RF/RN ↔ histórias de usuário ↔ caso de uso ↔ lacuna pendente, facilitando a auditoria do conjunto de artefatos.                                                                                                               |

---

## 3. Sugestões Aceitas

- **Classificação RF / RNF / RN com códigos de rastreabilidade** — mantida em todos os artefatos subsequentes como padrão de referência.
- **Formato de histórias de usuário com critérios de aceitação (Given/When/Then)** — adotado por ser um padrão reconhecido em engenharia ágil de requisitos e por deixar explícitos os cenários de teste.
- **Casos de uso detalhados com fluxo alternativo e de exceção** — aceito como complemento às histórias de usuário, já que estas não capturam bem exceções e regras de negócio condicionais.
- **Recomendação de protótipo em baixa fidelidade, e não em alta fidelidade** — aceita sob a justificativa de que investir em alta fidelidade antes de resolver as lacunas de regra de negócio geraria retrabalho.

## 4. Sugestões Descartadas ou Modificadas

- **Nível de detalhe dos artefatos textuais foi ajustado ao longo da atividade.** Nas primeiras interações, a IA gerou tabelas mais simples (sem colunas de origem, prioridade ou critério de aceitação); essas versões foram substituídas por tabelas mais completas e que trouxessem mais detalhes de cada requisito/regra.
- **Geração de diagrama de casos de uso em formato gráfico foi descartada em favor de uma representação tabular (ator × caso de uso).** Justificativa: com 5 atores e 18 requisitos funcionais, um diagrama UML visual ficaria denso e de difícil compreensão; a tabela comunica a mesma informação com mais clareza.

---

## 5. Por que os Artefatos Escolhidos Foram Considerados os Mais Adequados

| Artefato                                                                                | Adequação ao projeto                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Histórias de usuário + critérios de aceitação**                                       | O documento de elicitação já trazia falas diretas dos stakeholders, facilmente convertidas em histórias no formato "Como... quero... para...". O modelo permite expressar, de forma testável, tanto o caminho feliz quanto os casos de borda relacionados às regras de negócio.                                                                                                                                   |
| **Casos de uso detalhados**                                                             | O projeto tem múltiplos atores interagindo em um mesmo processo (participante, organizador, equipe financeira) e diversas regras condicionais. Casos de uso capturam fluxo principal, alternativo e de exceção de forma mais completa do que uma história de usuário isolada — essencial para representar, por exemplo, o que acontece quando o evento não permite cancelamento ou quando não há vaga disponível. |
| **Wireframe de baixa fidelidade**                                                       | Como diversas regras de negócio centrais ainda não estavam definidas pelos stakeholders, um protótipo de alta fidelidade correria o risco de embutir decisões prematuras. O wireframe de baixa fidelidade valida apenas a estrutura de informação das telas, adiando decisões visuais e de comportamento até a resolução das lacunas.                                                                             |
| **Casos de uso em formato tabular (em vez de gráfico)** e **Matriz de rastreabilidade** | Ambos priorizam legibilidade e rastreabilidade (RF ↔ RN ↔ artefato ↔ lacuna) em vez de uma representação puramente gráfica, mais adequada a um número menor de atores/casos de uso do que os 5 atores e 18 requisitos funcionais deste projeto.                                                                                                                                                                   |

---
