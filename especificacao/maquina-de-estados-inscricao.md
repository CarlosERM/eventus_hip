# Máquina de Estados da Inscrição

A inscrição é a entidade central do sistema: é nela que se concentram vagas, dinheiro, prazos,
presença e certificado. Durante a análise ficou claro que a maioria das regras de negócio não
descreve *ações*, mas **transições permitidas** — "só pode cancelar antes de tal prazo", "só
confirma depois do pagamento", "expira em 30 minutos", "só emite certificado se concluída".

Esse tipo de restrição é difícil de enxergar espalhado por histórias e casos de uso e fácil de
verificar em uma máquina de estados. Este artefato existe para dar essa visão única e para
expor combinações que ninguém mencionou nas entrevistas.

## Diagrama

```mermaid
stateDiagram-v2
    [*] --> Iniciada: participante solicita inscrição

    Iniciada --> Confirmada: evento gratuito (RN-02)
    Iniciada --> AguardandoPagamento: evento pago, vaga reservada (RN-03)
    Iniciada --> EmListaDeEspera: vagas esgotadas (RN-08)
    Iniciada --> [*]: conflito de horário ou inscrições encerradas

    EmListaDeEspera --> ConviteEnviado: vaga liberada, primeiro da fila (RN-08)
    EmListaDeEspera --> Cancelada: saída voluntária da fila
    EmListaDeEspera --> [*]: evento iniciado sem vaga (RN-17)

    ConviteEnviado --> AguardandoPagamento: aceite em evento pago
    ConviteEnviado --> Confirmada: aceite em evento gratuito
    ConviteEnviado --> EmListaDeEspera: prazo de aceite expirado, convite passa ao seguinte
    ConviteEnviado --> Cancelada: recusa explícita do convite

    AguardandoPagamento --> Confirmada: pagamento confirmado (RN-03)
    AguardandoPagamento --> Expirada: prazo de reserva esgotado (RN-04)
    AguardandoPagamento --> Cancelada: cancelamento pelo participante

    Expirada --> Confirmada: pagamento em atraso com vaga disponível
    Expirada --> Cancelada: pagamento em atraso sem vaga, reembolso integral

    Confirmada --> Cancelada: cancelamento permitido e no prazo (RN-05)
    Confirmada --> Cancelada: cancelamento pela organização, reembolso integral (RN-07)
    Confirmada --> Concluida: evento encerrado com presença registrada (RN-12)
    Confirmada --> Ausente: evento encerrado sem presença suficiente (RN-12)

    Concluida --> Certificada: certificado emitido (RN-11)
    Certificada --> CertificadoInvalidado: estorno ou cancelamento posterior (RN-15)

    Ausente --> [*]
    Cancelada --> [*]
    Certificada --> [*]
    CertificadoInvalidado --> [*]
```

## Estados

| Estado | Significado | Ocupa vaga? | Regras |
| --- | --- | --- | --- |
| Iniciada | Solicitação em processamento, antes da decisão sobre vaga e pagamento. Estado transitório, não visível ao participante. | Não | RN-01 |
| Aguardando pagamento | Vaga reservada em nome do participante, à espera da confirmação do pagamento. | Sim, como reserva | RN-01, RN-03 |
| Confirmada | Inscrição válida e vaga consolidada. | Sim | RN-01, RN-02, RN-03 |
| Em lista de espera | Participante na fila de um evento esgotado; sem vaga garantida. | Não | RN-08 |
| Convite enviado | Vaga bloqueada e oferecida a este participante, com prazo de aceite em curso. | Sim, como bloqueio | RN-08 |
| Expirada | Reserva encerrada por falta de pagamento no prazo; vaga devolvida. | Não | RN-04 |
| Cancelada | Inscrição encerrada por iniciativa do participante ou da organização. | Não | RN-05, RN-06, RN-07 |
| Concluída | Evento encerrado com presença suficiente registrada; apta a certificado. | Não (histórico) | RN-11, RN-12 |
| Ausente | Evento encerrado sem presença suficiente; não gera certificado. | Não (histórico) | RN-12 |
| Certificada | Certificado emitido e válido. | Não (histórico) | RN-11, RN-15 |
| Certificado invalidado | Certificado emitido posteriormente invalidado por estorno ou cancelamento. | Não (histórico) | RN-15 |

