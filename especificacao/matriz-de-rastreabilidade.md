# Matriz de Rastreabilidade

A rastreabilidade responde a duas perguntas que costumam ficar sem resposta em projetos reais:
**"de onde veio este requisito?"** e **"esta fala do stakeholder foi atendida?"**. A primeira
protege contra requisitos inventados; a segunda, contra omissões.

## 1. Da elicitação para a especificação (rastreabilidade para frente)

Cada trecho identificado no [documento de elicitação](../elicitacao/documento-elicitacao.md)
e seu desdobramento.

| Trecho | Resumo | Requisitos | Regras | Histórias | Casos de uso | Critérios |
| --- | --- | --- | --- | --- | --- | --- |
| E-01 | Ver todos os eventos em um único lugar | RF-04, RF-05, RF-06 | RN-01 | US-01, US-02 | — | — |
| E-02 | Comprovante logo após a inscrição | RF-20, RF-41 | RN-19 | US-04, US-22 | UC-01 | CA-01, CA-02 |
| E-03 | Cancelar sem contatar a organização | RF-32, RF-34 | RN-05, RN-06 | US-12 | UC-03 | CA-05 |
| E-04 | Emitir certificado depois do evento | RF-37, RF-38, RF-39 | RN-11, RN-15 | US-15, US-16 | UC-04 | CA-07 |
| E-05 | Vários workshops no mesmo dia | RF-06, RF-13, RF-17 | RN-09, RN-10 | US-05, US-06 | UC-01 | CA-04 |
| E-06 | Controle automático de vagas | RF-08, RF-11, RF-14 | RN-01, RN-09, RN-16 | US-17, US-18 | UC-01, UC-02 | CA-03, CA-08 |
| E-07 | Lista de espera quando o evento lotar | RF-21, RF-22, RF-25 | RN-08 | US-10, US-11 | UC-02 | CA-03 |
| E-08 | Nem todos os eventos permitem cancelamento | RF-07, RF-08, RF-33 | RN-05 | US-02, US-13 | UC-03 | CA-05 |
| E-09 | Acompanhar inscritos em tempo real | RF-44, RF-45 | RN-20 | US-19 | — | — |
| E-10 | Workshops do mesmo horário são simultâneos | RF-09, RF-17 | RN-10 | US-06 | UC-01 | CA-04 |
| E-11 | Eventos gratuitos e pagos | RF-08, RF-26, RF-31 | RN-02, RN-03 | US-03, US-07 | UC-01 | CA-01, CA-02 |
| E-12 | Direito a reembolso em alguns casos | RF-07, RF-29, RF-30, RF-34 | RN-06, RN-07, RN-18 | US-02, US-09 | UC-03 | CA-05 |
| E-13 | Confirmar pagamento antes de liberar inscrição | RF-27, RF-28 | RN-03, RN-18 | US-08 | UC-01 | CA-02 |
| E-14 | Palestrante quer a lista de inscritos | RF-46, RF-47 | RN-13, RN-14 | US-20, US-21 | — | CA-09 |
| O-01 | Prazo de cancelamento indefinido | RF-32, RF-33 | RN-05 | US-12, US-13 | UC-03 | CA-05 |
| O-02 | Situações de reembolso indefinidas | RF-29 | RN-06, RN-07 | US-09 | UC-03 | CA-05 |
| O-03 | Funcionamento da lista de espera indefinido | RF-21, RF-22, RF-23 | RN-04, RN-08 | US-10, US-11 | UC-02 | CA-03 |
| O-04 | Certificado automático ou por presença | RF-36, RF-37 | RN-11, RN-12 | US-14, US-15 | UC-04 | CA-07 |
| O-05 | Meio de envio de comprovantes e notificações | RF-41, RF-42, RF-43 | RN-19 | US-22 | UC-01 | — |
| O-06 | Momento da reserva da vaga | RF-15, RF-16 | RN-03, RN-04 | US-07 | UC-01 | CA-02, CA-06 |
| O-07 | Tratamento de horários conflitantes | RF-17 | RN-10 | US-06 | UC-01 | CA-04 |
| O-08 | Dados visíveis ao palestrante | RF-47 | RN-13, RN-14 | US-21 | — | CA-09 |
| O-09 | Ausência de requisitos não funcionais | RNF-01 a RNF-25 | — | UST-01 a UST-04 | — | CA-08 |

**Cobertura**: as 14 falas de entrevista e as 9 observações resultaram em pelo menos um
requisito. Nenhum trecho ficou sem tratamento.

## 2. Da especificação para a elicitação (rastreabilidade para trás)

Verificação inversa: todo requisito precisa ter origem declarada. Requisitos sem origem em
entrevista são **derivados** e estão sujeitos a validação — a lista abaixo existe para que
essa validação seja possível, em vez de o requisito derivado passar por consenso implícito.

