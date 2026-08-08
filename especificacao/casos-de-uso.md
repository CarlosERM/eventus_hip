# Casos de Uso

As histórias de usuário expressam bem o **valor** desejado, mas são curtas para descrever
fluxos com muitas exceções. Os quatro casos de uso a seguir foram escritos exatamente porque
concentram os pontos em que o sistema pode falhar de formas caras: dinheiro em trânsito,
vagas disputadas, prazos que expiram e documentos que comprovam participação.

Fluxos simples (consultar catálogo, editar cadastro, exportar lista) **não** foram
documentados como casos de uso, para não transformar a especificação em burocracia sem
retorno.

## Diagrama de casos de uso

```mermaid
flowchart LR
  Participante((Participante))
  Organizador((Organizador))
  Financeiro((Equipe Financeira))
  Palestrante((Palestrante))
  Provedor(("Provedor de Pagamentos<br/>ator de sistema"))
  Relogio(("Agendador<br/>ator de sistema"))

  subgraph sistema [Sistema de Gestão de Eventos]
    UC01["UC-01 Inscrever-se em evento pago"]
    UC02["UC-02 Promover participante da lista de espera"]
    UC03["UC-03 Cancelar inscrição e apurar reembolso"]
    UC04["UC-04 Emitir certificado"]
    UCA["Consultar catálogo e programação"]
    UCB["Gerenciar evento e atividades"]
    UCC["Acompanhar inscrições em tempo real"]
    UCD["Registrar presença"]
    UCE["Consultar participantes das próprias atividades"]
    UCF["Confirmar pagamento e aprovar reembolso"]
  end

  Participante --> UCA
  Participante --> UC01
  Participante --> UC03
  Participante --> UC04
  Organizador --> UCB
  Organizador --> UCC
  Organizador --> UCD
  Palestrante --> UCE
  Financeiro --> UCF
  Provedor --> UC01
  Relogio --> UC02
  Relogio --> UC01
  UC03 --> UC02
  UCF --> UC03
```

---

## UC-01 — Inscrever-se em evento pago

| Campo | Conteúdo |
| --- | --- |
| **Identificador** | UC-01 |
| **Ator principal** | Participante |
| **Atores secundários** | Provedor de pagamentos, Agendador (expiração), Equipe Financeira (baixa manual) |
| **Objetivo** | Garantir a vaga do participante em um evento pago, com a vaga protegida durante o pagamento e sem exceder a capacidade. |
| **Histórias** | US-07, US-04, US-05 |
| **Requisitos** | RF-13, RF-14, RF-15, RF-16, RF-17, RF-18, RF-20, RF-26, RF-27, RF-41 |
| **Regras** | RN-01, RN-03, RN-04, RN-09, RN-10, RN-17 |
| **Critérios** | CA-02, CA-04, CA-06, CA-08 |
| **Pré-condições** | Participante autenticado; evento publicado, pago, com inscrições abertas; participante sem inscrição ativa no evento. |
| **Pós-condições de sucesso** | Inscrição confirmada; vaga consumida; pagamento registrado; comprovante emitido e notificado. |
| **Pós-condições de falha** | Nenhuma vaga consumida de forma permanente; nenhuma cobrança sem inscrição correspondente. |
| **Frequência** | Muito alta, com forte concentração na abertura das inscrições. |

### Fluxo principal

1. O participante seleciona um evento no catálogo e solicita a inscrição.
2. O sistema verifica que o evento está com inscrições abertas (RN-17) e que o participante
   não possui inscrição ativa nele (RN-09).
3. O sistema apresenta a programação e o participante seleciona as atividades desejadas.
4. O sistema valida a ausência de conflito de horário entre as atividades escolhidas (RN-10).
5. O sistema verifica a disponibilidade de vagas no evento e em cada atividade selecionada
   (RN-01).
6. O sistema exibe o valor, a política de cancelamento e a política de reembolso, e solicita a
   aceitação dos termos.
7. O sistema cria a inscrição na situação **Aguardando pagamento** e reserva a vaga pelo prazo
   configurado (RN-03).
8. O participante escolhe o meio de pagamento e é conduzido ao provedor de pagamentos.
9. O provedor confirma o pagamento e notifica o sistema.
10. O sistema registra o pagamento, altera a inscrição para **Confirmada** e consolida a vaga.
11. O sistema gera o comprovante com identificador único, disponibiliza-o e envia por e-mail
    (RF-20, RF-41).

### Fluxos alternativos

