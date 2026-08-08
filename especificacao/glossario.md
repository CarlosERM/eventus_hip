# Glossário

Vários problemas encontrados na análise não vinham de informação faltante, mas de **palavras
usadas com sentidos diferentes** por stakeholders diferentes. "Inscrito" significa coisas
distintas para o organizador e para o financeiro; "vaga" pode ser reservada ou consolidada;
"presença" não foi definida em nenhum momento. Este glossário fixa o vocabulário adotado nos
demais artefatos.

## Termos do domínio

**Evento** — Iniciativa organizada pela Eventus (congresso, workshop ou evento corporativo)
com data, local, capacidade e política de inscrição próprias. É a unidade de publicação no
catálogo.

**Atividade** — Item da programação de um evento (workshop, palestra, mesa-redonda) com
horário de início e fim, carga horária, palestrantes e, quando aplicável, capacidade própria.
Ver D-16 sobre o controle de capacidade em dois níveis.

**Capacidade** — Número máximo de participantes admitidos em um evento ou atividade. Fixada
pelo organizador e não redutível abaixo do total de inscrições confirmadas (RN-16).

**Vaga** — Unidade da capacidade. Uma vaga pode estar **disponível**, **reservada** (em nome de
quem está pagando), **bloqueada** (oferecida a alguém da lista de espera) ou **ocupada** (por
inscrição confirmada). A distinção existe porque a soma de reservadas, bloqueadas e ocupadas
é o que não pode exceder a capacidade (RN-01).

**Inscrição** — Vínculo entre um participante e um evento, e, quando houver, com as atividades
escolhidas. Possui ciclo de vida próprio, definido na
[máquina de estados](maquina-de-estados-inscricao.md).

**Inscrito** — Termo evitado nos artefatos por ser ambíguo. Onde apareceu na elicitação
(`[E-09]`), foi desdobrado em três contagens distintas, jamais somadas (RN-20):

- **Inscrição confirmada** — vaga consolidada, com pagamento quitado ou evento gratuito.
- **Reserva aguardando pagamento** — vaga temporariamente reservada, que pode expirar.
- **Participante em lista de espera** — sem vaga garantida.

**Reserva** — Bloqueio temporário de uma vaga em nome de um participante durante o pagamento,
com prazo definido (RN-03). Expirada, a vaga é liberada (RN-04).

**Lista de espera** — Fila ordenada por entrada, formada quando a capacidade está esgotada.
Não é inscrição e não garante vaga (RN-08).

**Convite** — Oferta formal de vaga liberada ao primeiro participante da lista de espera, com
prazo de aceite. Enquanto vigora, a vaga fica bloqueada para os demais.

**Comprovante de inscrição** — Documento com identificador único, emitido imediatamente após a
confirmação, que atesta a inscrição. Não se confunde com certificado.

**Certificado** — Documento emitido após o encerramento do evento, atestando a participação
efetiva e a carga horária cumprida, com código único de validação (RN-11, RN-15).

**Presença** — Registro, feito pela organização, de que o participante compareceu a uma
atividade. Não é sinônimo de inscrição: é condição adicional para o certificado (RN-12).

**Carga horária inscrita** — Soma das horas das atividades em que o participante está inscrito;
base do cálculo do percentual mínimo de presença.

**Carga horária cumprida** — Soma das horas das atividades com presença registrada; é o valor
declarado no certificado.

**Conflito de horário** — Sobreposição, ainda que parcial, entre os intervalos de duas
atividades. Atividades **contíguas** (uma termina no instante em que a outra começa) não
constituem conflito (RN-10).

**Atividades simultâneas** — Atividades que ocorrem no mesmo intervalo de horário e são,
portanto, mutuamente exclusivas para um mesmo participante. Interpretação adotada para
`[E-10]`; ver D-11.

**Política de cancelamento** — Configuração do evento que define se o participante pode
cancelar por conta própria e até quando (RN-05).

**Política de reembolso** — Configuração do evento que define o percentual devolvido conforme
a antecedência do cancelamento, ou a inexistência de devolução (RN-06).

**Evento não reembolsável** — Evento cuja política não prevê devolução de valores em
cancelamento por iniciativa do participante. Não afasta o reembolso integral quando o
cancelamento é da Eventus (RN-07).

**Quitada** — Situação da inscrição cujo pagamento foi confirmado e não estornado nem
reembolsado. Condição para a emissão do certificado (RN-11).

**Baixa manual** — Confirmação de pagamento registrada por integrante da equipe financeira, sem
retorno automático do provedor. Exige justificativa e fica em trilha de auditoria (RF-28,
RNF-06).

**Estorno** — Devolução do valor pago por iniciativa do provedor ou por contestação, distinta do
reembolso solicitado pelo participante. Invalida certificado já emitido (RN-15).

## Perfis de usuário

**Participante** — Pessoa que se inscreve em eventos, acompanha suas inscrições, cancela quando
permitido e emite certificados.

**Organizador** — Responsável por criar eventos e atividades, definir capacidade e políticas,
acompanhar inscrições e registrar presença.

**Equipe financeira** — Responsável por confirmar pagamentos, dar baixas manuais e analisar
reembolsos.

**Palestrante** — Responsável por atividades do evento, com acesso restrito à sua programação e
aos dados mínimos dos inscritos em suas atividades (RN-13, RN-14).

**Administrador** — Perfil responsável pela concessão de acessos aos demais perfis
privilegiados. Não constava na elicitação; ver D-15.

**Validador externo** — Terceiro (empregador, instituição) que verifica a autenticidade de um
certificado pelo seu código. Não possui conta no sistema.

## Termos de sistema

**Agendador** — Componente que executa rotinas por tempo: expiração de reservas, expiração de
convites da lista de espera e avisos de prazo. Aparece como ator secundário em UC-01 e UC-02.

**Provedor de pagamentos** — Serviço externo certificado que processa as cobranças. O sistema
não armazena dados completos de cartão (RNF-04).

**Notificação transacional** — Comunicação decorrente de um fato da inscrição (confirmação,
expiração, cancelamento, reembolso, certificado). Obrigatória, não desativável pelo
participante (RN-19).

**Comunicação de divulgação** — Mensagem promocional, sujeita a consentimento específico e
desativável (RNF-20).

## Convenções de identificadores

| Prefixo | Significado | Onde |
| --- | --- | --- |
| E-nn | Trecho de entrevista | [documento de elicitação](../elicitacao/documento-elicitacao.md) |
| O-nn | Observação do documento de elicitação | idem |
| RF-nn | Requisito funcional | [requisitos-funcionais.md](../analise/requisitos-funcionais.md) |
| RNF-nn | Requisito não funcional | [requisitos-nao-funcionais.md](../analise/requisitos-nao-funcionais.md) |
| RN-nn | Regra de negócio | [regras-de-negocio.md](../analise/regras-de-negocio.md) |
| D-nn | Dúvida, ambiguidade ou lacuna | [duvidas-e-lacunas.md](../analise/duvidas-e-lacunas.md) |
| P-nn | Premissa adotada | idem |
| US-nn / UST-nn | História de usuário / história técnica | [historias-de-usuario.md](historias-de-usuario.md) |
| CA-nn | Critério de aceitação | [criterios-de-aceitacao.md](criterios-de-aceitacao.md) |
| UC-nn | Caso de uso | [casos-de-uso.md](casos-de-uso.md) |
