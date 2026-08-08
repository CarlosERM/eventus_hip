# Requisitos Não Funcionais — Sistema de Gestão de Eventos (Eventus)

> **Observação importante sobre a origem deste artefato.** A observação `[O-09]` do
> [documento de elicitação](../elicitacao/documento-elicitacao.md) registra que *nenhum*
> requisito de segurança, desempenho, disponibilidade, acessibilidade ou privacidade foi
> levantado nas entrevistas. Portanto, **todos os requisitos abaixo são propostas da
> engenharia de requisitos**, construídas a partir do domínio do problema (venda de vagas
> limitadas, tratamento de pagamentos e dados pessoais) e da legislação aplicável. Eles
> precisam ser **validados e calibrados** com a Equipe de TI, a Equipe Financeira e a
> direção da Eventus antes de virarem compromisso contratual — em especial os valores
> numéricos, que são pontos de partida para negociação, não medições.

Cada requisito traz um **critério de verificação**, para que não reste requisito não
funcional sem forma de comprovação.

## 1. Segurança

| ID | Requisito | Critério de verificação |
| --- | --- | --- |
| RNF-01 | As senhas devem ser armazenadas com função de derivação de chave resistente a força bruta (Argon2id ou bcrypt com custo mínimo equivalente), nunca em texto claro ou com hash simples. | Inspeção de código e do banco: nenhuma senha legível; parâmetros de custo conforme política. |
| RNF-02 | O sistema deve aplicar controle de acesso por perfil, negando por padrão, de modo que participante, organizador, financeiro, palestrante e administrador acessem apenas as funções e os dados de sua competência. | Suíte de testes de autorização cobrindo, para cada endpoint, um caso autorizado e um negado. |
| RNF-03 | Todo tráfego deve ocorrer sobre TLS 1.2 ou superior, com redirecionamento automático de HTTP para HTTPS. | Varredura TLS sem protocolos ou cifras obsoletos. |
| RNF-04 | O sistema não deve armazenar dados completos de cartão de crédito; os pagamentos devem ser processados por provedor certificado PCI-DSS mediante tokenização. | Revisão de arquitetura e do esquema de dados: ausência de campos de PAN e CVV. |
| RNF-05 | As operações sensíveis (autenticação, inscrição, emissão de certificado) devem ter limitação de taxa por conta e por endereço de origem. | Teste de carga abusiva resulta em bloqueio temporário, sem indisponibilidade geral. |
| RNF-06 | O sistema deve manter trilha de auditoria imutável, com autor, data/hora e valores anterior e posterior, para confirmações manuais de pagamento, reembolsos, cancelamentos administrativos, alterações de capacidade e alterações de política de evento. | Amostragem de operações executadas em homologação e conferência dos registros correspondentes. |

## 2. Desempenho e concorrência

| ID | Requisito | Critério de verificação |
| --- | --- | --- |
| RNF-07 | O catálogo e a página de evento devem responder em até 2 segundos no percentil 95, sob carga de referência. | Teste de carga com o perfil de referência definido em RNF-08. |
| RNF-08 | O sistema deve suportar 1.000 usuários ativos simultâneos e 300 tentativas de inscrição por minuto no cenário de abertura de inscrições de um evento de grande porte, sem degradação além dos limites de RNF-07. | Teste de carga reproduzindo o pico de abertura. |
| RNF-09 | O controle de vagas deve ser transacional e resistente a acessos concorrentes, garantindo que o total de inscrições confirmadas somado às reservas ativas nunca exceda a capacidade, mesmo com múltiplas requisições disputando a última vaga. | Teste de concorrência com 200 requisições simultâneas para 1 vaga: exatamente 1 sucesso, 199 recusas tratadas, nenhum erro não tratado. |
| RNF-10 | A geração do certificado em PDF deve concluir em até 15 segundos; acima disso, deve ser processada de forma assíncrona com notificação ao participante. | Medição em massa de 500 emissões. |
| RNF-11 | Os indicadores do painel do organizador devem refletir alterações em até 5 segundos, atendendo à expectativa de acompanhamento "em tempo real" de `[E-09]`. | Cronometragem entre a confirmação de uma inscrição e sua exibição no painel. |

## 3. Disponibilidade e continuidade