| ID | Condição | Tratamento |
| --- | --- | --- |
| A1 | Evento gratuito | Os passos 6 a 10 são substituídos pela confirmação imediata da inscrição (RN-02, RF-31); segue no passo 11. |
| A2 | Pagamento por boleto | A reserva usa o prazo estendido configurado para o meio (RN-03, D-18); a confirmação ocorre de forma assíncrona, podendo levar dias. |
| A3 | Baixa manual pelo financeiro | O passo 9 é substituído pela confirmação manual, com autor, data e justificativa registrados (RF-28, RNF-06). |
| A4 | Participante vindo da lista de espera | O caso de uso inicia no passo 7, com a vaga já bloqueada por UC-02, dentro do prazo de aceite. |
| A5 | Ajuste posterior das atividades | O participante retorna ao passo 3 para incluir ou remover atividades, repetindo as validações 4 e 5 (D-17). |

### Fluxos de exceção

| ID | Condição | Tratamento |
| --- | --- | --- |
| E1 | Vagas esgotadas no passo 5 | O sistema informa o esgotamento e oferece a lista de espera (RF-21); UC-01 encerra sem criar inscrição. |
| E2 | Conflito de horário no passo 4 | O sistema recusa a seleção, indica a atividade conflitante e sugere alternativas (RN-10); retorna ao passo 3. |
| E3 | Última vaga tomada por outro participante concorrente | A transação é recusada com tratamento equivalente a E1; a integridade é garantida por RNF-09. |
| E4 | Prazo de reserva expira sem pagamento | O agendador altera a inscrição para **Expirada**, libera a vaga e a oferece à lista de espera (RN-04, CA-06). |
| E5 | Pagamento recusado pelo provedor | A reserva é mantida até o fim do prazo e nova tentativa é permitida (CA-02). |
| E6 | Provedor de pagamentos indisponível | O sistema informa a indisponibilidade, preserva a reserva e mantém as demais funções operando (RNF-14). |
| E7 | Pagamento confirmado após a expiração, com vaga disponível | A inscrição é restabelecida como **Confirmada** (CA-06). |
| E8 | Pagamento confirmado após a expiração, sem vaga | A inscrição permanece **Expirada** e um reembolso integral é aberto automaticamente (CA-06). |
| E9 | Inscrição em duplicidade | A solicitação é recusada com indicação da inscrição existente (RN-09). |

### Fluxo do caso de uso

```mermaid
sequenceDiagram
    actor P as Participante
    participant S as Sistema
    participant G as Provedor de Pagamentos
    participant A as Agendador

    P->>S: Solicita inscrição e seleciona atividades
    S->>S: Valida conflito de horário e disponibilidade
    alt Vagas esgotadas
        S-->>P: Oferece lista de espera (UC-02)
    else Vaga disponível
        S->>S: Cria inscrição "Aguardando pagamento" e reserva a vaga
        S-->>P: Exibe prazo restante da reserva
        P->>G: Efetua o pagamento
        alt Pagamento confirmado no prazo
            G-->>S: Notifica confirmação
            S->>S: Confirma inscrição e consolida a vaga
            S-->>P: Comprovante disponível e enviado por e-mail
        else Prazo esgotado sem confirmação
            A->>S: Executa rotina de expiração
            S->>S: Expira a inscrição e libera a vaga
            S-->>P: Notifica a expiração
        end
    end
```

---

## UC-02 — Promover participante da lista de espera

| Campo | Conteúdo |
| --- | --- |
| **Identificador** | UC-02 |
| **Ator principal** | Sistema (disparado por evento de liberação de vaga) |
| **Atores secundários** | Participante em espera, Agendador, Organizador |
| **Objetivo** | Ocupar vagas liberadas de forma automática, justa e rastreável, sem intervenção manual da organização. |
| **Histórias** | US-10, US-11 |
| **Requisitos** | RF-21, RF-22, RF-23, RF-24, RF-25, RF-41 |
| **Regras** | RN-01, RN-04, RN-08, RN-17 |
| **Critérios** | CA-03 |
| **Pré-condições** | Evento com vagas esgotadas e lista de espera não vazia; uma vaga foi liberada por cancelamento, expiração de reserva ou ampliação de capacidade. |
| **Pós-condições de sucesso** | Vaga ocupada por inscrição do primeiro participante que aceitou o convite, ou devolvida ao catálogo se a fila se esgotar. |
| **Pós-condições de falha** | A vaga não permanece indefinidamente bloqueada. |
| **Frequência** | Média, concentrada em eventos populares. |

### Gatilhos

- Cancelamento de inscrição confirmada (UC-03).
- Expiração de reserva não paga (UC-01, E4).
- Ampliação da capacidade do evento ou da atividade (RF-11, RN-16).

### Fluxo principal

1. O sistema detecta a liberação de uma vaga e identifica a lista de espera correspondente.
2. O sistema bloqueia a vaga liberada, impedindo que seja tomada por novos interessados
   (RN-08).
