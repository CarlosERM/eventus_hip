# Requisitos Funcionais — Sistema de Gestão de Eventos (Eventus)

Requisitos derivados da análise do [documento de elicitação](../elicitacao/documento-elicitacao.md).

Convenções adotadas:

- **Origem**: trecho da elicitação (`E-nn`), observação (`O-nn`) ou `Derivado` quando o
  requisito é consequência necessária de outro, ainda que não tenha sido dito explicitamente
  por nenhum stakeholder. Requisitos derivados estão marcados para que sejam validados.
- **Prioridade**: MoSCoW (Must, Should, Could, Won't nesta versão).
- **Regras**: regras de negócio associadas, definidas em [regras-de-negocio.md](regras-de-negocio.md).

## 1. Cadastro e acesso

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-01 | Visitante | O sistema deve permitir o autocadastro do participante informando nome, e-mail, documento e senha. | Derivado | Must | RN-13 |
| RF-02 | Todos | O sistema deve autenticar os usuários por e-mail e senha e liberar funcionalidades conforme o perfil (participante, organizador, financeiro, palestrante, administrador). | Derivado | Must | — |
| RF-03 | Participante | O sistema deve permitir que o participante mantenha seus dados cadastrais atualizados. | Derivado | Should | — |

> Nenhum stakeholder mencionou autenticação, mas ela é pressuposta por "acompanhar minhas
> inscrições", "emitir meu certificado" e pelo fato de o palestrante ver dados de terceiros.
> Registrado como derivado e listado para validação em [D-10](duvidas-e-lacunas.md).

## 2. Catálogo e programação

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-04 | Participante | O sistema deve exibir, em um único catálogo, todos os eventos publicados com título, data, local, modalidade, preço e situação das vagas. | E-01 | Must | RN-01 |
| RF-05 | Participante | O sistema deve permitir buscar e filtrar eventos por período, tipo de evento, cidade/modalidade, preço (gratuito ou pago) e disponibilidade de vagas. | E-01 | Should | — |
| RF-06 | Participante | O sistema deve exibir os detalhes do evento, incluindo a programação de atividades com data, horário, carga horária, palestrantes e vagas de cada atividade. | E-01, E-05 | Must | RN-10 |
| RF-07 | Participante | O sistema deve exibir, na página do evento, a política de cancelamento e de reembolso aplicável antes da confirmação da inscrição. | E-08, E-12 | Must | RN-05, RN-06 |

## 3. Gestão de eventos (organizador)

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-08 | Organizador | O sistema deve permitir criar e editar eventos definindo dados gerais, capacidade total, gratuidade ou valor de inscrição, período de inscrições, política de cancelamento e política de reembolso. | E-06, E-08, E-11, E-12 | Must | RN-16, RN-17 |
| RF-09 | Organizador | O sistema deve permitir cadastrar as atividades do evento (workshops, palestras, mesas) com data, horário de início e fim, capacidade própria, carga horária e palestrantes responsáveis. | E-05, E-10 | Must | RN-01, RN-10 |
| RF-10 | Organizador | O sistema deve permitir publicar e despublicar um evento, sendo que apenas eventos publicados aparecem no catálogo e aceitam inscrições. | Derivado | Must | — |
| RF-11 | Organizador | O sistema deve permitir alterar a capacidade de um evento ou atividade após a publicação, impedindo valores inferiores ao total de inscrições já confirmadas. | Derivado | Should | RN-16 |
| RF-12 | Organizador | O sistema deve permitir cancelar um evento ou atividade, cancelando as inscrições associadas e disparando os reembolsos devidos. | Derivado | Must | RN-07 |

## 4. Inscrição e controle de vagas

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-13 | Participante | O sistema deve permitir a inscrição do participante em um evento e, quando aplicável, na seleção de atividades desejadas. | E-01, E-05 | Must | RN-02, RN-03, RN-09 |
| RF-14 | Sistema | O sistema deve controlar automaticamente o número de vagas de cada evento e atividade, decrementando a disponibilidade a cada reserva ou confirmação e recompondo-a a cada cancelamento ou expiração. | E-06 | Must | RN-01, RN-04 |
| RF-15 | Sistema | Em eventos pagos, o sistema deve reservar a vaga do participante no momento do início do pagamento, mantendo-a por um prazo determinado até a confirmação. | O-06 | Must | RN-03, RN-04 |
| RF-16 | Sistema | O sistema deve expirar automaticamente as reservas não pagas dentro do prazo, liberando a vaga. | O-06 | Must | RN-04 |
| RF-17 | Sistema | O sistema deve identificar sobreposição de horário entre as atividades escolhidas e impedir a inscrição conflitante, informando ao participante quais atividades conflitam. | E-05, E-10, O-07 | Must | RN-10 |
| RF-18 | Sistema | O sistema deve impedir mais de uma inscrição ativa do mesmo participante no mesmo evento ou atividade. | Derivado | Must | RN-09 |
| RF-19 | Participante | O sistema deve permitir que o participante consulte suas inscrições, com a situação de cada uma (aguardando pagamento, confirmada, em lista de espera, cancelada, concluída). | E-01, E-03 | Must | — |
| RF-20 | Sistema | O sistema deve gerar um comprovante de inscrição com identificador único imediatamente após a confirmação e disponibilizá-lo para download e por e-mail. | E-02 | Must | RN-02, RN-03 |

## 5. Lista de espera

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-21 | Participante | Quando as vagas estiverem esgotadas, o sistema deve oferecer a entrada em lista de espera e informar a posição do participante na fila. | E-07, O-03 | Must | RN-08 |
| RF-22 | Sistema | Ao ser liberada uma vaga, o sistema deve convidar automaticamente o primeiro participante da lista de espera, concedendo-lhe um prazo para concluir a inscrição. | E-07, O-03 | Must | RN-08 |
| RF-23 | Sistema | Expirado o prazo de aceite, o sistema deve passar o convite ao participante seguinte da fila. | O-03 | Must | RN-08 |
| RF-24 | Participante | O sistema deve permitir que o participante saia da lista de espera a qualquer momento. | Derivado | Should | RN-08 |
| RF-25 | Organizador | O sistema deve permitir ao organizador consultar a lista de espera de um evento ou atividade, com posições e prazos em andamento. | Derivado | Should | RN-08 |

## 6. Pagamentos e financeiro

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-26 | Participante | Em eventos pagos, o sistema deve permitir iniciar o pagamento da inscrição pelos meios habilitados (cartão de crédito, Pix e boleto). | E-11, E-13 | Must | RN-03 |
| RF-27 | Sistema | O sistema deve confirmar automaticamente a inscrição ao receber a confirmação de pagamento do provedor de pagamentos. | E-13 | Must | RN-03 |
| RF-28 | Equipe Financeira | O sistema deve permitir a confirmação e a baixa manual de pagamentos, registrando autor, data e justificativa. | E-13 | Must | RN-18 |
| RF-29 | Equipe Financeira | O sistema deve apresentar as solicitações de reembolso pendentes com o valor devido calculado pela política do evento, permitindo aprovar ou recusar com justificativa. | E-12, O-02 | Must | RN-06, RN-07 |
| RF-30 | Equipe Financeira | O sistema deve registrar o histórico financeiro de cada inscrição (pagamentos, estornos, reembolsos) e permitir a extração de relatório por evento e por período. | E-12, E-13 | Should | RN-18 |
| RF-31 | Sistema | Em eventos gratuitos, o sistema deve confirmar a inscrição sem qualquer etapa de pagamento. | E-11 | Must | RN-02 |

## 7. Cancelamento

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-32 | Participante | O sistema deve permitir que o participante cancele sua própria inscrição, sem intermediação da organização, quando a política do evento permitir e o prazo estiver vigente. | E-03, E-08, O-01 | Must | RN-05 |
| RF-33 | Sistema | Quando o cancelamento não for permitido pela política ou pelo prazo, o sistema deve informar o motivo e oferecer o canal de atendimento da organização. | E-08, O-01 | Must | RN-05 |
| RF-34 | Sistema | Ao cancelar uma inscrição paga com direito a reembolso, o sistema deve abrir automaticamente a solicitação de reembolso correspondente. | E-12 | Must | RN-06 |
| RF-35 | Organizador | O sistema deve permitir que o organizador cancele a inscrição de um participante, registrando o motivo. | Derivado | Could | RN-07 |

## 8. Presença e certificados

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-36 | Organizador | O sistema deve permitir o registro de presença dos participantes por atividade, por leitura do código do comprovante ou por marcação em lista. | O-04 | Must | RN-12 |
| RF-37 | Participante | O sistema deve permitir a emissão do certificado em PDF após o encerramento do evento, desde que atendidos os critérios de presença e de quitação. | E-04, O-04 | Must | RN-11, RN-12 |
| RF-38 | Sistema | O certificado deve conter nome do participante, evento, atividades, carga horária, data de emissão e código único de validação. | E-04 | Must | RN-15 |
| RF-39 | Visitante | O sistema deve oferecer página pública de validação de certificado a partir do código único. | Derivado | Should | RN-15 |
| RF-40 | Organizador | O sistema deve permitir a emissão em lote dos certificados de um evento. | Derivado | Could | RN-11 |

## 9. Notificações

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-41 | Sistema | O sistema deve notificar o participante por e-mail nos eventos: inscrição registrada, pagamento confirmado, reserva próxima de expirar, inscrição cancelada, reembolso processado, convite da lista de espera, certificado disponível e alteração relevante na programação. | E-02, O-05 | Must | RN-19 |
| RF-42 | Sistema | O sistema deve registrar o histórico de notificações enviadas por inscrição, com data, canal e situação de entrega. | O-05 | Should | RN-19 |
| RF-43 | Participante | O sistema deve permitir que o participante configure quais notificações opcionais deseja receber, mantendo obrigatórias as notificações transacionais. | Derivado | Could | RN-19 |

## 10. Acompanhamento e operação

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-44 | Organizador | O sistema deve apresentar um painel com a quantidade de inscritos, vagas restantes, reservas em andamento, tamanho da lista de espera e receita, atualizado em tempo real. | E-09 | Must | RN-20 |
| RF-45 | Organizador | O sistema deve permitir exportar a lista de participantes de um evento ou atividade em CSV. | Derivado | Should | RN-13 |

## 11. Palestrantes

| ID | Ator | Requisito | Origem | Prioridade | Regras |
| --- | --- | --- | --- | --- | --- |
| RF-46 | Palestrante | O sistema deve permitir que o palestrante consulte a programação das atividades sob sua responsabilidade, com data, horário, local e número de inscritos. | Stakeholders | Must | — |
| RF-47 | Palestrante | O sistema deve permitir que o palestrante consulte a lista de participantes inscritos exclusivamente em suas atividades, restrita ao conjunto mínimo de dados autorizado. | E-14, O-08 | Must | RN-13, RN-14 |

## Fora do escopo desta versão

Itens levantados durante a análise e explicitamente adiados, para evitar que sejam
confundidos com omissões:

| Item | Justificativa |
| --- | --- |
| Emissão de nota fiscal | Não citado por nenhum stakeholder; depende de integração fiscal a ser levantada com a Equipe Financeira. |
| Cupons de desconto e lotes promocionais | Não mencionado na elicitação; incluir sem validação seria requisito inventado. |
| Aplicativo móvel nativo | O atendimento a dispositivos móveis está coberto por RNF responsivo (RNF-15). |
| Transmissão ao vivo e conteúdo on-line | Não há indicação de eventos remotos no documento. |
| Transferência de inscrição entre participantes | Alternativa plausível ao cancelamento, mas não levantada; registrada como sugestão em [D-14](duvidas-e-lacunas.md). |
