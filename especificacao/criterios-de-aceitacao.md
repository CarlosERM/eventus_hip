# Critérios de Aceitação (Gherkin)

Critérios escritos em Gherkin, em português, para os fluxos de **maior risco ou maior
ambiguidade**. A escolha do formato tem um motivo prático: cenários em Dado/Quando/Então
obrigam a explicitar prazos, estados e resultados que as entrevistas deixaram no ar. Vários
dos números que aparecem abaixo só apareceram porque o cenário não podia ser escrito sem eles
— foi assim que boa parte das lacunas de
[duvidas-e-lacunas.md](../analise/duvidas-e-lacunas.md) foi descoberta.

Fluxos de baixa ambiguidade (consulta de catálogo, edição de cadastro, exportação de lista)
não receberam Gherkin: a verificação direta do requisito é suficiente e cenários ali só
aumentariam o custo de manutenção do artefato.

Os valores em negrito derivam de premissas ainda não confirmadas e mudam junto com a resposta
do stakeholder.

---

## CA-01 — Inscrição em evento gratuito

Referência: US-03, US-04 · RF-13, RF-20, RF-31 · RN-01, RN-02, RN-09

```gherkin
Funcionalidade: Inscrição em evento gratuito

  Contexto:
    Dado que estou autenticado como participante
    E que existe o evento publicado "Workshop de Requisitos" com 50 vagas
    E que o evento é gratuito

  Cenário: Confirmação imediata da inscrição
    Dado que o evento possui 10 vagas disponíveis
    Quando eu solicito minha inscrição no evento
    Então minha inscrição é registrada com a situação "Confirmada"
    E o número de vagas disponíveis passa a ser 9
    E um comprovante com identificador único fica disponível para download
    E recebo o comprovante por e-mail

  Cenário: Tentativa de inscrição em duplicidade
    Dado que já possuo uma inscrição confirmada no evento
    Quando eu solicito novamente minha inscrição no mesmo evento
    Então o sistema recusa a solicitação
    E exibe a mensagem "Você já está inscrito neste evento"
    E o número de vagas disponíveis permanece inalterado

  Cenário: Inscrição após o encerramento do período de inscrições
    Dado que o evento já teve seu início
    Quando eu solicito minha inscrição no evento
    Então o sistema recusa a solicitação
    E exibe a mensagem "As inscrições para este evento estão encerradas"
```

---

## CA-02 — Inscrição em evento pago com reserva de vaga

Referência: US-07, US-04 · RF-15, RF-26, RF-27 · RN-01, RN-03

```gherkin
Funcionalidade: Inscrição em evento pago

  Contexto:
    Dado que estou autenticado como participante
    E que existe o evento publicado "Congresso Eventus 2026" com valor de R$ 300,00
    E que o prazo de reserva configurado para o evento é de 30 minutos

  Cenário: Vaga reservada durante o pagamento
    Dado que o evento possui 5 vagas disponíveis
    Quando eu inicio o pagamento da minha inscrição
    Então minha inscrição é registrada com a situação "Aguardando pagamento"
    E a vaga é reservada em meu nome por 30 minutos
    E o número de vagas disponíveis passa a ser 4
    E o sistema exibe o prazo restante para a conclusão do pagamento

  Cenário: Confirmação automática após o pagamento
    Dado que possuo uma inscrição com a situação "Aguardando pagamento"
    Quando o provedor de pagamentos confirma o pagamento dentro do prazo
    Então minha inscrição passa para a situação "Confirmada"
    E o comprovante de inscrição é gerado e enviado por e-mail
    E o histórico financeiro da inscrição registra o pagamento recebido

  Cenário: Pagamento recusado
    Dado que possuo uma inscrição com a situação "Aguardando pagamento"
    Quando o provedor de pagamentos recusa o pagamento
    Então minha inscrição permanece com a situação "Aguardando pagamento"
    E a reserva da vaga é mantida até o fim do prazo original
    E o sistema me permite tentar novamente com outro meio de pagamento

  Cenário: Provedor de pagamentos indisponível
    Dado que o provedor de pagamentos está fora de operação
    Quando eu inicio o pagamento da minha inscrição
    Então o sistema informa a indisponibilidade temporária
    E mantém minha reserva ativa até o fim do prazo
    E permite a consulta do catálogo e das minhas inscrições normalmente
```

---

## CA-03 — Esgotamento de vagas e lista de espera

Referência: US-10, US-11, US-18 · RF-21, RF-22, RF-23 · RN-04, RN-08