3. O sistema seleciona o primeiro participante da fila por ordem de entrada.
4. O sistema cria um convite com prazo de aceite configurado, limitado ao início do evento.
5. O sistema notifica o participante convidado, informando o prazo (RF-41).
6. O participante aceita o convite dentro do prazo.
7. O sistema encaminha o participante para UC-01, passo 7, com a vaga já bloqueada, ou
   confirma diretamente a inscrição em evento gratuito.
8. O sistema remove o participante da lista de espera e reordena as posições remanescentes.

### Fluxos alternativos

| ID | Condição | Tratamento |
| --- | --- | --- |
| A1 | Recusa explícita do convite | O participante é removido da fila e o fluxo retorna ao passo 3 para o seguinte. |
| A2 | Evento gratuito | O aceite confirma a inscrição imediatamente, sem etapa de pagamento (RN-02). |
| A3 | Ampliação de capacidade libera várias vagas | O fluxo é executado uma vez por vaga liberada, respeitando a ordem da fila. |
| A4 | Saída voluntária da lista de espera | O participante é removido e as posições são reordenadas, sem afetar convites em andamento (RF-24). |

### Fluxos de exceção

| ID | Condição | Tratamento |
| --- | --- | --- |
| E1 | Prazo de aceite expira | O convite é encerrado, o participante sai da fila e o fluxo retorna ao passo 3 (CA-03). |
| E2 | Fila esgotada sem aceite | A vaga é desbloqueada e retorna ao catálogo como disponível; o evento deixa de ser exibido como esgotado. |
| E3 | Convidado passou a ter conflito de horário desde a entrada na fila | O convite é recusado com a indicação do conflito e o fluxo segue para o próximo da fila (RN-10). |
| E4 | Evento já iniciado | Nenhum convite é emitido e a lista de espera é encerrada (RN-17). |
| E5 | Aceite do convite quando a vaga já foi consumida por falha de concorrência | A operação é recusada de forma controlada e o participante retorna à primeira posição da fila (RNF-09). |

---

## UC-03 — Cancelar inscrição e apurar reembolso

| Campo | Conteúdo |
| --- | --- |
| **Identificador** | UC-03 |
| **Ator principal** | Participante |
| **Atores secundários** | Equipe Financeira, Organizador, Provedor de pagamentos |
| **Objetivo** | Permitir o cancelamento autônomo da inscrição, aplicar a política do evento e apurar o reembolso devido sem negociação caso a caso. |
| **Histórias** | US-12, US-13, US-09 |
| **Requisitos** | RF-29, RF-30, RF-32, RF-33, RF-34, RF-35, RF-41 |
| **Regras** | RN-04, RN-05, RN-06, RN-07, RN-18 |
| **Critérios** | CA-05 |
| **Pré-condições** | Participante autenticado com inscrição ativa (confirmada ou aguardando pagamento). |
| **Pós-condições de sucesso** | Inscrição cancelada; vaga liberada e oferecida à lista de espera; reembolso apurado conforme a política e encaminhado ao financeiro quando devido. |
| **Pós-condições de falha** | Inscrição inalterada, com motivo informado ao participante. |
| **Frequência** | Média. |

### Fluxo principal

1. O participante acessa suas inscrições e solicita o cancelamento de uma delas.
2. O sistema verifica se o evento permite cancelamento pelo participante (RN-05).
3. O sistema verifica se a solicitação está dentro do prazo-limite do evento (RN-05).
4. O sistema calcula o valor do reembolso devido segundo a política e a antecedência (RN-06).
5. O sistema apresenta as consequências do cancelamento, incluindo o valor a ser devolvido ou
   a ausência de devolução, e solicita a confirmação.
6. O participante confirma o cancelamento.
7. O sistema altera a inscrição para **Cancelada** e libera a vaga.
8. O sistema aciona UC-02 para a lista de espera do evento e das atividades envolvidas.
9. Havendo valor devido, o sistema registra a solicitação de reembolso para análise do
   financeiro (RF-29).
10. O sistema notifica o participante do cancelamento e da situação do reembolso (RF-41).
11. A equipe financeira analisa a solicitação, aprova ou recusa com justificativa, e o
    reembolso é processado junto ao provedor, com registro no histórico financeiro (RN-18).

### Fluxos alternativos

| ID | Condição | Tratamento |
| --- | --- | --- |
| A1 | Inscrição ainda não paga | Os passos 4, 9 e 11 são dispensados: a reserva é encerrada e a vaga liberada de imediato. |
| A2 | Evento não reembolsável | O passo 4 resulta em valor zero; o cancelamento prossegue, com aviso explícito no passo 5. |
| A3 | Cancelamento pelo organizador ou do evento inteiro | O ator principal passa a ser o organizador; os passos 2 e 3 são dispensados e o reembolso é integral (RN-07, RF-12). |
| A4 | Cancelamento de atividade específica sem sair do evento | Apenas a vaga da atividade é liberada; o cálculo do reembolso considera a política do evento quanto a atividades pagas isoladamente. |
| A5 | Recusa do reembolso pelo financeiro | A justificativa é registrada e comunicada ao participante; o cancelamento permanece válido. |

