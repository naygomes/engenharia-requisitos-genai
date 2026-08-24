# Regras de Negócio (RN)— Sistema de Gestão de Eventos (Eventus)

## 1. Legenda — Significado das Colunas

Antes de apresentar as tabelas, segue a definição de cada coluna utilizada, para padronizar a leitura do documento:

| Coluna        | Significado                                                                                                               |
| ------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Código**    | Identificador único do item, usado para rastreabilidade em casos de uso, testes e modelagem.                              |
| **Descrição** | Enunciado da regra, escrito de forma verificável (o que o sistema deve fazer ou qual condição deve ser respeitada).       |
| **Origem**    | Stakeholder ou trecho do documento de elicitação de onde o item foi extraído/inferido — garante rastreabilidade da fonte. |
| **Impacto**   | Módulo(s) ou requisito(s) funcionais afetados caso a regra de negócio não seja corretamente implementada.                 |

---

## 2. Regras de Negócio (RN)

| Código | Descrição                                                                                                         | Origem                         | Impacto                                                                                                                                           |
| ------ | ----------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| RN01   | Nem todos os eventos permitem cancelamento de inscrição pelo participante; a permissão é configurável por evento. | Entrevista — Organizadores     | Afeta diretamente RF04; exige que o cadastro de evento (RF08) contemple um parâmetro "permite cancelamento" (sim/não), ainda sem prazo definido . |
| RN02   | Eventos podem ser gratuitos ou pagos.                                                                             | Entrevista — Equipe Financeira | Afeta RF14 e o fluxo de inscrição (RF02): eventos pagos exigem etapa adicional de confirmação de pagamento (RN04) antes da liberação.             |
| RN03   | O direito a reembolso não é universal — varia conforme condições ainda não especificadas.                         | Entrevista — Equipe Financeira | Afeta RF16; sem critério definido, o processo de reembolso não pode ser automatizado (risco de inconsistência entre casos).                       |
| RN04   | Determinadas inscrições só são liberadas (confirmadas) após confirmação do pagamento pela Equipe Financeira.      | Entrevista — Equipe Financeira | Afeta RF02, RF07 e RF15; impacta diretamente a definição do momento de reserva da vaga (RF09), ainda em aberto.                                   |
| RN05   | Atividades cadastradas no mesmo horário devem ocorrer simultaneamente (trilhas paralelas).                        | Entrevista — Organizadores     | Afeta RF12 e RF06; gera necessidade de validação de conflito de horário na inscrição do participante, ainda não definida.                         |
| RN06   | Quando o evento atinge a capacidade máxima, novos interessados devem ser direcionados a uma lista de espera.      | Entrevista — Organizadores     | Afeta RF09 e RF10; mecânica de funcionamento da fila (ordem, prazo de resposta, promoção automática) ainda não definida.                          |

---