```gherkin
Funcionalidade: Lista de espera

  Contexto:
    Dado que existe o evento publicado "Workshop de Testes" com 30 vagas
    E que todas as vagas estão ocupadas por inscrições confirmadas
    E que o prazo de aceite do convite configurado é de 24 horas

  Cenário: Entrada na lista de espera
    Dado que estou autenticado como participante e não estou inscrito no evento
    Quando eu solicito minha inscrição no evento
    Então o sistema informa que as vagas estão esgotadas
    E me oferece a entrada na lista de espera
    E ao confirmar, minha situação passa a "Em lista de espera"
    E o sistema informa a minha posição na fila

  Cenário: Convite ao primeiro da fila quando uma vaga é liberada
    Dado que a lista de espera possui os participantes "Ana" na posição 1 e "Bruno" na posição 2
    Quando uma inscrição confirmada é cancelada
    Então a vaga liberada é bloqueada para os demais participantes
    E "Ana" recebe um convite com prazo de 24 horas para concluir a inscrição
    E "Bruno" permanece na posição 2
    E o evento continua exibido como "Esgotado" no catálogo

  Cenário: Convite passa ao seguinte quando o prazo expira
    Dado que "Ana" recebeu um convite há mais de 24 horas e não concluiu a inscrição
    Quando o prazo de aceite expira
    Então o convite de "Ana" é encerrado
    E "Ana" é removida da lista de espera
    E "Bruno" passa à posição 1 e recebe um novo convite com prazo de 24 horas

  Cenário: Aceite do convite em evento pago
    Dado que recebi um convite da lista de espera para um evento pago
    Quando eu aceito o convite e inicio o pagamento dentro do prazo
    Então minha inscrição passa para a situação "Aguardando pagamento"
    E a vaga bloqueada é transferida para a minha reserva

  Cenário: Nenhum candidato na lista de espera
    Dado que a lista de espera está vazia
    Quando uma inscrição confirmada é cancelada
    Então a vaga retorna ao catálogo como disponível
    E o evento deixa de ser exibido como "Esgotado"

  Cenário: Prazo de aceite limitado pelo início do evento
    Dado que o evento tem início em 6 horas
    Quando um convite da lista de espera é enviado
    Então o prazo de aceite é reduzido para 6 horas
    E o convite informa o novo prazo
```

---

## CA-04 — Tentativa de inscrição em atividades com horário conflitante

Referência: US-05, US-06 · RF-17 · RN-10

```gherkin
Funcionalidade: Conflito de horários entre atividades

  Contexto:
    Dado que estou autenticado como participante
    E que o evento "Congresso Eventus 2026" possui as atividades:
      | atividade   | dia        | início | fim   |
      | Workshop A  | 12/05/2026 | 09:00  | 11:00 |
      | Workshop B  | 12/05/2026 | 10:00  | 12:00 |
      | Workshop C  | 12/05/2026 | 11:00  | 13:00 |
      | Workshop D  | 12/05/2026 | 14:00  | 16:00 |

  Cenário: Vários workshops no mesmo dia em horários distintos
    Quando eu me inscrevo no "Workshop A" e no "Workshop D"
    Então as duas inscrições são registradas
    E minha agenda do evento exibe as duas atividades

  Cenário: Sobreposição parcial é bloqueada
    Dado que estou inscrito no "Workshop A"
    Quando eu tento me inscrever no "Workshop B"
    Então o sistema recusa a inscrição
    E informa que o "Workshop B" conflita com o "Workshop A" das 09:00 às 11:00
    E sugere as atividades disponíveis sem conflito de horário
    E minha inscrição no "Workshop A" permanece inalterada

  Cenário: Atividades contíguas são permitidas
    Dado que estou inscrito no "Workshop A"
    Quando eu me inscrevo no "Workshop C"
    Então a inscrição é registrada
    E nenhum aviso de conflito é exibido

  Cenário: Conflito detectado na seleção múltipla
    Quando eu seleciono simultaneamente o "Workshop A" e o "Workshop B" e confirmo a inscrição
    Então nenhuma das duas inscrições é registrada
    E o sistema indica o conflito e solicita a escolha de uma das atividades
```

> Este critério materializa a decisão tomada sobre a inconsistência entre `[E-05]` e `[E-10]`
> (ver D-11). Se os organizadores optarem por apenas alertar em vez de bloquear (D-07), os
> dois cenários de bloqueio passam a "registra a inscrição e exibe aviso de conflito".

---

## CA-05 — Cancelamento com e sem direito a reembolso

Referência: US-12, US-13, US-09 · RF-32, RF-33, RF-34 · RN-05, RN-06, RN-07