### Fluxos de exceção

| ID | Condição | Tratamento |
| --- | --- | --- |
| E1 | Evento não permite cancelamento pelo participante | A opção não é oferecida; o sistema informa a política e o canal de atendimento (RF-33). |
| E2 | Prazo-limite já vencido | O cancelamento é recusado com indicação do prazo e do canal de atendimento (CA-05). |
| E3 | Certificado já emitido | O cancelamento invalida o certificado e a validação pública passa a indicar essa condição (RN-15). |
| E4 | Falha no estorno junto ao provedor | O reembolso fica pendente com registro do erro, e o financeiro é alertado para tratamento manual (RNF-24). |
| E5 | Evento já iniciado ou encerrado | O cancelamento pelo participante é indisponível; apenas a organização pode agir. |

---

## UC-04 — Emitir certificado

| Campo | Conteúdo |
| --- | --- |
| **Identificador** | UC-04 |
| **Ator principal** | Participante |
| **Atores secundários** | Organizador (registro de presença), validador externo |
| **Objetivo** | Emitir documento fidedigno de participação, com carga horária correta e verificável por terceiros. |
| **Histórias** | US-14, US-15, US-16 |
| **Requisitos** | RF-36, RF-37, RF-38, RF-39, RF-40, RF-41 |
| **Regras** | RN-11, RN-12, RN-15 |
| **Critérios** | CA-07 |
| **Pré-condições** | Evento encerrado; inscrição confirmada e quitada; presença registrada pela organização. |
| **Pós-condições de sucesso** | Certificado em PDF disponível ao participante, com código único registrado e verificável. |
| **Pós-condições de falha** | Nenhum certificado emitido; motivo da recusa informado. |
| **Frequência** | Alta, concentrada nos dias seguintes a cada evento. |

### Fluxo principal

1. O organizador registra a presença dos participantes por atividade, durante ou após o evento
   (RF-36).
2. O evento é encerrado e o sistema notifica os participantes elegíveis sobre a
   disponibilidade do certificado (RF-41).
3. O participante solicita a emissão do certificado.
4. O sistema verifica, cumulativamente: encerramento do evento, inscrição confirmada,
   pagamento quitado sem reembolso e presença mínima exigida (RN-11, RN-12).
5. O sistema calcula a carga horária a partir das atividades com presença registrada.
6. O sistema gera o PDF com nome, evento, atividades, carga horária, data de emissão e código
   único de validação (RF-38).
7. O sistema disponibiliza o certificado para download e registra a emissão.

### Fluxos alternativos

| ID | Condição | Tratamento |
| --- | --- | --- |
| A1 | Emissão em lote pelo organizador | Os passos 3 a 7 são executados para todos os participantes elegíveis, com notificação individual (RF-40). |
| A2 | Validação por terceiro | Um validador externo consulta o código na página pública e obtém a confirmação com dados mínimos (RF-39, RNF-19). |
| A3 | Geração acima do tempo aceitável | A emissão passa a ser assíncrona, com notificação quando o arquivo estiver pronto (RNF-10). |
| A4 | Reemissão | O participante emite novamente o mesmo certificado, mantendo-se o código original. |

### Fluxos de exceção

| ID | Condição | Tratamento |
| --- | --- | --- |
| E1 | Presença insuficiente | A emissão é recusada com indicação do percentual exigido e do apurado (CA-07). |
| E2 | Nenhuma presença registrada | A emissão é recusada; o participante é orientado a procurar a organização em caso de divergência. |
| E3 | Pagamento pendente ou reembolsado | A emissão é recusada por não atendimento a RN-11. |
| E4 | Divergência no registro de presença | O organizador corrige o registro, com trilha de auditoria (RNF-06), e a emissão é reprocessada. |
| E5 | Inscrição cancelada após a emissão | O certificado é invalidado e a página de validação passa a indicá-lo como inválido (RN-15). |

---

## Rastreabilidade dos casos de uso

| Caso de uso | Lacunas que ele torna visíveis |
| --- | --- |
| UC-01 | D-06, D-12, D-16, D-17, D-18 |
| UC-02 | D-04, D-16 |
| UC-03 | D-01, D-02, D-03 |
| UC-04 | D-05 |

Foi ao detalhar os fluxos de exceção que a maioria das lacunas ganhou consequência prática:
sem definir o prazo de reserva, não é possível escrever E4 de UC-01; sem definir a política de
reembolso, não é possível escrever o passo 4 de UC-03.
