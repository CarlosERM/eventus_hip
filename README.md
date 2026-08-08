# Engenharia de Requisitos com GenAI — Sistema de Gestão de Eventos (Eventus)

Atividade prática de análise e especificação de requisitos. A partir de um documento de
elicitação já existente, o trabalho consistiu em analisar as informações levantadas,
identificar requisitos, regras de negócio, lacunas e ambiguidades, decidir quais artefatos de
especificação representariam melhor o problema e produzi-los, usando Inteligência Artificial
Generativa como apoio à análise e à redação.

O objetivo não foi gerar documentação automaticamente, e sim usar a IA como interlocutora
técnica: para questionar interpretações, ampliar a busca por casos não previstos e acelerar a
redação de artefatos cuja estrutura é repetitiva.

## Estrutura do repositório

```
.
├── README.md                              este documento e a reflexão sobre o uso da IA
├── post-forum.md                          postagem de compartilhamento da atividade
├── elicitacao/
│   └── documento-elicitacao.md            documento fornecido, com trechos identificados
├── analise/
│   ├── requisitos-funcionais.md           47 requisitos funcionais com origem e prioridade
│   ├── requisitos-nao-funcionais.md       25 requisitos não funcionais com critério de verificação
│   ├── regras-de-negocio.md               20 regras de negócio, separando elicitado de premissa
│   └── duvidas-e-lacunas.md               18 pendências, com pergunta e premissa adotada
└── especificacao/
    ├── historias-de-usuario.md            22 histórias em 9 épicos, mais 4 histórias técnicas
    ├── criterios-de-aceitacao.md          9 conjuntos de cenários em Gherkin
    ├── casos-de-uso.md                    4 casos de uso detalhados dos fluxos críticos
    ├── maquina-de-estados-inscricao.md    ciclo de vida da inscrição
    ├── matriz-de-rastreabilidade.md       elicitação ↔ requisitos ↔ artefatos
    └── glossario.md                       vocabulário do domínio
```

Sugestão de leitura: `elicitacao/` para o ponto de partida, `analise/` para o resultado da
leitura crítica e `especificacao/` para os artefatos. A
[matriz de rastreabilidade](especificacao/matriz-de-rastreabilidade.md) conecta tudo.

## Resultado em números

| Item | Quantidade |
| --- | --- |
| Requisitos funcionais | 47 |
| Requisitos não funcionais | 25 |
| Regras de negócio | 20 (11 originadas de premissas a confirmar) |
| Dúvidas e lacunas | 18 (10 apontadas pelo documento, 8 encontradas na análise) |
| Histórias de usuário | 22 de usuário + 4 técnicas |
| Conjuntos de critérios de aceitação | 9, com 38 cenários |
| Casos de uso detalhados | 4, com 18 fluxos alternativos e 24 de exceção |

---

## Artefatos escolhidos e por quê

