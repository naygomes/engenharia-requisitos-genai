# Dúvidas e Lacunas — Sistema de Gestão de Eventos (Eventus)

## 1. Legenda — Significado das Colunas

| Coluna                                 | Significado                                                                                                                                                                       |
| -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código**                             | Identificador único do item, usado para rastreabilidade nas próximas rodadas de elicitação e nos artefatos de especificação.                                                      |
| **Ponto Ambíguo / Ponto Crítico**      | Descrição sucinta da informação incompleta, contraditória ou não especificada no documento de elicitação original.                                                                |
| **Requisito/Regra Afetada**            | Código do Requisito Funcional (RF) ou Regra de Negócio (RN) que fica sujeito a múltiplas interpretações ou risco de implementação incorreta enquanto o ponto não for esclarecido. |
| **Pergunta a Formular ao Stakeholder** | Pergunta objetiva sugerida para ser levada à próxima rodada de entrevistas, com o objetivo de eliminar a ambiguidade.                                                             |
| **Descrição do Risco**                 | Consequência técnica ou de negócio caso a inconsistência não seja resolvida antes da modelagem/implementação.                                                                     |

---

## 2. Ambiguidades, Inconsistências e Pontos a Esclarecer

### 2.1 Ambiguidades (informação incompleta, que gera múltiplas interpretações)

| Código | Ponto Ambíguo                                                                                          | Requisito/Regra Afetada | Pergunta a Formular ao Stakeholder                                                                                                                                        |
| ------ | ------------------------------------------------------------------------------------------------------ | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1     | Prazo-limite para cancelamento não definido.                                                           | RF04 / RN01             | "Existe um prazo mínimo antes do evento para permitir cancelamento? Esse prazo é fixo ou configurável por evento?"                                                        |
| A2     | Critérios de elegibilidade para reembolso não definidos.                                               | RF16 / RN03             | "O reembolso depende do prazo de cancelamento, do tipo de evento, de aprovação manual da Equipe Financeira, ou de combinação desses fatores?"                             |
| A3     | Funcionamento da lista de espera não especificado (ordem de promoção, prazo de resposta, notificação). | RF10 / RN06             | "A promoção da lista de espera é automática (ordem de chegada) ou manual? Há prazo para o participante confirmar a vaga liberada antes de passar para o próximo da fila?" |
| A4     | Condição de emissão do certificado (automática vs. dependente de presença) não definida.               | RF05                    | "A emissão do certificado exige registro de presença (check-in)? Como esse registro será feito?"                                                                          |
| A5     | Canal de envio de comprovantes e notificações não definido.                                            | RF03                    | "As notificações serão enviadas por e-mail, SMS, aplicativo, ou múltiplos canais configuráveis?"                                                                          |
| A6     | Nível de detalhe dos dados do participante visíveis ao palestrante não definido.                       | RF18                    | "O palestrante terá acesso a nome e e-mail apenas, ou também a dados adicionais (empresa, telefone, cargo)?" — ponto sensível sob a ótica de RNF01.                       |

### 2.2 Inconsistências / Riscos de Regra de Negócio Incompleta

| Código | Ponto Crítico                                                                                                                                                     | Descrição do Risco                                                                                                                                                                                                                                                                                      | Requisito/Regra Afetada |
| ------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| I1     | Momento da reserva de vaga não definido (início do pagamento vs. confirmação).                                                                                    | Se a vaga só é reservada após confirmação, há risco de o participante iniciar o pagamento e perder a vaga para outro concorrente (condição de corrida). Se reservada no início, é necessário definir um tempo de expiração para pagamentos não concluídos, sob risco de vagas "presas" indefinidamente. | RF09 / RN04             |
| I2     | Tratamento de conflito de horário na inscrição não definido, apesar de RF06 declarar que o participante deseja se inscrever em múltiplas atividades no mesmo dia. | Não está claro se o sistema deve **bloquear** a inscrição em atividades com horário conflitante, apenas **alertar**, ou permitir a inscrição sem verificação — o que pode gerar inconsistência entre o desejo do participante (RF06) e a regra de trilhas paralelas simultâneas (RN05).                 | RF06 / RN05             |
| I3     | Ausência total de RNFs levantados, apesar do sistema envolver dados pessoais e financeiros sensíveis.                                                             | Compromete diretamente segurança, privacidade e conformidade legal (LGPD) se não for tratado antes da modelagem.                                                                                                                                                                                        | Seção RNF (transversal) |

### 2.3 Síntese das Lacunas (para nova rodada de elicitação)

1. Prazo e condições de cancelamento (A1).
2. Regras de elegibilidade para reembolso (A2).
3. Mecânica da lista de espera (A3).
4. Critério de emissão de certificado (A4).
5. Canal de notificações (A5).
6. Escopo de dados visíveis ao palestrante (A6).
7. Momento de reserva da vaga (I1).
8. Tratamento de conflito de horário (I2).
9. Definição formal de RNFs — segurança, desempenho, disponibilidade, acessibilidade, privacidade (I3).