| ID | Requisito | Critério de verificação |
| --- | --- | --- |
| RNF-12 | O sistema deve apresentar disponibilidade mensal mínima de 99,5%, excluídas janelas de manutenção programada, comunicadas com 48 horas de antecedência e realizadas fora dos períodos de abertura de inscrições. | Relatório de monitoramento externo mensal. |
| RNF-13 | Deve haver rotina diária de backup com objetivo de ponto de recuperação (RPO) de 24 horas e objetivo de tempo de recuperação (RTO) de 4 horas, com teste de restauração trimestral. | Registro do teste de restauração em ambiente isolado. |
| RNF-14 | A indisponibilidade do provedor de pagamentos não deve impedir a navegação, a consulta de inscrições, a emissão de certificados nem as inscrições em eventos gratuitos; o sistema deve informar a indisponibilidade e preservar a reserva do participante até o fim do prazo. | Teste com o provedor simulado fora do ar. |

## 4. Usabilidade e acessibilidade

| ID | Requisito | Critério de verificação |
| --- | --- | --- |
| RNF-15 | A interface deve ser responsiva e utilizável em telas a partir de 360 px de largura, sem rolagem horizontal nos fluxos de inscrição, cancelamento e emissão de certificado. | Teste manual nas resoluções de referência. |
| RNF-16 | As interfaces devem atender à WCAG 2.1 nível AA: contraste mínimo, navegação completa por teclado, rótulos associados a campos, mensagens de erro descritivas e compatibilidade com leitores de tela nos fluxos críticos. | Auditoria automatizada sem violações de nível A/AA nas telas críticas, complementada por teste manual com leitor de tela. |
| RNF-17 | O fluxo de inscrição em evento gratuito deve ser concluído em no máximo 3 passos após a autenticação. | Inspeção do protótipo e do fluxo implementado. |
| RNF-18 | Toda a interface, mensagens de erro, comprovantes e certificados devem estar em português do Brasil, com datas, horários e valores no formato local. | Revisão de conteúdo. |

## 5. Privacidade e proteção de dados (LGPD)

| ID | Requisito | Critério de verificação |
| --- | --- | --- |
| RNF-19 | O sistema deve aplicar minimização de dados na exposição a terceiros: palestrantes e demais perfis só acessam os campos estritamente necessários à sua atividade, conforme RN-13. | Revisão dos contratos de dados de cada tela e endpoint por perfil. |
| RNF-20 | O sistema deve registrar a aceitação dos termos de uso e da política de privacidade no momento da inscrição, com data/hora e versão do documento aceito, e coletar consentimento separado para comunicações não transacionais. | Verificação do registro gerado em uma inscrição de teste. |
| RNF-21 | O sistema deve atender às solicitações de acesso, correção, portabilidade e eliminação de dados pessoais em até 15 dias, preservando os registros exigidos por obrigação legal ou fiscal. | Execução de uma solicitação completa em homologação, com evidência do prazo. |
| RNF-22 | Dados pessoais de participantes devem ser anonimizados após 5 anos do encerramento do último evento em que participaram, mantendo-se apenas os dados agregados e os necessários à validação de certificados. | Execução da rotina de expurgo em base de teste. |

## 6. Manutenibilidade e evolução

| ID | Requisito | Critério de verificação |
| --- | --- | --- |
| RNF-23 | As políticas variáveis por evento (prazo de cancelamento, faixas de reembolso, duração da reserva de vaga, prazo de aceite da lista de espera, percentual mínimo de presença) devem ser parametrizáveis pela interface administrativa, sem necessidade de nova implantação. | Alteração de cada parâmetro em homologação com efeito imediato sobre novas inscrições. |
| RNF-24 | O sistema deve registrar logs estruturados e métricas das operações de inscrição, pagamento, expiração de reserva e envio de notificação, com alerta automático em caso de falha acima do limiar definido. | Simulação de falha gerando alerta no canal configurado. |
| RNF-25 | A integração com o provedor de pagamentos e com o serviço de envio de e-mail deve ser isolada por camada de abstração, permitindo a troca de provedor sem alteração das regras de negócio. | Revisão de arquitetura e existência de implementação alternativa de teste. |

## Conflitos entre requisitos não funcionais

Pontos de tensão que devem ser decididos explicitamente com os stakeholders:

| Conflito | Descrição | Encaminhamento sugerido |
| --- | --- | --- |
| RNF-09 x RNF-08 | O controle transacional estrito de vagas (zero overbooking) limita o paralelismo e tende a reduzir a vazão no pico de abertura. | Priorizar RNF-09: overbooking gera prejuízo reputacional e financeiro; absorver o pico com fila de entrada, informando posição ao usuário. |
| RNF-11 x RNF-07 | Atualização quase imediata do painel aumenta a carga de leitura no mesmo banco que atende o catálogo. | Servir o painel a partir de projeção de leitura atualizada por eventos, com latência declarada de 5 segundos. |
| RNF-22 x RF-39 | O expurgo de dados pessoais conflita com a validação pública e perene do certificado. | Manter registro mínimo do certificado (código, evento, carga horária e nome) com base legal própria, anonimizando os demais dados. |
