# Dúvidas, Ambiguidades e Lacunas

Este artefato é o registro das questões que **não podem ser resolvidas pela equipe técnica**
e precisam de decisão dos stakeholders. Ele cumpre três papéis: (1) tornar visível o que
ainda é incerto, (2) formular a pergunta exata a ser feita em vez de um comentário vago, e
(3) declarar a **premissa adotada** para que a especificação possa prosseguir sem travar.

Nenhuma premissa é decisão de negócio: é hipótese de trabalho, marcada como tal nos
artefatos, sujeita a retrabalho controlado se a resposta divergir.

## 1. Lacunas apontadas pelo próprio documento de elicitação

| ID | Lacuna | Pergunta a levar ao stakeholder | Responsável pela resposta | Premissa adotada | Impacto se a premissa estiver errada |
| --- | --- | --- | --- | --- | --- |
| D-01 | `[O-01]` Não há prazo-limite para o participante cancelar sua inscrição. | Até quando o participante pode cancelar por conta própria? O prazo é igual para todos os eventos ou definido evento a evento? | Organizadores + Financeiro | **P-01**: cancelamento self-service até 7 dias antes do início, parametrizável por evento (RN-05). | Baixo. O prazo é parâmetro; alterar não muda o fluxo, apenas o valor padrão. |
| D-02 | `[O-02]` Não está claro em quais situações há reembolso. | Qual é a política de reembolso? Existe escalonamento por antecedência? Há retenção de taxa administrativa? Quem aprova, o financeiro ou é automático? | Financeiro + jurídico | **P-02**: faixas 100% / 50% / 0% conforme antecedência, com aprovação do financeiro e flag "não reembolsável" por evento (RN-06). | Médio. Faixas são parâmetros, mas a existência de aprovação manual afeta o fluxo de UC-03. |
| D-03 | `[O-02]` Não foi definido o tratamento quando a Eventus cancela o evento. | Em caso de cancelamento pela própria empresa, o reembolso é sempre integral, mesmo em evento marcado como não reembolsável? | Direção + Financeiro | **P-03**: reembolso integral, independentemente da política do evento (RN-07). | Baixo. É a interpretação mais defensável do ponto de vista do consumidor. |
| D-04 | `[O-03]` Não foi informado como funcionará a lista de espera. | A fila é por ordem de entrada ou há prioridade (associados, ordem de chegada, sorteio)? Quanto tempo o convidado tem para aceitar? A vaga fica bloqueada nesse período? | Organizadores | **P-04**: FIFO, convite com 24 horas de prazo e vaga bloqueada durante o prazo (RN-08). | Alto se houver critério de prioridade, pois muda a modelagem da fila e o UC-02. |
| D-05 | `[O-04]` Não foi definido se o certificado é automático ou depende de presença. | A emissão exige confirmação de presença? Como a presença é registrada (check-in no local, leitura de código, lista manual)? Existe percentual mínimo de participação em eventos de vários dias? | Organizadores | **P-05**: exige presença registrada pela organização, com mínimo de 75% da carga horária em eventos multiatividade (RN-11, RN-12). | Alto. Se o certificado for automático, RF-36 (registro de presença) sai do escopo. |
| D-06 | `[O-06]` Não está definido se a vaga é reservada ao iniciar o pagamento ou só após a confirmação. | A vaga deve ser garantida enquanto o participante paga? Por quanto tempo? Como tratar boleto, cujo prazo de confirmação é de dias? | Organizadores + Financeiro | **P-06**: reserva de 30 minutos ao iniciar o pagamento; para boleto, prazo estendido configurável (RN-03, RN-04). | Alto. Define a existência do estado "Aguardando pagamento" e a rotina de expiração (RF-15, RF-16). |
| D-07 | `[O-07]` Não foi discutido o tratamento de inscrições em atividades com horários conflitantes. | O sistema deve bloquear a inscrição conflitante, apenas alertar, ou permitir a sobreposição? Há tolerância para atividades que se encostam (fim 10h00 / início 10h00)? | Organizadores | **P-07**: bloqueio da inscrição, com indicação da atividade conflitante; sobreposição contígua permitida (RN-10). | Médio. Se for apenas alerta, o critério de aceitação CA-04 muda de "bloqueia" para "confirma com aviso". |
| D-08 | `[O-08]` Não foi definido quais dados dos participantes o palestrante pode ver. | O palestrante precisa de contato direto ou basta nome e organização? Há previsão de envio de material aos inscritos? | Organizadores + encarregado de dados (LGPD) | **P-08**: apenas nome, organização e cargo; contato mediado pelo sistema (RN-13). | Médio. Ampliar exige base legal e consentimento; restringir demais pode frustrar `[E-14]`. |
| D-09 | `[O-05]` Não foi informado como serão enviados comprovantes e notificações. | Quais canais serão usados (e-mail, WhatsApp, SMS, notificação no sistema)? Existe provedor já contratado? | TI + Organizadores | **P-10**: e-mail como canal único nesta versão, com notificações transacionais obrigatórias e histórico de envio (RN-19, RF-41, RF-42). | Baixo, dado o isolamento previsto em RNF-25. |
| D-10 | `[O-09]` Nenhum requisito não funcional foi levantado. | Quais são os limites aceitáveis de desempenho, disponibilidade e os compromissos de segurança, acessibilidade e privacidade? Há política corporativa ou obrigação contratual a observar? | TI + direção + encarregado de dados | Proposta completa em [requisitos-nao-funcionais.md](requisitos-nao-funcionais.md), com valores explicitamente marcados como ponto de partida. | Alto quanto a custo e arquitetura; por isso os valores precisam de validação antes do compromisso. |

