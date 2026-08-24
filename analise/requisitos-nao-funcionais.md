# Requisitos não Funcionais (RNF) — Sistema de Gestão de Eventos (Eventus)

## 1. Legenda — Significado das Colunas

Antes de apresentar as tabelas, segue a definição de cada coluna utilizada, para padronizar a leitura do documento:

| Coluna                    | Significado                                                                                                                                                                                                                                                            |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Código**                | Identificador único do item, usado para rastreabilidade em casos de uso, testes e modelagem.                                                                                                                                                                           |
| **Descrição**             | Enunciado do requisito, escrito de forma verificável (o que o sistema deve fazer ou qual condição deve ser respeitada).                                                                                                                                                |
| **Origem**                | Stakeholder ou trecho do documento de elicitação de onde o item foi extraído/inferido — garante rastreabilidade da fonte.                                                                                                                                              |
| **Critério de Aceitação** | Condição objetiva e testável que permite verificar se o RNF foi atendido (usado como base para testes não funcionais).                                                                                                                                                 |
| **Prioridade**            | Classificação MoSCoW (**Must have** — essencial ao MVP; **Should have** — importante, mas não bloqueante; **Could have** — desejável/complementar) atribuída pela análise, **a ser validada com os stakeholders**, já que o documento original não define prioridades. |

---

## 2. Requisitos Não Funcionais (RNF)

| Código | Descrição                                                                                                                                | Origem                                                   | Critério de Aceitação                                                                                                                                                 | Prioridade  |
| ------ | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------- |
| RNF01  | O sistema deve proteger os dados pessoais dos participantes em conformidade com a LGPD, incluindo o que é exposto a palestrantes (RF18). | Inferido — lacuna registrada nas Observações             | Dados sensíveis (CPF, telefone) não devem ser visíveis a palestrantes sem consentimento explícito; testes de acesso por perfil devem bloquear campos não autorizados. | Must have   |
| RNF02  | O sistema deve garantir consistência no controle de vagas mesmo sob acesso concorrente, evitando overbooking.                            | Inferido — decorre de RF09/RF11                          | Em teste de carga com inscrições simultâneas na última vaga, o sistema deve conceder a vaga a apenas um participante e direcionar os demais à lista de espera.        | Must have   |
| RNF03  | O sistema deve manter disponibilidade adequada em períodos de pico (ex.: abertura de inscrições de eventos populares).                   | Inferido — contexto de crescimento do número de eventos  | Disponibilidade mínima definida (ex.: 99,5%) durante janelas de abertura de inscrição, validada por monitoramento.                                                    | Should have |
| RNF04  | O sistema deve manter trilha de auditoria das transações financeiras (pagamentos e reembolsos).                                          | Inferido — decorre de RF15/RF16                          | Toda transação financeira deve gerar registro com data, valor, usuário responsável e status, recuperável em consulta.                                                 | Must have   |
| RNF05  | A interface de inscrição deve seguir diretrizes de acessibilidade.                                                                       | Inferido — público diversificado de eventos corporativos | Conformidade com WCAG nível AA validada por checklist/ferramenta automatizada.                                                                                        | Could have  |
| RNF06  | A atualização da quantidade de inscritos em tempo real (RF11) deve ocorrer dentro de um tempo de resposta aceitável.                     | Inferido — decorre de RF11                               | Atualização do painel de inscritos refletida em até X segundos após uma nova inscrição/cancelamento (valor a definir com Equipe de TI).                               | Should have |

---