```gherkin
Funcionalidade: Cancelamento de inscrição

  Contexto:
    Dado que estou autenticado como participante
    E que possuo uma inscrição confirmada e paga de R$ 300,00 no evento "Congresso Eventus 2026"
    E que o evento permite cancelamento pelo participante
    E que o prazo-limite de cancelamento configurado é de 7 dias antes do início

  Esquema do Cenário: Valor do reembolso conforme a antecedência
    Dado que faltam <antecedencia> dias para o início do evento
    Quando eu cancelo minha inscrição
    Então minha inscrição passa para a situação "Cancelada"
    E a vaga é liberada e ofertada à lista de espera
    E uma solicitação de reembolso de <valor> é registrada para análise da equipe financeira

    Exemplos:
      | antecedencia | valor      |
      | 20           | R$ 300,00  |
      | 15           | R$ 300,00  |
      | 10           | R$ 150,00  |

  Cenário: Cancelamento fora do prazo é recusado
    Dado que faltam 3 dias para o início do evento
    Quando eu tento cancelar minha inscrição
    Então o sistema recusa o cancelamento
    E informa que o prazo-limite era de 7 dias antes do início
    E oferece o canal de atendimento da organização
    E minha inscrição permanece "Confirmada"

  Cenário: Evento que não permite cancelamento pelo participante
    Dado que o evento está configurado como "cancelamento não permitido"
    Quando eu acesso minha inscrição
    Então a opção de cancelamento não é oferecida
    E o sistema informa a política do evento e o canal de atendimento

  Cenário: Evento não reembolsável permite cancelar sem devolução
    Dado que o evento permite cancelamento e está configurado como "não reembolsável"
    E que faltam 20 dias para o início do evento
    Quando eu cancelo minha inscrição
    Então minha inscrição passa para a situação "Cancelada"
    E nenhuma solicitação de reembolso é criada
    E o sistema informa, antes da confirmação, que não haverá devolução do valor pago

  Cenário: Cancelamento do evento pela Eventus
    Dado que faltam 2 dias para o início do evento
    E que o evento está configurado como "não reembolsável"
    Quando o organizador cancela o evento
    Então todas as inscrições passam para a situação "Cancelada"
    E é registrada uma solicitação de reembolso integral para cada inscrição paga
    E todos os participantes são notificados do cancelamento e do reembolso

  Cenário: Cancelamento de inscrição ainda não paga
    Dado que possuo uma inscrição com a situação "Aguardando pagamento"
    Quando eu cancelo minha inscrição
    Então a reserva é encerrada e a vaga é liberada imediatamente
    E nenhuma solicitação de reembolso é criada
```

---

## CA-06 — Expiração da reserva por falta de pagamento

Referência: US-07 · RF-15, RF-16, RF-41 · RN-03, RN-04

```gherkin
Funcionalidade: Expiração de reserva

  Cenário: Reserva expirada libera a vaga
    Dado que possuo uma inscrição "Aguardando pagamento" com reserva criada há 30 minutos
    E que o pagamento não foi confirmado
    Quando a rotina de expiração é executada
    Então minha inscrição passa para a situação "Expirada"
    E a vaga é liberada
    E sou notificado da expiração e da possibilidade de nova inscrição

  Cenário: Aviso antes da expiração
    Dado que possuo uma inscrição "Aguardando pagamento" com 5 minutos restantes de reserva
    Quando a rotina de notificação é executada
    Então recebo um aviso de que minha reserva está próxima de expirar

  Cenário: Pagamento confirmado após a expiração
    Dado que minha inscrição está com a situação "Expirada"
    E que o evento possui vagas disponíveis
    Quando o provedor de pagamentos confirma o pagamento em atraso
    Então o sistema restabelece minha inscrição como "Confirmada"
    E consome uma das vagas disponíveis

  Cenário: Pagamento confirmado após a expiração sem vaga disponível
    Dado que minha inscrição está com a situação "Expirada"
    E que não há vagas disponíveis no evento
    Quando o provedor de pagamentos confirma o pagamento em atraso
    Então minha inscrição permanece "Expirada"
    E uma solicitação de reembolso integral é registrada
    E sou notificado da indisponibilidade da vaga e da devolução do valor
```

> Os dois últimos cenários não estavam previstos em nenhuma fala das entrevistas. Eles
> apareceram ao escrever o critério: se existe expiração e existe boleto, existe pagamento
> em atraso — e o dinheiro recebido precisa ter destino definido.

---

## CA-07 — Emissão de certificado

