# Histórias de Usuário

Especificação orientada ao valor percebido por cada perfil. As histórias foram escritas a
partir das falas reais das entrevistas, preservando o vocabulário dos stakeholders, e cada
uma aponta para os requisitos, as regras de negócio e os critérios de aceitação
correspondentes.

Formato: `Como <perfil>, quero <objetivo>, para <benefício>`.

Convenções:

- **Prioridade**: MoSCoW, herdada dos requisitos funcionais.
- **CA**: critérios de aceitação em [criterios-de-aceitacao.md](criterios-de-aceitacao.md).
  Histórias sem CA formal têm aceitação verificada pela checagem direta dos requisitos
  citados; o Gherkin foi reservado para os fluxos de maior risco, para não inflar o artefato.
- **Depende de**: dúvidas em aberto que podem alterar a história, em
  [duvidas-e-lacunas.md](../analise/duvidas-e-lacunas.md).

## Índice de épicos

| Épico | Tema | Histórias |
| --- | --- | --- |
| EP-01 | Descoberta de eventos | US-01, US-02 |
| EP-02 | Inscrição e controle de vagas | US-03, US-04, US-05, US-06 |
| EP-03 | Pagamentos e reembolsos | US-07, US-08, US-09 |
| EP-04 | Lista de espera | US-10, US-11 |
| EP-05 | Cancelamento | US-12, US-13 |
| EP-06 | Presença e certificados | US-14, US-15, US-16 |
| EP-07 | Gestão e acompanhamento | US-17, US-18, US-19 |
| EP-08 | Palestrantes | US-20, US-21 |
| EP-09 | Notificações | US-22 |

---

## EP-01 — Descoberta de eventos

### US-01 — Catálogo único de eventos

> Como **participante**, quero visualizar todos os eventos disponíveis em um único lugar,
> para descobrir o que posso frequentar sem procurar em vários formulários e planilhas.

- Requisitos: RF-04, RF-06
- Regras: RN-01
- Prioridade: Must
- Origem: `[E-01]`
- Notas: a situação das vagas deve ser visível já na listagem (disponível, últimas vagas,
  esgotado com lista de espera), porque é a informação que decide se o participante segue
  adiante.

### US-02 — Busca e comparação antes de decidir

> Como **participante**, quero filtrar os eventos por data, tipo, cidade e preço e ver a
> política de cancelamento antes de me inscrever, para escolher com segurança.

- Requisitos: RF-05, RF-07
- Regras: RN-05, RN-06
- Prioridade: Should
- Origem: `[E-01]`, `[E-08]`, `[E-12]`
- Notas: exibir a política **antes** da confirmação é o que evita a maior parte dos contatos
  com a organização; é requisito de transparência, não estética.

## EP-02 — Inscrição e controle de vagas

### US-03 — Inscrição em evento gratuito

> Como **participante**, quero me inscrever em um evento gratuito em poucos passos, para
> garantir minha vaga imediatamente.

