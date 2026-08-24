# Histórias de usuário com Critérios de Aceitação

## US01 (RF01)

**Como** participante, **quero** visualizar todos os eventos disponíveis em um único lugar, **para que** eu não precise consultar múltiplas fontes.

```gherkin
Cenário: Listagem de eventos disponíveis
  Dado que existem eventos com inscrições abertas
  Quando o participante acessa a página inicial
  Então o sistema exibe todos os eventos disponíveis, com data, local e status de vagas
```

## US02 (RF02 + RF09)

**Como** participante, **quero** me inscrever em um evento, **para** garantir minha participação.

```gherkin
Cenário: Inscrição com vaga disponível
  Dado que o evento "Workshop de IA" possui vagas disponíveis
  Quando o participante confirma a inscrição
  Então o sistema registra a inscrição
  E decrementa uma vaga do evento

Cenário: Inscrição sem vaga disponível
  Dado que o evento "Workshop de IA" está com todas as vagas ocupadas
  Quando o participante tenta se inscrever
  Então o sistema oferece a entrada na lista de espera
  E não decrementa nenhuma vaga
```

## US03 (RF03)

**Como** participante, **quero** receber um comprovante logo após a inscrição, **para** ter confirmação imediata.

```gherkin
Cenário: Emissão de comprovante
  Dado que a inscrição foi confirmada com sucesso
  Quando o processo de inscrição é concluído
  Então o sistema gera um comprovante
  E o disponibiliza ao participante em até 1 minuto
  # Canal de envio (e-mail/app/SMS) a confirmar — ver lacuna A5
```

## US04 (RF04)

**Como** participante, **quero** cancelar minha inscrição sem contato manual com a organização, **para** ter autonomia sobre minha participação.

```gherkin
Cenário: Cancelamento permitido
  Dado que o evento permite cancelamento
  E a inscrição está dentro do prazo permitido
  Quando o participante solicita o cancelamento
  Então o sistema altera o status da inscrição para "Cancelada"
  E libera a vaga para a lista de espera

Cenário: Cancelamento não permitido pelo evento
  Dado que o evento não permite cancelamento
  Quando o participante tenta cancelar a inscrição
  Então o sistema exibe mensagem informando que o cancelamento não é permitido para este evento
```

## US05 (RF06)

**Como** participante, **quero** me inscrever em vários workshops no mesmo dia, **para** aproveitar melhor o evento.

```gherkin
Cenário: Inscrição em atividades sem conflito de horário
  Dado que o participante já está inscrito em uma atividade das 10h às 11h
  Quando ele se inscreve em outra atividade das 14h às 15h
  Então o sistema permite a nova inscrição

Cenário: Inscrição em atividades com conflito de horário
  Dado que o participante já está inscrito em uma atividade das 10h às 11h
  Quando ele tenta se inscrever em outra atividade das 10h30 às 11h30
  Então o sistema [bloqueia / alerta — comportamento a confirmar com o Organizador, ver lacuna I2]
```

## US06 (RF10)

**Como** organizador, **quero** que uma lista de espera seja criada quando o evento lotar, **para** não perder participantes interessados.

```gherkin
Cenário: Formação de lista de espera
  Dado que o evento atingiu a capacidade máxima de vagas
  Quando um novo participante tenta se inscrever
  Então o sistema adiciona o participante à lista de espera, em ordem de chegada

Cenário: Promoção da lista de espera
  Dado que uma vaga é liberada por cancelamento
  Quando existe ao menos um participante na lista de espera
  Então o sistema notifica o primeiro da fila
  E reserva a vaga por um prazo [a definir — ver lacuna A3]
```

## US07 (RF18)

**Como** palestrante, **quero** consultar a lista de participantes das minhas atividades, **para** poder me preparar melhor.

```gherkin
Cenário: Consulta de participantes
  Dado que o palestrante está vinculado à atividade "Palestra de Inovação"
  Quando ele acessa a lista de participantes
  Então o sistema exibe os dados autorizados dos inscritos
  # Escopo de dados exibidos (nome, e-mail, empresa etc.) a confirmar — ver lacuna A6, sob ótica LGPD (RNF01)
```

---
