# Postagem para o fórum

> Texto pronto para publicação. Antes de postar, substitua `SEU-USUARIO` pelo seu usuário do
> GitHub na linha do repositório.

---

Olá, professor(a) e colegas!

Compartilho abaixo o resultado da minha atividade prática de análise e especificação de
requisitos do Sistema de Gestão de Eventos da Eventus.

**Repositório:** https://github.com/SEU-USUARIO/engenharia-requisitos-genai

## Artefatos que decidi produzir

Na pasta `analise/`, o resultado da leitura crítica do documento de elicitação: requisitos
funcionais (47), requisitos não funcionais (25), regras de negócio (20) e um registro de
dúvidas e lacunas (18 pendências).

Na pasta `especificacao/`, escolhi seis artefatos:

1. **Histórias de usuário** — 22 histórias organizadas em 9 épicos, mais 4 histórias técnicas.
2. **Critérios de aceitação em Gherkin** — 38 cenários, concentrados nos fluxos de maior risco.
3. **Casos de uso detalhados** — 4 casos de uso (inscrição em evento pago, promoção da lista de
   espera, cancelamento com reembolso e emissão de certificado), com fluxos alternativos e de
   exceção.
4. **Máquina de estados da inscrição** — o ciclo de vida completo, em diagrama.
5. **Matriz de rastreabilidade** — ligando cada fala da entrevista aos requisitos e artefatos.
6. **Glossário** — o vocabulário do domínio.

## Por que esses artefatos

O que percebi ao ler o documento de elicitação é que este sistema **não é complexo em
funcionalidades, e sim em regras condicionais e em estados**. Quase toda funcionalidade depende
de uma pergunta: o evento permite cancelamento? o pagamento foi confirmado? há presença
registrada? Meu critério de escolha foi então: qual artefato torna essas condições visíveis e
verificáveis?

- **Histórias de usuário** porque os requisitos vieram de entrevistas, em linguagem de
  necessidade. Elas preservam a intenção original e o benefício pretendido.
- **Gherkin** porque foi o artefato que mais rendeu na prática: não é possível escrever o
  "Então" de um cenário sem decidir qual é o resultado esperado. Foi escrevendo os cenários que
  várias ambiguidades apareceram.
- **Casos de uso** apenas para os quatro fluxos críticos, porque histórias são curtas demais para
  descrever 24 fluxos de exceção envolvendo dinheiro, prazos e disputa por vagas.
- **Máquina de estados** porque a inscrição é a entidade central, e a maioria das regras é, na
  verdade, restrição de transição ("só confirma depois do pagamento", "expira em 30 minutos").
  O diagrama revelou situações que ninguém havia mencionado.
- **Matriz de rastreabilidade** porque 11 das 20 regras nasceram de premissas ainda não
  confirmadas: a matriz mostra exatamente o que precisa ser revisto se o stakeholder responder
  de outra forma.
- **Glossário** porque boa parte das ambiguidades era de vocabulário. "Inscrito", por exemplo,
  pode significar confirmado, aguardando pagamento ou em lista de espera — três coisas bem
  diferentes para o organizador e para o financeiro.

Decidi **não** produzir SRS no padrão IEEE 830 (duplicaria o conteúdo já modularizado), modelo
de dados e diagrama de classes (descrevem solução, não requisito, e teriam de ser refeitos
quando as premissas fossem confirmadas) nem protótipo de alta fidelidade (a elicitação não traz
requisitos de interface, e o protótipo passaria a impressão de decisão tomada sobre pontos ainda
abertos).

## Como a GenAI apoiou o trabalho

Usei o **Cursor com modelo Claude**, mantendo o documento de elicitação em contexto e o
repositório versionado em Git, o que me permitiu revisar cada sugestão antes de incorporá-la.

A IA foi mais útil como **revisora crítica** do que como redatora. Os três usos de maior retorno
foram perguntas, não pedidos de texto:

- *"Quais destas falas se contradizem?"* — foi assim que identifiquei o atrito entre "quero me
  inscrever em vários workshops no mesmo dia" e "workshops do mesmo horário ocorrem
  simultaneamente". Na primeira leitura, eu havia tratado isso apenas como um requisito de
  agenda.
- *"O que pode dar errado neste fluxo que ninguém mencionou?"* — daqui saíram casos que não estão
  em nenhuma entrevista nem na lista de observações do documento: pagamento por boleto confirmado
  **depois** da expiração da reserva (com e sem vaga disponível), certificado emitido e depois
  invalidado por estorno, e prazo de aceite da lista de espera maior que o tempo restante até o
  evento.
- *"Este requisito é verificável?"* — foi o que salvou os requisitos não funcionais.

Na redação, o ganho foi de velocidade: a estrutura de casos de uso e de cenários Gherkin é
repetitiva, e gerar o esqueleto a partir dos requisitos economizou bastante tempo.

## Sugestões aproveitadas, modificadas e descartadas

**Aproveitei**, entre outras: separar as regras de negócio dos requisitos funcionais em artefato
próprio (uma regra vale para vários requisitos, então centralizá-la cria um ponto único de
alteração); usar Gherkin nos critérios de aceitação; criar um estado explícito de "Aguardando
pagamento" com reserva temporária; modelar a lista de espera com convite e prazo de aceite em vez
de promoção automática; e incluir cenários de concorrência para a disputa pela última vaga.

**Modifiquei** várias, e em geral pelo mesmo motivo — a sugestão era plausível, mas não se
sustentava diante do documento:

- Os requisitos não funcionais vieram genéricos ("o sistema deve ter bom desempenho e alta
  disponibilidade"). Reescrevi todos com meta e critério de verificação. Requisito que não pode
  ser medido não pode ser aceito nem recusado.
- A IA propôs que o palestrante visse nome, e-mail, telefone e empresa dos inscritos. Restringi a
  nome, organização e cargo, com contato mediado pelo sistema. A fala do palestrante pede a
  *lista de participantes*, não dados de contato; expor e-mail e telefone amplia a exposição de
  dados pessoais sem necessidade demonstrada.
- Sugeriu emissão automática de certificado ao fim do evento. Condicionei à presença registrada,
  porque certificar quem não compareceu esvazia o valor do documento — e como o ponto está aberto
  na elicitação, registrei como premissa explícita, não como decisão silenciosa.
- Sugeriu uma contagem única de "inscritos" no painel do organizador. Separei em três contagens,
  porque somar confirmados com reservas que ainda podem expirar produziria um número enganoso
  para quem precisa decidir sobre divulgação e capacidade.

**Descartei**: SRS completo, modelo de dados, diagrama de classes, protótipo de alta fidelidade,
sugestões de arquitetura e stack, e funcionalidades que ninguém pediu (integração com redes
sociais, gamificação, programa de fidelidade, cupons de desconto). Requisito sem origem na
elicitação é requisito inventado, então registrei essas ideias como sugestões de negócio a
validar, fora do escopo.

## O que mais aprendi

A limitação que mais exigiu atenção foi a **tendência da IA de preencher lacunas em silêncio**.
Diante de uma informação ausente, ela produzia um valor plausível como se fosse dado do cliente.
Tive que instruir explicitamente que toda lacuna fosse marcada como premissa e rastreada até a
pergunta correspondente. Foi a intervenção humana mais importante do trabalho, e mudou o modo
como enxergo o uso da ferramenta: a IA acelera a produção, mas quem responde pelo que é decisão
do stakeholder e pelo que é hipótese da equipe continua sendo o engenheiro de requisitos.

Por isso, o indicador de qualidade que adotei não foi o volume de artefatos, e sim outro: **18
pendências registradas, cada uma com a pergunta formulada e o responsável identificado**. Uma
especificação que esconde as próprias incertezas me parece menos útil do que uma que as declara.

Fico à disposição para trocar ideias, especialmente sobre as decisões de escopo — tenho
curiosidade em saber como os colegas resolveram a questão da reserva de vaga durante o pagamento
e o vínculo entre presença e certificado.

Abraço!