Referência: US-15, US-16, US-14 · RF-36, RF-37, RF-38, RF-39 · RN-11, RN-12, RN-15

```gherkin
Funcionalidade: Emissão e validação de certificado

  Contexto:
    Dado que estou autenticado como participante
    E que possuo inscrição confirmada e quitada no evento "Congresso Eventus 2026"
    E que o percentual mínimo de presença configurado é de 75% da carga horária inscrita

  Cenário: Emissão com presença suficiente
    Dado que o evento foi encerrado
    E que estou inscrito em 4 atividades de 2 horas cada
    E que minha presença foi registrada em 3 dessas atividades
    Quando eu solicito a emissão do meu certificado
    Então o certificado é gerado em PDF
    E declara 6 horas de carga horária
    E lista apenas as 3 atividades com presença registrada
    E contém um código único de validação

  Cenário: Presença insuficiente
    Dado que o evento foi encerrado
    E que estou inscrito em 4 atividades de 2 horas cada
    E que minha presença foi registrada em apenas 1 dessas atividades
    Quando eu solicito a emissão do meu certificado
    Então o sistema recusa a emissão
    E informa que a presença mínima exigida é de 75% da carga horária inscrita

  Cenário: Evento ainda não encerrado
    Dado que o evento ainda não foi encerrado
    Quando eu acesso minha inscrição
    Então a opção de emitir certificado não está disponível
    E o sistema informa a data a partir da qual a emissão será possível

  Cenário: Validação pública do certificado
    Dado que existe um certificado emitido com o código "EVT-2026-000123"
    Quando alguém consulta esse código na página pública de validação
    Então o sistema confirma a autenticidade
    E exibe o nome do participante, o evento, a carga horária e a data de emissão

  Cenário: Certificado invalidado após estorno
    Dado que possuo um certificado emitido para o evento
    Quando o pagamento da minha inscrição é estornado
    Então o certificado é invalidado
    E a consulta ao seu código passa a informar que o certificado não é válido
```

---

## CA-08 — Disputa simultânea pela última vaga

Referência: US-18 · RF-14 · RN-01 · RNF-09

```gherkin
Funcionalidade: Integridade do controle de vagas sob concorrência

  Cenário: Duas solicitações simultâneas para uma única vaga
    Dado que o evento "Workshop de Requisitos" possui exatamente 1 vaga disponível
    Quando dois participantes solicitam inscrição no mesmo instante
    Então exatamente uma inscrição é registrada
    E o outro participante recebe a informação de que as vagas se esgotaram
    E lhe é oferecida a entrada na lista de espera
    E o total de inscrições confirmadas somado às reservas ativas não excede a capacidade

  Cenário: Carga de disputa pela última vaga
    Dado que o evento possui exatamente 1 vaga disponível
    Quando 200 solicitações de inscrição são submetidas simultaneamente
    Então exatamente 1 solicitação é aceita
    E as 199 restantes recebem tratamento de vagas esgotadas
    E nenhuma solicitação resulta em erro não tratado
```

> Cenário nascido de análise técnica, não de entrevista: `[E-06]` pede controle automático de
> vagas, e o modo mais provável de esse controle falhar é a concorrência na abertura das
> inscrições.

---

## CA-09 — Visibilidade de dados para o palestrante

Referência: US-21 · RF-47 · RN-13, RN-14 · RNF-19

```gherkin
Funcionalidade: Consulta de participantes pelo palestrante

  Contexto:
    Dado que estou autenticado como palestrante
    E que sou responsável pela atividade "Workshop A"
    E que não sou responsável pela atividade "Workshop B"

  Cenário: Consulta restrita aos dados autorizados
    Quando eu consulto a lista de participantes do "Workshop A"
    Então vejo, de cada participante, o nome completo, a organização e o cargo
    E não vejo e-mail, telefone, documento, endereço ou dados de pagamento
    E não vejo a participação dos inscritos em outras atividades

  Cenário: Acesso a atividade de outro palestrante
    Quando eu tento consultar a lista de participantes do "Workshop B"
    Então o acesso é negado
    E a tentativa é registrada na trilha de auditoria

  Cenário: Comunicação com os inscritos sem exposição de contatos
    Quando eu envio uma mensagem aos inscritos do "Workshop A"
    Então o sistema entrega a mensagem aos participantes
    E os endereços de e-mail não são revelados a mim

  Cenário: Encerramento do vínculo com a atividade
    Dado que fui removido como responsável pelo "Workshop A"
    Quando eu tento consultar a lista de participantes do "Workshop A"
    Então o acesso é negado
```