| Requisitos | Origem |
| --- | --- |
| RF-04 a RF-09, RF-13 a RF-15, RF-17, RF-19 a RF-23, RF-26 a RF-34, RF-36 a RF-38, RF-41, RF-42, RF-44, RF-46, RF-47 | Entrevistas e observações (E-nn, O-nn) |
| RF-01, RF-02, RF-03 | Derivado: pressuposto por acompanhamento de inscrições, emissão de certificado e acesso a dados de terceiros. Validar em D-10 e D-15. |
| RF-10 | Derivado: sem publicação controlada, todo rascunho de evento apareceria no catálogo. |
| RF-11, RF-12 | Derivado: consequência de RN-16 e do cancelamento de eventos, situação inevitável na operação. |
| RF-16 | Derivado da premissa de reserva temporária (P-06); só existe porque RN-03 foi assumida. |
| RF-18 | Derivado de RN-09, para impedir dupla contagem de vaga. |
| RF-24, RF-25 | Derivado: a lista de espera precisa de saída voluntária e de visibilidade operacional. |
| RF-35 | Derivado: contrapartida administrativa de RF-32. |
| RF-39, RF-40 | Derivado: um certificado com código só faz sentido se houver como validá-lo; a emissão em lote decorre do volume. |
| RF-43 | Derivado: exigência prática de consentimento (RNF-20). |
| RF-45 | Derivado: substitui o uso de planilhas citado no contexto do projeto. |
| RNF-01 a RNF-25 | Proposta da engenharia de requisitos diante de O-09. Nenhum foi declarado por stakeholder. |

## 3. Requisitos por artefato de especificação

Onde cada requisito funcional está especificado. Requisitos cobertos apenas pela própria
descrição são de baixa ambiguidade e não demandaram detalhamento adicional.

| Requisito | Histórias | Casos de uso | Critérios | Estados |
| --- | --- | --- | --- | --- |
| RF-01, RF-02, RF-03 | UST-01 | — | — | — |
| RF-04, RF-05, RF-06, RF-07 | US-01, US-02, US-05 | UC-01 | CA-04 | — |
| RF-08, RF-09, RF-10 | US-13, US-17 | — | CA-05 | — |
| RF-11, RF-12 | US-18 | UC-02, UC-03 | CA-05 | Sim |
| RF-13, RF-14 | US-03, US-05, US-18 | UC-01 | CA-01, CA-03, CA-08 | Sim |
| RF-15, RF-16 | US-07, UST-02 | UC-01 | CA-02, CA-06 | Sim |
| RF-17, RF-18 | US-05, US-06 | UC-01 | CA-04 | Sim |
| RF-19, RF-20 | US-04, US-19 | UC-01 | CA-01, CA-02 | Sim |
| RF-21 a RF-25 | US-10, US-11 | UC-02 | CA-03 | Sim |
| RF-26 a RF-28, RF-31 | US-03, US-07, US-08 | UC-01 | CA-01, CA-02 | Sim |
| RF-29, RF-30, RF-34 | US-09, US-12 | UC-03 | CA-05, CA-06 | Sim |
| RF-32, RF-33, RF-35 | US-12, US-13 | UC-03 | CA-05 | Sim |
| RF-36 a RF-40 | US-14, US-15, US-16 | UC-04 | CA-07 | Sim |
| RF-41 a RF-43 | US-04, US-22 | UC-01, UC-02, UC-03, UC-04 | CA-06 | — |
| RF-44, RF-45 | US-19 | — | — | — |
| RF-46, RF-47 | US-20, US-21 | — | CA-09 | — |

## 4. Premissas e o que elas sustentam

Impacto de cada premissa. Se a resposta do stakeholder divergir, esta é a lista do que precisa
ser revisto — o principal uso prático da matriz neste projeto.

| Premissa | Dúvida | Sustenta | Artefatos a revisar se mudar |
| --- | --- | --- | --- |
| P-01 prazo de cancelamento de 7 dias | D-01 | RN-05 | CA-05 (cenários de prazo), UC-03 passo 3 |
| P-02 faixas de reembolso 100/50/0 | D-02 | RN-06 | CA-05 (esquema de cenário), UC-03 passo 4 |
| P-03 reembolso integral em cancelamento pela empresa | D-03 | RN-07 | CA-05, UC-03 A3 |
| P-04 lista de espera FIFO com prazo de 24 h | D-04 | RN-08 | CA-03 integralmente, UC-02, estado "Convite enviado" |
| P-05 certificado condicionado à presença de 75% | D-05 | RN-11, RN-12 | CA-07, UC-04, estados "Concluída" e "Ausente", RF-36 |
| P-06 reserva de vaga de 30 minutos | D-06 | RN-03, RN-04 | CA-02, CA-06, UC-01 (fluxo principal e E4 a E8), estados "Aguardando pagamento" e "Expirada" |
| P-07 bloqueio de inscrição conflitante | D-07 | RN-10 | CA-04, UC-01 E2 |
| P-08 dados mínimos ao palestrante | D-08 | RN-13 | CA-09, RF-47 |
| P-09 inscrições encerram no início do evento | D-17 | RN-17 | CA-01, UC-02 E4 |
| P-10 e-mail como canal único | D-09 | RN-19 | RF-41, RF-42, RF-43 |

## 5. Requisitos não funcionais e sua verificação

| Categoria | Requisitos | Verificado por |
| --- | --- | --- |
| Segurança | RNF-01 a RNF-06 | Testes de autorização, varredura TLS, revisão de arquitetura, auditoria em CA-09 |
| Desempenho e concorrência | RNF-07 a RNF-11 | Testes de carga e CA-08 |
| Disponibilidade | RNF-12 a RNF-14 | Monitoramento externo, teste de restauração, CA-02 (provedor indisponível) |
| Usabilidade e acessibilidade | RNF-15 a RNF-18 | Auditoria de acessibilidade, inspeção de fluxos |
| Privacidade e LGPD | RNF-19 a RNF-22 | CA-09, execução de solicitação de titular, rotina de expurgo |
| Manutenibilidade | RNF-23 a RNF-25 | Alteração de parâmetros em homologação, revisão de arquitetura |
