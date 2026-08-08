# Documento de Elicitação de Requisitos — Sistema de Gestão de Eventos

> Documento fornecido como material de entrada da atividade. Reproduzido aqui na íntegra
> para servir de fonte única de rastreabilidade dos requisitos derivados. As marcações
> `[E-nn]` foram acrescentadas por este trabalho para permitir a referência precisa de
> cada trecho na [matriz de rastreabilidade](../especificacao/matriz-de-rastreabilidade.md);
> elas não alteram o conteúdo original.

## 1. Contexto do Projeto

A empresa Eventus organiza congressos, workshops e eventos corporativos. Atualmente, o
gerenciamento das inscrições é realizado por meio de formulários on-line e planilhas
eletrônicas, dificultando o controle de vagas, pagamentos, cancelamentos e emissão de
certificados.

Com o crescimento do número de eventos realizados, a empresa decidiu desenvolver um
sistema para centralizar essas atividades, oferecendo uma melhor experiência aos
participantes e maior controle para os organizadores.

## 2. Stakeholders Identificados

| Stakeholder | Interesse |
| --- | --- |
| Participantes | Inscrever-se em eventos, acompanhar inscrições, cancelar participação e emitir certificados. |
| Organizadores | Criar eventos, controlar vagas, acompanhar inscrições e gerenciar participantes. |
| Equipe Financeira | Confirmar pagamentos e controlar reembolsos. |
| Palestrantes | Consultar a programação e informações sobre participantes de suas atividades. |
| Equipe de TI | Desenvolver e manter o sistema. |

## 3. Informações Obtidas nas Entrevistas

### Participantes

- `[E-01]` "Gostaria de visualizar todos os eventos disponíveis em um único lugar."
- `[E-02]` "Seria interessante receber um comprovante logo após a inscrição."
- `[E-03]` "Quando não puder participar, gostaria de cancelar minha inscrição sem precisar entrar em contato com a organização."
- `[E-04]` "Quero conseguir emitir meu certificado depois do evento."
- `[E-05]` "Gostaria de me inscrever em vários workshops que acontecerão no mesmo dia."

### Organizadores

- `[E-06]` "Precisamos controlar automaticamente o número de vagas."
- `[E-07]` "Quando um evento lotar, seria interessante criar uma lista de espera."
- `[E-08]` "Nem todos os eventos permitem o cancelamento da inscrição."
- `[E-09]` "Gostaríamos de acompanhar a quantidade de inscritos em tempo real."
- `[E-10]` "Os workshops que acontecem no mesmo horário devem ocorrer simultaneamente."

### Equipe Financeira

- `[E-11]` "Alguns eventos são gratuitos e outros exigem pagamento."
- `[E-12]` "Em alguns casos o participante tem direito ao reembolso, em outros não."
- `[E-13]` "Precisamos confirmar os pagamentos antes de liberar determinadas inscrições."

### Palestrantes

- `[E-14]` "Gostaria de consultar a lista de participantes inscritos em minhas atividades."

## 4. Observações

Durante as entrevistas, alguns pontos permanecem sem definição e deverão ser analisados.

- `[O-01]` Não foi definido até quando o participante poderá cancelar sua inscrição.
- `[O-02]` Não está claro em quais situações haverá reembolso.
- `[O-03]` Não foi informado como funcionará a lista de espera.
- `[O-04]` Não foi definido se os certificados serão emitidos automaticamente ou dependerão da confirmação da presença.
- `[O-05]` Não foi informado como serão enviados comprovantes de inscrição e demais notificações aos participantes.
- `[O-06]` Não está definido se a vaga será reservada no momento em que o participante iniciar o pagamento ou somente após sua confirmação.
- `[O-07]` Não foi discutido como o sistema deverá tratar tentativas de inscrição em atividades com horários conflitantes.
- `[O-08]` Não foi definido quais informações dos participantes poderão ser visualizadas pelos palestrantes.
- `[O-09]` Não foram levantados requisitos relacionados à segurança, desempenho, disponibilidade, acessibilidade e privacidade dos dados.
