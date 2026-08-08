# Regras de Negócio — Sistema de Gestão de Eventos (Eventus)

As regras aqui registradas expressam **restrições do negócio**, independentes de tecnologia
e de interface. Elas foram separadas dos requisitos funcionais porque uma mesma regra
condiciona vários requisitos (por exemplo, RN-01 vale para inscrição, lista de espera e
alteração de capacidade), e porque as regras são o que muda com mais frequência.

Coluna **Definição**:

- **Elicitada** — declarada por um stakeholder.
- **Premissa** — a elicitação apontou a lacuna e adotamos um valor para permitir a
  especificação. Toda premissa aponta para a dúvida correspondente em
  [duvidas-e-lacunas.md](duvidas-e-lacunas.md) e **deve ser confirmada** antes da
  implementação.
- **Derivada** — consequência lógica de outra regra.

Os valores marcados como `(parametrizável)` são configuráveis por evento, conforme RNF-23.

## Vagas e capacidade

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-01 | A soma das inscrições confirmadas e das reservas ativas de um evento ou atividade nunca pode exceder sua capacidade. Não há overbooking em nenhuma hipótese. | Elicitada | E-06 |
| RN-02 | Em evento gratuito, a inscrição é confirmada imediatamente no ato do pedido, sem etapa de pagamento. | Elicitada | E-11 |
| RN-03 | Em evento pago, a vaga é **reservada** no início do pagamento e mantida por 30 minutos (parametrizável); a inscrição só passa a **confirmada** quando o pagamento é confirmado. | Premissa (P-06) | O-06 |
| RN-04 | Reserva não paga dentro do prazo expira automaticamente, liberando a vaga, que é oferecida à lista de espera antes de retornar ao catálogo. | Premissa (P-06) | O-06, O-03 |
| RN-09 | Um participante pode ter, no máximo, uma inscrição ativa (aguardando pagamento, confirmada ou convite de lista de espera pendente) por evento e por atividade. | Derivada | E-06 |
| RN-16 | A capacidade de um evento ou atividade não pode ser reduzida a valor inferior ao número de inscrições confirmadas existentes. Ampliações passam a valer imediatamente e acionam a lista de espera. | Derivada | E-06, E-07 |
| RN-17 | As inscrições e a entrada em lista de espera encerram-se no início do evento ou da atividade, salvo se o organizador definir data-limite anterior. | Premissa (P-09) | Derivado de E-06 |

## Conflito de horários

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-10 | Um participante não pode estar inscrito em duas atividades cujos intervalos de horário se sobreponham, ainda que parcialmente, no mesmo dia. A tentativa é bloqueada e o sistema indica a atividade conflitante e as alternativas de horário. | Premissa (P-07) | E-05, E-10, O-07 |

> Esta regra resolve a **inconsistência aparente** entre `[E-05]` ("gostaria de me inscrever
> em vários workshops que acontecerão no mesmo dia") e `[E-10]` ("os workshops que acontecem
> no mesmo horário devem ocorrer simultaneamente"). Interpretação adotada: workshops
> simultâneos são **concorrentes entre si** e mutuamente exclusivos; vários workshops no mesmo
> **dia** são permitidos desde que em horários distintos. Ver [D-07](duvidas-e-lacunas.md).

## Cancelamento

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-05 | O cancelamento pelo próprio participante só é possível se (a) o evento estiver marcado como "cancelamento permitido" e (b) a solicitação ocorrer até 7 dias antes do início (parametrizável). Fora dessas condições, apenas a organização pode cancelar. | Elicitada (a) / Premissa P-01 (b) | E-08, O-01 |
| RN-07 | Cancelamento por iniciativa da Eventus (evento ou atividade cancelada, ou cancelamento administrativo) gera reembolso integral, independentemente de prazo e da política de reembolso do evento. | Premissa (P-03) | Derivado de E-12 |

## Pagamentos e reembolso

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-06 | O valor do reembolso segue a faixa temporal definida na política do evento (parametrizável). Padrão proposto: 100% até 15 dias antes do início; 50% entre 14 e 7 dias; 0% a menos de 7 dias. Eventos marcados como "não reembolsáveis" nunca geram reembolso. | Premissa (P-02) | E-12, O-02 |
| RN-18 | Todo lançamento financeiro (pagamento, estorno, reembolso, baixa manual) é registrado de forma imutável e vinculado a uma inscrição; correções ocorrem por novo lançamento compensatório, nunca por alteração do anterior. | Derivada | E-13, E-12 |

## Lista de espera

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-08 | A lista de espera é atendida por ordem de entrada (FIFO). Ao liberar-se uma vaga, o primeiro da fila recebe convite com prazo de 24 horas (parametrizável) para concluir a inscrição, limitado ao início do evento; expirado o prazo ou havendo recusa, o convite passa ao seguinte. Durante o prazo, a vaga fica bloqueada para os demais. | Premissa (P-04) | E-07, O-03 |

## Presença e certificados

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-11 | O certificado só é emitido se, cumulativamente: o evento estiver encerrado, a inscrição estiver confirmada, o pagamento estiver quitado sem reembolso e a presença estiver registrada conforme RN-12. | Premissa (P-05) | E-04, O-04 |
| RN-12 | A presença é registrada por atividade pela organização. Em evento de atividade única, exige-se o registro de presença naquela atividade; em evento com múltiplas atividades, exige-se presença em pelo menos 75% da carga horária inscrita (parametrizável). O certificado declara apenas as atividades com presença registrada. | Premissa (P-05) | O-04 |
| RN-15 | Cada certificado possui código único de validação, verificável publicamente. O cancelamento da inscrição ou o estorno do pagamento após a emissão invalida o certificado, e a página de validação passa a indicar essa condição. | Derivada | E-04 |

## Visibilidade de dados

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-13 | O palestrante visualiza, dos participantes de suas atividades, apenas: nome completo, organização/empresa e cargo, quando informados. Não tem acesso a e-mail, telefone, documento, endereço, dados de pagamento nem à participação do inscrito em outras atividades. O contato coletivo com os inscritos ocorre por envio mediado pelo sistema, sem exposição de endereços. | Premissa (P-08) | E-14, O-08 |
| RN-14 | O palestrante só acessa dados das atividades em que está formalmente vinculado como responsável, e somente enquanto esse vínculo existir. | Derivada | E-14, O-08 |

## Notificações e acompanhamento

| ID | Regra | Definição | Origem |
| --- | --- | --- | --- |
| RN-19 | Notificações transacionais (comprovante de inscrição, confirmação de pagamento, expiração iminente de reserva, cancelamento, reembolso, convite de lista de espera, certificado disponível) são obrigatórias e não podem ser desativadas pelo participante; apenas comunicações de divulgação são opcionais e dependem de consentimento. | Premissa (P-10) | E-02, O-05 |
| RN-20 | Nos indicadores do organizador, inscrições confirmadas, reservas aguardando pagamento e lista de espera são contadas e exibidas separadamente, jamais somadas em um único número de "inscritos". | Derivada | E-09 |

## Resumo das regras que dependem de confirmação

Das 20 regras, 11 nascem de premissas assumidas por esta análise e concentram o risco do
projeto. São elas: RN-03, RN-04, RN-05 (prazo), RN-06, RN-07, RN-08, RN-11, RN-12, RN-13,
RN-17 e RN-19. Cada uma está associada a uma pergunta formulada em
[duvidas-e-lacunas.md](duvidas-e-lacunas.md) e deve ser levada à próxima reunião de
validação com os stakeholders.