## Transições e seus responsáveis

| De | Para | Gatilho | Responsável | Requisitos |
| --- | --- | --- | --- | --- |
| Iniciada | Confirmada | Inscrição em evento gratuito | Participante | RF-31 |
| Iniciada | Aguardando pagamento | Início do pagamento em evento pago | Participante | RF-15, RF-26 |
| Iniciada | Em lista de espera | Vagas esgotadas no momento da solicitação | Participante | RF-21 |
| Em lista de espera | Convite enviado | Liberação de vaga, participante é o primeiro da fila | Sistema | RF-22 |
| Convite enviado | Em lista de espera | Prazo de aceite expirado; convite passa ao seguinte | Agendador | RF-23 |
| Aguardando pagamento | Confirmada | Confirmação do pagamento pelo provedor ou baixa manual | Provedor / Financeiro | RF-27, RF-28 |
| Aguardando pagamento | Expirada | Prazo de reserva esgotado | Agendador | RF-16 |
| Expirada | Confirmada | Pagamento em atraso, havendo vaga | Provedor | RF-27 |
| Expirada | Cancelada | Pagamento em atraso, sem vaga; reembolso integral | Sistema | RF-34 |
| Confirmada | Cancelada | Cancelamento pelo participante, no prazo e permitido | Participante | RF-32 |
| Confirmada | Cancelada | Cancelamento do evento ou administrativo | Organizador | RF-12, RF-35 |
| Confirmada | Concluída | Encerramento do evento com presença suficiente | Sistema | RF-36 |
| Confirmada | Ausente | Encerramento do evento sem presença suficiente | Sistema | RF-36 |
| Concluída | Certificada | Emissão do certificado | Participante / Organizador | RF-37, RF-40 |
| Certificada | Certificado invalidado | Estorno ou cancelamento posterior à emissão | Sistema | RF-38, RN-15 |

## Transições proibidas

Restrições explícitas, para que não sejam implementadas por descuido:

| Transição proibida | Motivo |
| --- | --- |
| Aguardando pagamento -> Concluída | Presença não pode ser registrada para inscrição não paga (RN-11). |
| Em lista de espera -> Confirmada | A vaga só pode ser ocupada mediante convite formal, para preservar a ordem da fila (RN-08). |
| Cancelada -> Confirmada | A reativação exige nova inscrição, pois a vaga já foi disponibilizada a terceiros. |
| Ausente -> Certificada | Certificado exige presença registrada (RN-12). |
| Confirmada -> Expirada | A expiração só se aplica a reservas não pagas (RN-04). |
| Concluída -> Cancelada | Após a conclusão do evento, o cancelamento perde objeto; divergências são tratadas por correção de presença ou estorno. |

## Descobertas geradas por este artefato

A elaboração da máquina de estados evidenciou situações que não constavam nem nas entrevistas
nem na lista de observações do documento de elicitação:

1. **Pagamento confirmado após a expiração da reserva.** Existindo boleto e existindo
   expiração, o cenário é inevitável. Duas transições foram necessárias, conforme haja ou não
   vaga disponível, e a segunda implica reembolso automático (CA-06).
2. **Necessidade do estado "Convite enviado".** Sem ele, a vaga oferecida ao primeiro da fila
   ficaria contabilizada como disponível e poderia ser tomada por um novo interessado,
   quebrando a justiça da fila (RN-08).
3. **Distinção entre "Concluída" e "Ausente".** Sem esses estados, o vínculo entre presença e
   certificado se dissolveria em consulta dispersa; explicitá-los tornou RN-12 verificável.
4. **Invalidação de certificado já emitido.** Cancelamento e estorno podem ocorrer depois da
   emissão. Sem o estado correspondente, restaria um documento válido para uma inscrição
   inexistente (RN-15).
5. **Cancelamento a partir da lista de espera.** A saída voluntária da fila precisava de um
   destino explícito, o que originou RF-24.