## 2. Ambiguidades e inconsistências identificadas pela análise

Questões que **não constavam** na lista de observações do documento e foram encontradas
durante a leitura crítica das entrevistas.

| ID | Achado | Trechos envolvidos | Por que é problema | Encaminhamento |
| --- | --- | --- | --- | --- |
| D-11 | **Inconsistência aparente** entre o desejo de se inscrever em vários workshops no mesmo dia e a afirmação de que workshops do mesmo horário ocorrem simultaneamente. | `[E-05]` x `[E-10]` | Lidas isoladamente, uma fala pede múltiplas inscrições e a outra as impede. Sem decisão, o time implementaria comportamentos opostos. | Interpretado como compatível: vários workshops no mesmo **dia** são permitidos; no mesmo **horário**, não (RN-10). Confirmar com organizadores. |
| D-12 | **Ambiguidade** em "confirmar os pagamentos antes de liberar *determinadas* inscrições". | `[E-13]` | Não se sabe quais inscrições exigem confirmação prévia. Há duas leituras: (a) todas as pagas, (b) apenas alguns eventos ou meios de pagamento. | Adotada a leitura (a): toda inscrição paga só se confirma com pagamento confirmado (RN-03). Perguntar se existe exceção, como cortesia ou faturamento corporativo. |
| D-13 | **Ambiguidade** em "acompanhar a quantidade de inscritos em tempo real". | `[E-09]` | "Inscritos" é impreciso: confirmados, aguardando pagamento e lista de espera são situações distintas, e somá-las produziria número enganoso para decisão. "Tempo real" também não tem latência definida. | Contagens exibidas separadamente (RN-20) e latência declarada de 5 segundos (RNF-11). Validar se o organizador quer também um total consolidado. |
| D-14 | **Alternativa não levantada**: transferência de inscrição para outra pessoa. | `[E-03]`, `[E-12]` | Quando o participante não pode ir e não tem direito a reembolso, transferir a inscrição costuma ser a saída desejada — e nada no documento a proíbe. | Fora do escopo desta versão. Sugerir aos organizadores como alternativa ao reembolso. |
| D-15 | **Lacuna de escopo**: não há papel de administrador nem definição de quem cria contas de organizador, financeiro e palestrante. | Tabela de stakeholders | O sistema tem quatro perfis privilegiados sem processo definido de concessão de acesso, o que impede especificar o controle de acesso de RNF-02. | Perfil de administrador assumido como responsável pela concessão. Confirmar processo e responsável. |
| D-16 | **Lacuna de escopo**: eventos com atividades de capacidade própria podem esgotar-se em nível de atividade e não de evento. | `[E-06]`, `[E-05]` | "Controlar o número de vagas" não esclarece se a capacidade é do evento, da atividade, ou de ambos — o que altera profundamente o controle de vagas e a lista de espera. | Assumida capacidade em ambos os níveis, com controle independente (RN-01). Alto impacto: confirmar com prioridade. |
| D-17 | **Ambiguidade** sobre inscrições em atividades após a inscrição no evento. | `[E-05]` | Não se sabe se o participante escolhe os workshops no ato da inscrição ou pode ajustá-los depois, o que muda o fluxo de UC-01 e a contagem de vagas. | **P-09**: escolha das atividades no ato da inscrição, com ajuste posterior permitido até o início da atividade, e encerramento das inscrições no início do evento ou da atividade (RN-10, RN-17). Confirmar. |
| D-18 | **Lacuna** de definição sobre pagamento por boleto e prazo de reserva. | `[E-11]`, `[O-06]` | Um boleto pode levar até 3 dias úteis para ser confirmado, o que é incompatível com uma reserva de 30 minutos. | Prazo de reserva diferenciado por meio de pagamento (RN-03, parametrizável). Confirmar se boleto será oferecido. |

## 3. Priorização das pendências

Ordem sugerida para a próxima reunião de validação, do maior para o menor risco de
retrabalho:

1. **D-16** — nível de controle das vagas (evento e/ou atividade). Afeta o modelo central.
2. **D-06 / D-18** — reserva de vaga durante o pagamento e prazos por meio de pagamento.
3. **D-05** — vínculo entre presença e certificado.
4. **D-04** — funcionamento da lista de espera.
5. **D-10** — requisitos não funcionais, especialmente metas de desempenho e disponibilidade.
6. **D-02 / D-03** — política de reembolso e cancelamento pela empresa.
7. **D-07 / D-11 / D-17** — tratamento de conflitos de horário e escolha de atividades.
8. **D-08 / D-12 / D-13 / D-15 / D-09 / D-01 / D-14** — demais esclarecimentos.