- Requisitos: RF-13, RF-31, RF-20
- Regras: RN-01, RN-02, RN-09
- Critérios: [CA-01](criterios-de-aceitacao.md#ca-01--inscrição-em-evento-gratuito)
- Prioridade: Must
- Origem: `[E-11]`

### US-04 — Comprovante imediato

> Como **participante**, quero receber um comprovante logo após a inscrição, para ter
> segurança de que ela foi registrada e poder apresentá-lo na entrada.

- Requisitos: RF-20, RF-41
- Regras: RN-02, RN-03, RN-19
- Critérios: [CA-01](criterios-de-aceitacao.md#ca-01--inscrição-em-evento-gratuito),
  [CA-02](criterios-de-aceitacao.md#ca-02--inscrição-em-evento-pago-com-reserva-de-vaga)
- Prioridade: Must
- Origem: `[E-02]`
- Notas: comprovante disponível na tela **e** por e-mail; o participante não deve depender da
  entrega do e-mail para ter a prova da inscrição.

### US-05 — Vários workshops no mesmo dia

> Como **participante**, quero me inscrever em vários workshops que acontecem no mesmo dia,
> para aproveitar ao máximo minha ida ao evento.

- Requisitos: RF-06, RF-13, RF-17
- Regras: RN-09, RN-10
- Critérios: [CA-04](criterios-de-aceitacao.md#ca-04--tentativa-de-inscrição-em-atividades-com-horário-conflitante)
- Prioridade: Must
- Origem: `[E-05]`
- Depende de: D-11, D-16, D-17

### US-06 — Aviso claro de conflito de horário

> Como **participante**, quero ser avisado quando dois workshops escolhidos acontecem no
> mesmo horário e ver quais são as alternativas, para montar minha agenda sem descobrir o
> problema no dia do evento.

- Requisitos: RF-17, RF-06
- Regras: RN-10
- Critérios: [CA-04](criterios-de-aceitacao.md#ca-04--tentativa-de-inscrição-em-atividades-com-horário-conflitante)
- Prioridade: Must
- Origem: `[E-05]`, `[E-10]`, `[O-07]`
- Depende de: D-07

## EP-03 — Pagamentos e reembolsos

### US-07 — Inscrição paga com vaga garantida durante o pagamento

> Como **participante**, quero que minha vaga fique reservada enquanto concluo o pagamento,
> para não perdê-la no meio do processo.

- Requisitos: RF-15, RF-16, RF-26, RF-27
- Regras: RN-01, RN-03, RN-04
- Critérios: [CA-02](criterios-de-aceitacao.md#ca-02--inscrição-em-evento-pago-com-reserva-de-vaga),
  [CA-06](criterios-de-aceitacao.md#ca-06--expiração-da-reserva-por-falta-de-pagamento)
- Prioridade: Must
- Origem: `[O-06]`, `[E-13]`
- Depende de: D-06, D-18

### US-08 — Confirmação de pagamento pela equipe financeira

> Como **integrante da equipe financeira**, quero confirmar pagamentos e dar baixa manual
> quando necessário, para liberar as inscrições que dependem dessa confirmação.

- Requisitos: RF-28, RF-30
- Regras: RN-03, RN-18
- Prioridade: Must
- Origem: `[E-13]`
- Depende de: D-12
- Notas: toda baixa manual exige justificativa e fica registrada em trilha de auditoria
  (RNF-06), pois é a operação de maior risco financeiro do sistema.

### US-09 — Controle de reembolsos

> Como **integrante da equipe financeira**, quero ver as solicitações de reembolso com o
> valor devido já calculado pela política do evento, para aprovar ou recusar com base em
> regra, e não em interpretação caso a caso.

- Requisitos: RF-29, RF-34, RF-30
- Regras: RN-06, RN-07, RN-18
- Critérios: [CA-05](criterios-de-aceitacao.md#ca-05--cancelamento-com-e-sem-direito-a-reembolso)
- Prioridade: Must
- Origem: `[E-12]`, `[O-02]`
- Depende de: D-02, D-03

## EP-04 — Lista de espera

### US-10 — Entrar na lista de espera

> Como **participante**, quero entrar em uma lista de espera quando o evento estiver lotado e
> saber minha posição, para ter chance de participar caso alguém desista.

- Requisitos: RF-21, RF-24
- Regras: RN-08
- Critérios: [CA-03](criterios-de-aceitacao.md#ca-03--esgotamento-de-vagas-e-lista-de-espera)
- Prioridade: Must
- Origem: `[E-07]`
- Depende de: D-04

### US-11 — Convite automático ao liberar vaga

> Como **organizador**, quero que a vaga liberada seja oferecida automaticamente ao próximo da
> lista de espera, para preencher o evento sem trabalho manual e sem favorecimento.

- Requisitos: RF-22, RF-23, RF-25
- Regras: RN-04, RN-08
- Critérios: [CA-03](criterios-de-aceitacao.md#ca-03--esgotamento-de-vagas-e-lista-de-espera)
- Prioridade: Must
- Origem: `[E-07]`, `[O-03]`
- Depende de: D-04

## EP-05 — Cancelamento

### US-12 — Cancelamento sem falar com a organização

> Como **participante**, quero cancelar minha inscrição pelo próprio sistema quando não puder
> participar, para não precisar entrar em contato com a organização.

- Requisitos: RF-32, RF-34
- Regras: RN-05, RN-06
- Critérios: [CA-05](criterios-de-aceitacao.md#ca-05--cancelamento-com-e-sem-direito-a-reembolso)
- Prioridade: Must
- Origem: `[E-03]`
- Depende de: D-01

### US-13 — Eventos que não permitem cancelamento

> Como **organizador**, quero definir se um evento permite cancelamento pelo participante e
> até quando, para respeitar os compromissos e custos já assumidos com cada evento.

- Requisitos: RF-08, RF-33
- Regras: RN-05
- Critérios: [CA-05](criterios-de-aceitacao.md#ca-05--cancelamento-com-e-sem-direito-a-reembolso)
- Prioridade: Must
- Origem: `[E-08]`
- Depende de: D-01
- Notas: quando o cancelamento é negado, a mensagem deve explicar o motivo e oferecer o canal
  de atendimento; negar sem explicação apenas transfere o contato para o suporte.

## EP-06 — Presença e certificados

### US-14 — Registro de presença

> Como **organizador**, quero registrar a presença dos participantes em cada atividade, para
> que os certificados reflitam quem realmente participou.

- Requisitos: RF-36
- Regras: RN-11, RN-12
- Prioridade: Must
- Origem: `[O-04]`
- Depende de: D-05

### US-15 — Emissão do certificado

> Como **participante**, quero emitir meu certificado depois do evento, para comprovar minha
> participação e a carga horária cumprida.

- Requisitos: RF-37, RF-38
- Regras: RN-11, RN-12, RN-15
- Critérios: [CA-07](criterios-de-aceitacao.md#ca-07--emissão-de-certificado)
- Prioridade: Must
- Origem: `[E-04]`
- Depende de: D-05

### US-16 — Validação da autenticidade

> Como **empregador ou instituição**, quero validar um certificado pelo seu código, para
> confirmar que o documento é legítimo.

- Requisitos: RF-39
- Regras: RN-15
- Critérios: [CA-07](criterios-de-aceitacao.md#ca-07--emissão-de-certificado)
- Prioridade: Should
- Origem: Derivado de `[E-04]`
- Notas: perfil não citado na elicitação, mas é o destinatário real do certificado; a
  necessidade decorre diretamente do artefato emitido.

## EP-07 — Gestão e acompanhamento

### US-17 — Criação de evento com suas políticas

> Como **organizador**, quero criar um evento definindo vagas, gratuidade ou valor, programação
> e políticas de cancelamento e reembolso, para que o sistema aplique essas regras
> automaticamente em vez de depender de controle manual em planilha.

- Requisitos: RF-08, RF-09, RF-10
- Regras: RN-01, RN-05, RN-06, RN-16, RN-17
- Prioridade: Must
- Origem: `[E-06]`, `[E-08]`, `[E-11]`, `[E-12]`
- Depende de: D-16

### US-18 — Controle automático de vagas

> Como **organizador**, quero que o número de vagas seja controlado automaticamente, para
> nunca aceitar inscrições além da capacidade do espaço.

- Requisitos: RF-14, RF-11
- Regras: RN-01, RN-04, RN-16
- Critérios: [CA-03](criterios-de-aceitacao.md#ca-03--esgotamento-de-vagas-e-lista-de-espera),
  [CA-08](criterios-de-aceitacao.md#ca-08--disputa-simultânea-pela-última-vaga)
- Prioridade: Must
- Origem: `[E-06]`
- Notas: o risco real está na concorrência (duas pessoas na última vaga), coberto por RNF-09
  e por CA-08.

### US-19 — Acompanhamento em tempo real

> Como **organizador**, quero acompanhar quantos inscritos confirmados, quantas reservas em
> andamento e quantos em lista de espera cada evento tem, para decidir sobre divulgação e
> capacidade a tempo.

- Requisitos: RF-44, RF-45
- Regras: RN-20
- Prioridade: Must
- Origem: `[E-09]`
- Depende de: D-13
- Notas: separar as contagens é essencial; um total agregado levaria o organizador a acreditar
  em vagas vendidas que ainda podem expirar.

## EP-08 — Palestrantes

### US-20 — Programação das próprias atividades

> Como **palestrante**, quero consultar a programação das atividades sob minha
> responsabilidade, para me organizar quanto a data, horário e local.

- Requisitos: RF-46
- Regras: RN-14
- Prioridade: Must
- Origem: tabela de stakeholders

### US-21 — Lista de participantes das minhas atividades

> Como **palestrante**, quero consultar quem está inscrito nas minhas atividades, para
> preparar o conteúdo conforme o perfil do público.

- Requisitos: RF-47
- Regras: RN-13, RN-14
- Critérios: [CA-09](criterios-de-aceitacao.md#ca-09--visibilidade-de-dados-para-o-palestrante)
- Prioridade: Must
- Origem: `[E-14]`, `[O-08]`
- Depende de: D-08
- Notas: a história foi deliberadamente reescrita do pedido original ("ver informações dos
  participantes") para o benefício declarado ("preparar o conteúdo"). Foi essa reformulação
  que permitiu concluir que nome, organização e cargo bastam, evitando exposição
  desnecessária de dados pessoais.

## EP-09 — Notificações

### US-22 — Ser avisado do que importa

> Como **participante**, quero ser avisado por e-mail sobre inscrição, pagamento, expiração de
> reserva, convite da lista de espera, cancelamento, reembolso e certificado disponível, para
> não perder prazos nem oportunidades.

- Requisitos: RF-41, RF-42, RF-43
- Regras: RN-19
- Prioridade: Must
- Origem: `[E-02]`, `[O-05]`
- Depende de: D-09

---

## Histórias técnicas (habilitadoras)

Não entregam valor diretamente ao usuário final, mas são pré-condição para as demais e por
isso ficam visíveis no backlog em vez de escondidas na implementação.

| ID | História | Requisitos | Justificativa |
| --- | --- | --- | --- |
| UST-01 | Como equipe de TI, quero autenticação e controle de acesso por perfil, para que cada usuário veja apenas o que lhe compete. | RF-01, RF-02, RNF-01, RNF-02 | Pré-requisito de praticamente todas as histórias; ver D-10 e D-15. |
| UST-02 | Como equipe de TI, quero rotina de expiração de reservas, para liberar vagas sem intervenção manual. | RF-16, RNF-24 | Sem ela, a reserva de RN-03 travaria vagas indefinidamente. |
| UST-03 | Como equipe de TI, quero controle transacional de vagas resistente a concorrência, para impedir overbooking no pico de abertura. | RF-14, RNF-09 | Risco técnico central do domínio. |
| UST-04 | Como equipe de TI, quero as políticas de cada evento parametrizáveis, para ajustar prazos e faixas sem nova implantação. | RNF-23 | Como várias regras são premissas ainda não confirmadas, a parametrização é o que limita o custo de mudança. |