A escolha partiu de uma leitura do problema: o Sistema de Gestão de Eventos **não é complexo em
funcionalidades, e sim em regras condicionais e estados**. Praticamente toda funcionalidade
depende de uma pergunta ("o evento permite cancelar?", "o pagamento foi confirmado?", "há
presença registrada?"). O critério de escolha, portanto, foi: *qual artefato torna essas
condições visíveis e verificáveis?*

| Artefato | Por que foi escolhido |
| --- | --- |
| **Histórias de usuário** | Os requisitos foram levantados por entrevista, em linguagem de necessidade ("gostaria de...", "precisamos de..."). Histórias preservam essa origem e o benefício pretendido, o que evita a perda de intenção. Foram organizadas em épicos por tema para dar visão de backlog aos organizadores. |
| **Critérios de aceitação em Gherkin** | Foi o artefato mais produtivo da atividade, por um motivo prático: **não é possível escrever "Então" sem decidir o resultado esperado**. Escrever os cenários forçou a explicitar prazos, valores e comportamentos que as entrevistas deixaram implícitos, e foi assim que várias lacunas ficaram evidentes. Além disso, servem diretamente como base de teste. |
| **Casos de uso** | Histórias são curtas para fluxos com muitas exceções. Inscrição com pagamento, lista de espera, cancelamento com reembolso e emissão de certificado envolvem dinheiro, prazos e concorrência — 24 fluxos de exceção que se perderiam em cartões de história. Foram escritos apenas para esses quatro fluxos. |
| **Máquina de estados da inscrição** | A inscrição é a entidade central e a maioria das regras é, na verdade, restrição de transição. O diagrama expôs combinações que nenhum stakeholder mencionou, como pagamento confirmado após a expiração da reserva e invalidação de certificado já emitido. |
| **Matriz de rastreabilidade** | Responde a "de onde veio este requisito?" e "esta fala foi atendida?". Neste projeto teve um uso extra: como 11 regras nascem de premissas não confirmadas, a matriz mostra exatamente o que revisar se o stakeholder responder de outra forma. |
| **Glossário** | Boa parte das ambiguidades era de vocabulário: "inscrito" tem três significados possíveis, "vaga" tem quatro situações, "presença" não estava definida. Sem glossário, os demais artefatos herdariam a ambiguidade. |

### Artefatos deliberadamente não produzidos

| Artefato | Motivo da exclusão |
| --- | --- |
| Documento SRS monolítico no padrão IEEE 830 | Duplicaria o conteúdo já modularizado em `analise/` e `especificacao/`, com alto custo de manutenção e leitura, sem acrescentar informação. |
| Diagrama de classes e modelo entidade-relacionamento | Descrevem **solução**, não requisito. Nesta etapa, definir tabelas antes de confirmar as premissas de negócio (D-16, D-06) seria antecipar decisões sobre hipóteses. |
| Protótipo de alta fidelidade | O documento de elicitação não traz requisitos de interface, e um protótipo detalhado transmitiria falsa sensação de decisão tomada sobre pontos ainda abertos. |
| BPMN dos processos completos | Sobreposto aos casos de uso e à máquina de estados para este escopo. Seria justificável se houvesse processos entre departamentos com handoffs formais. |
| Backlog estimado com pontos de história | Estimar sobre requisitos cujas regras centrais ainda são premissas produziria número sem valor. |

---

## Reflexão sobre o uso da Inteligência Artificial Generativa

### Ferramenta utilizada

**Cursor** com modelo **Claude (família Opus/Sonnet)**, em sessão de trabalho iterativa sobre o
próprio repositório, com o documento de elicitação em contexto. Duas características do arranjo
importaram para o resultado: a IA lia os artefatos já escritos ao gerar os seguintes, o que
manteve a consistência dos identificadores; e o versionamento em Git permitiu revisar cada
sugestão antes de incorporá-la.

### Como a IA apoiou cada etapa

**1. Análise do documento de elicitação.** A primeira utilidade não foi produzir texto, e sim
**confrontar interpretações**. Ao pedir uma releitura crítica das falas, a IA apontou o atrito
entre `[E-05]` ("vários workshops no mesmo dia") e `[E-10]` ("workshops do mesmo horário
ocorrem simultaneamente"), que na leitura inicial parecia apenas um requisito de agenda. A
conclusão de que se tratava de exclusão mútua entre atividades concorrentes veio dessa
discussão e virou RN-10.

**2. Identificação de requisitos.** A IA foi usada para varredura sistemática, fala por fala,
gerando requisitos candidatos. O ganho foi de cobertura e velocidade; o trabalho humano ficou na
triagem, que foi substancial — descrita adiante.

**3. Separação entre requisito funcional e regra de negócio.** Aqui a IA teve papel de
verificadora. Ao revisar a primeira versão, apontou itens formulados como funcionalidade que
eram, na verdade, restrição ("o sistema deve permitir cancelar até 7 dias antes" é RF-32
condicionado por RN-05). Essa separação melhorou a especificação: uma regra citada por vários
requisitos passou a ter um único ponto de alteração.

**4. Requisitos não funcionais.** Como `[O-09]` declara que nada foi levantado, a IA foi usada
para propor uma lista inicial por categoria. A primeira versão era genérica ("o sistema deve ser
seguro, rápido e disponível") e foi rejeitada. A iteração produtiva veio de uma restrição
imposta no pedido: *cada requisito deve ter critério de verificação objetivo*. Foi essa
exigência que transformou intenções em requisitos.

**5. Sugestão de artefatos de especificação.** A IA recomendou um conjunto amplo, incluindo SRS
completo, BPMN, diagrama de classes e protótipo. A análise crítica dessa lista está registrada
acima e é, em si, parte do resultado da atividade.

**6. Elaboração dos artefatos.** Nesta etapa a IA foi mais produtiva: a estrutura de casos de
uso e cenários Gherkin é repetitiva, e gerar o esqueleto a partir dos requisitos economizou
tempo considerável. A revisão humana concentrou-se na coerência entre artefatos e na correção
das regras.

**7. Busca por casos não previstos.** O uso de maior retorno foi perguntar "o que pode dar
errado neste fluxo que ninguém mencionou?". Daí saíram, entre outros: pagamento por boleto
confirmado depois da expiração da reserva (com e sem vaga disponível), certificado emitido e
depois invalidado por estorno, prazo de aceite da lista de espera maior que o tempo restante até
o evento, e conflito de horário surgido entre a entrada na fila e o convite.

### Sugestões aceitas

| Sugestão da IA | Por que foi aceita |
| --- | --- |
| Separar regras de negócio dos requisitos funcionais em artefato próprio | Uma regra vale para vários requisitos; centralizá-la eliminou repetição e criou ponto único de alteração. |
| Usar Gherkin nos critérios de aceitação | Formato que obriga a decidir o resultado esperado. Foi o principal mecanismo de descoberta de ambiguidades. |
| Criar estado explícito de "Aguardando pagamento" com reserva temporária | Resolve `[O-06]` de forma equilibrada: protege o participante durante o pagamento sem travar a vaga indefinidamente. |
| Modelar a lista de espera com convite e prazo de aceite, em vez de promoção automática | Promoção automática geraria inscrição paga não desejada; o convite com prazo respeita a autonomia do participante. |
| Incluir estado "Convite enviado" na máquina de estados | Sem ele, a vaga oferecida ao primeiro da fila apareceria como disponível e poderia ser tomada por outro, quebrando a ordem da fila. |
| Adicionar cenários de concorrência na disputa pela última vaga | `[E-06]` pede controle automático de vagas, e a falha mais provável desse controle é a concorrência no pico de abertura. |
| Distinguir "Concluída" de "Ausente" após o encerramento do evento | Tornou verificável a relação entre presença e certificado, exigida por `[O-04]`. |
| Registrar premissas explicitamente em vez de decidir silenciosamente | Permitiu prosseguir com a especificação sem esconder que a decisão é do stakeholder. |

### Sugestões modificadas

| Sugestão original da IA | Como foi modificada | Justificativa |
| --- | --- | --- |
| Requisitos não funcionais genéricos: "o sistema deve ter bom desempenho e alta disponibilidade" | Reescritos com meta e critério de verificação (p95 de 2 s no catálogo, 99,5% de disponibilidade mensal, 200 requisições concorrentes para 1 vaga com exatamente 1 sucesso) | Requisito não verificável não é requisito: não há como aceitar nem recusar a entrega. |
| Palestrante veria nome, e-mail, telefone e empresa dos inscritos | Restrito a nome, organização e cargo, com contato mediado pelo sistema (RN-13) | `[E-14]` pede a lista de participantes; não pede dados de contato. Expor e-mail e telefone amplia a superfície de dados pessoais sem necessidade demonstrada, contrariando a minimização exigida pela LGPD. |
| Certificado emitido automaticamente ao fim do evento | Condicionado a presença registrada, com percentual mínimo em eventos multiatividade (RN-11, RN-12) | Certificar quem não compareceu compromete o valor do documento. Como `[O-04]` deixa a questão aberta, a opção mais conservadora foi adotada como premissa explícita, e não como decisão silenciosa. |
| Reembolso integral em qualquer cancelamento | Faixas por antecedência e possibilidade de evento não reembolsável (RN-06) | `[E-12]` afirma que em alguns casos há direito e em outros não; regra única contrariaria a fala do stakeholder. |
| Prazo único de 30 minutos de reserva para todos os meios de pagamento | Prazo parametrizável por meio, com prazo estendido para boleto (RN-03, D-18) | Boleto pode levar dias para ser confirmado; prazo único inviabilizaria o meio de pagamento. |
| Contagem única de "inscritos" no painel do organizador | Três contagens separadas: confirmadas, reservas e lista de espera (RN-20) | Somar situações distintas produziria número enganoso, levando o organizador a contar como vendidas vagas que ainda podem expirar. |
| Lista de espera com promoção imediata e sem bloqueio da vaga | Vaga bloqueada durante o prazo de aceite (RN-08) | Sem bloqueio, um novo interessado tomaria a vaga oferecida a quem esperava na fila. |
| Estrutura de pastas com um único arquivo de requisitos | Mantida a estrutura sugerida no enunciado, com artefatos separados por finalidade | Arquivos por finalidade facilitam revisão e diferenciação em Git. |

### Sugestões descartadas

| Sugestão da IA | Motivo do descarte |
| --- | --- |
| Produzir um SRS completo no padrão IEEE 830 | Duplicaria o conteúdo dos artefatos modulares, com alto custo de manutenção e sem informação nova. |
| Modelo de dados (ER) e diagrama de classes | Descrevem solução. Com premissas centrais ainda por confirmar (D-16 sobre o nível de controle das vagas), o modelo teria de ser refeito. |
| Protótipo navegável de alta fidelidade | Sem requisitos de interface na elicitação, o protótipo apresentaria como decidido o que ainda está aberto. |
| Sugestão de arquitetura, stack e provedor de nuvem | Fora do escopo da atividade, que trata de requisitos, não de solução técnica. |
| Requisito de integração com redes sociais para divulgação | Não foi mencionado por nenhum stakeholder. Requisito sem origem é requisito inventado. |
| Requisitos de gamificação e programa de fidelidade | Mesma razão: acréscimo plausível, porém sem base na elicitação. Registrado como sugestão de negócio, não como requisito. |
| Emissão de nota fiscal e integração fiscal | Necessidade real em cobrança, mas não levantada e dependente de informação que não temos. Registrada em "fora do escopo" para validação. |
| Estimativas em pontos de história para o backlog | Estimar sobre premissas não confirmadas produz número sem significado. |
| Definir "tempo real" do painel como atualização instantânea | Impreciso e tecnicamente inviável como requisito; substituído por latência declarada de 5 segundos (RNF-11). |
| Aceitar overbooking controlado para maximizar ocupação | Contraria diretamente `[E-06]` e a expectativa dos organizadores; incluído em RNF-09 o oposto, com teste de concorrência. |

### Limitações observadas no uso da IA

Registro honesto do que exigiu vigilância, porque isso também é resultado da atividade:

1. **Tendência a preencher lacunas em silêncio.** Diante de informação ausente, a IA produzia um
   valor plausível como se fosse dado do cliente. Foi necessário instruir explicitamente que
   toda lacuna fosse marcada como premissa e rastreada. Essa foi a intervenção humana mais
   importante do trabalho.
2. **Ampliação de escopo.** Sugeriu recorrentemente funcionalidades comuns em plataformas de
   eventos (cupons, integração social, gamificação, aplicativo nativo) que ninguém pediu. Sem
   triagem, o documento cresceria com requisitos sem origem.
3. **Requisitos não funcionais decorativos.** A primeira versão trazia adjetivos, não metas.
   Só a exigência de critério de verificação tornou o artefato útil.
4. **Otimismo nos fluxos.** Os fluxos principais saíam bem; as exceções, quase sempre
   incompletas. Foi preciso perguntar ativamente pelo que pode falhar, várias vezes por fluxo.
5. **Deriva de identificadores.** Em geração de textos longos, houve numeração inconsistente e
   referências cruzadas erradas, que exigiram conferência manual entre artefatos.
6. **Ausência de contexto do negócio.** A IA não sabe o custo de um cancelamento tardio para a
   Eventus, nem a tolerância da empresa a risco financeiro. Toda decisão sobre prazos e valores
   permaneceu, corretamente, do lado humano — e por isso está registrada como premissa a
   confirmar, e não como definição.

### Conclusão

A IA foi mais valiosa como **revisora crítica e geradora de cenários** do que como redatora. O
ponto de maior retorno não foi pedir "escreva os requisitos", mas "quais destas falas se
contradizem?", "o que pode dar errado neste fluxo?" e "este requisito é verificável?". A decisão
sobre o que entra no escopo, o que é premissa e o que precisa voltar ao stakeholder permaneceu
integralmente humana — que é, afinal, o trabalho do engenheiro de requisitos.

O indicador de qualidade que este repositório assume não é o volume de artefatos, e sim outro:
**18 pendências registradas com pergunta formulada e responsável identificado**. Uma
especificação que esconde as próprias incertezas é menos útil do que uma que as declara.

---

## Como navegar pelos artefatos

```mermaid
flowchart TD
    Elicitacao["documento-elicitacao.md<br/>falas E-01 a E-14 e observações O-01 a O-09"]

    subgraph analise [analise]
        RF["requisitos-funcionais.md"]
        RNF["requisitos-nao-funcionais.md"]
        RN["regras-de-negocio.md"]
        DL["duvidas-e-lacunas.md"]
    end

    subgraph especificacao [especificacao]
        US["historias-de-usuario.md"]
        CA["criterios-de-aceitacao.md"]
        UC["casos-de-uso.md"]
        ME["maquina-de-estados-inscricao.md"]
        GL["glossario.md"]
        MR["matriz-de-rastreabilidade.md"]
    end

    Elicitacao --> RF
    Elicitacao --> RN
    Elicitacao --> DL
    Elicitacao -->|"lacuna O-09"| RNF
    DL -->|"premissas P-01 a P-10"| RN
    RF --> US
    RN --> US
    US --> CA
    US --> UC
    RN --> ME
    UC --> ME
    GL --> US
    GL --> UC
    MR --- Elicitacao
    MR --- RF
    MR --- US
    MR --- CA
```

## Licença e uso

Trabalho acadêmico produzido para a disciplina de Engenharia de Requisitos. O documento de
elicitação em `elicitacao/` é material didático fornecido pelo curso e está reproduzido apenas
para fins de rastreabilidade da análise.
