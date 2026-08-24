# Requisitos Funcionais (RF) — Sistema de Gestão de Eventos (Eventus)

## 1. Legenda

Antes de apresentar os requisitos funcionais, segue a definição de cada coluna utilizada, para padronizar a leitura do documento:

| Coluna         | Significado                                                                                                                                                                                                        |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Código**     | Identificador único do item, usado para rastreabilidade em casos de uso, testes e modelagem.                                                                                                                       |
| **Descrição**  | Enunciado do requisito, escrito de forma verificável (o que o sistema deve fazer ou qual condição deve ser respeitada).                                                                                            |
| **Origem**     | Stakeholder ou trecho do documento de elicitação de onde o item foi extraído/inferido — garante rastreabilidade da fonte.                                                                                          |
|                |
| **Prioridade** | Classificação MoSCoW (**Must have** — essencial ao MVP; **Should have** — importante, mas não bloqueante; **Could have** — desejável/complementar) atribuída pela análise, **a ser validada com os stakeholders**. |
|                |

---

## 2. Requisitos Funcionais (RF)

### 2.1 Participante

| Código | Descrição                                                                                                                         | Origem                                     | Prioridade  |
| ------ | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ----------- |
| RF01   | Permitir que o participante visualize todos os eventos disponíveis em um único local.                                             | Entrevista — Participantes                 | Must have   |
| RF02   | Permitir que o participante se inscreva em eventos e/ou atividades específicas (workshops, palestras).                            | Entrevista — Participantes                 | Must have   |
| RF03   | Emitir e enviar comprovante de inscrição imediatamente após a confirmação do cadastro.                                            | Entrevista — Participantes                 | Should have |
| RF04   | Permitir que o participante cancele sua própria inscrição sem contato manual com a organização, respeitando as regras do evento . | Entrevista — Participantes / Organizadores | Must have   |
| RF05   | Permitir a emissão de certificado ao participante após a realização do evento, conforme regra de elegibilidade.                   | Entrevista — Participantes                 | Should have |
| RF06   | Permitir que o participante se inscreva em múltiplas atividades no mesmo dia, respeitando validação de conflito de horário.       | Entrevista — Participantes                 | Should have |
| RF07   | Permitir ao participante acompanhar o status de suas inscrições (confirmada, pendente, em espera, cancelada).                     | Inferido a partir do contexto do projeto   | Should have |

### 2.2 Organizador

| Código | Descrição                                                                                                          | Origem                     | Prioridade  |
| ------ | ------------------------------------------------------------------------------------------------------------------ | -------------------------- | ----------- |
| RF08   | Permitir o cadastro e configuração de eventos (datas, vagas, valores, atividades/trilhas, regras de cancelamento). | Entrevista — Organizadores | Must have   |
| RF09   | Controlar automaticamente o número de vagas disponíveis por evento/atividade.                                      | Entrevista — Organizadores | Must have   |
| RF10   | Gerar lista de espera automaticamente quando o evento atingir a capacidade máxima.                                 | Entrevista — Organizadores | Should have |
| RF11   | Permitir o acompanhamento, em tempo real, da quantidade de inscritos por evento/atividade.                         | Entrevista — Organizadores | Should have |
| RF12   | Permitir o cadastro de atividades simultâneas (trilhas paralelas) dentro do mesmo evento.                          | Entrevista — Organizadores | Must have   |
| RF13   | Permitir ao organizador gerenciar os participantes inscritos (listar, exportar, comunicar).                        | Entrevista — Organizadores | Should have |

### 2.3 Equipe Financeira

| Código | Descrição                                                                                      | Origem                         | Prioridade  |
| ------ | ---------------------------------------------------------------------------------------------- | ------------------------------ | ----------- |
| RF14   | Diferenciar, no cadastro do evento, se este é gratuito ou pago.                                | Entrevista — Equipe Financeira | Must have   |
| RF15   | Permitir a confirmação de pagamentos antes da liberação de determinadas inscrições.            | Entrevista — Equipe Financeira | Must have   |
| RF16   | Permitir o processamento de reembolsos aos participantes elegíveis, conforme regra de negócio. | Entrevista — Equipe Financeira | Should have |

### 2.4 Palestrante

| Código | Descrição                                                                                                                                                     | Origem                    | Prioridade  |
| ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | ----------- |
| RF17   | Permitir que o palestrante consulte a programação de suas atividades.                                                                                         | Entrevista — Palestrantes | Should have |
| RF18   | Permitir que o palestrante consulte a lista de participantes inscritos em suas atividades, respeitando o escopo de dados definido em política de privacidade. | Entrevista — Palestrantes | Could have  |
