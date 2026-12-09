# Diagrama de Atividades: Processo de Contratação de Serviço

Artefato da issue [#78](https://github.com/quokequack/Workinhoo/issues/78), milestone APSI. Atende ao item 2 da AV2 (Especificação do Projeto do Sistema), que pede um diagrama de atividade de um processo importante do sistema.

![Diagrama de atividades do processo de contratação de serviço do Workinhoo](diagrama-atividade-contratacao-servico.png)

## Arquivos

| Arquivo | Finalidade |
|---|---|
| `diagrama-atividade-contratacao-servico.drawio` | Fonte editável, abre no diagrams.net (app.diagrams.net ou extensão do VS Code) |
| `diagrama-atividade-contratacao-servico.svg` | Versão vetorial, indicada para a wiki e para impressão |
| `diagrama-atividade-contratacao-servico.png` | Imagem em alta resolução (2320 x 3160 px), indicada para o documento da AV2 |

## Objetivo

O diagrama representa o processo de negócio central do Workinhoo: a contratação de um serviço por meio de orçamento, desde a busca do prestador até a avaliação mútua após a conclusão do serviço. Segundo Bezerra (2015), quando o diagrama de atividades é aplicado à modelagem do processo do negócio, ele permite compreender o comportamento do sistema no decorrer de diversos casos de uso e a forma como esses casos de uso se relacionam ao longo do tempo. Por reunir as funcionalidades que justificam a existência do produto (busca, orçamento, acordo, recibo e avaliação), esse foi o processo escolhido como o processo importante do sistema exigido na AV2.

## Descrição do processo

O processo está organizado em três partições (raias): **Contratador**, **Sistema Workinhoo** e **Prestador**. Os nomes das raias seguem os perfis de usuário definidos na página Escopo do Projeto da wiki.

O fluxo tem início quando o contratador busca prestadores por serviço e localização e consulta o perfil e o portfólio de um deles. Em seguida, ele solicita um orçamento, informando o serviço desejado, o local do atendimento, a descrição do trabalho e a faixa de horário. O sistema valida os dados da solicitação. Caso sejam inválidos, o fluxo retorna ao preenchimento da solicitação por meio de um nó de união. Caso sejam válidos, o sistema registra a solicitação e notifica o prestador por e-mail.

O prestador analisa a solicitação recebida e responde com o valor e as condições do serviço. O sistema valida a resposta, exigindo um valor maior que zero, e, se ela for inválida, devolve o fluxo ao prestador. Com a resposta válida, o sistema registra o orçamento e notifica o contratador por e-mail.

O contratador analisa o orçamento e decide. Se o orçamento for recusado, o sistema registra a recusa e o processo é encerrado. Se for aceito, o sistema registra o aceite, cria o acordo entre as partes e encaminha o resumo do orçamento ao WhatsApp do prestador. A negociação dos detalhes e o pagamento acontecem fora da plataforma, uma vez que o Workinhoo não realiza intermediação financeira.

Depois de executar o serviço, o prestador o marca como finalizado. O sistema então encerra o acordo e gera o recibo do serviço, cujo conteúdo (partes envolvidas, serviço, valor acordado e data de conclusão) está indicado em uma nota. Na sequência, uma barra de bifurcação divide o fluxo em duas atividades paralelas, nas quais o contratador avalia o prestador e o prestador avalia o contratador. A barra de junção sincroniza essas atividades, e o sistema registra as avaliações e atualiza o ranking Top 10 de prestadores por serviço, encerrando o processo.

## Elementos de notação utilizados

| Elemento UML | Representação | Uso no diagrama |
|---|---|---|
| Moldura (frame) | Retângulo com o rótulo `act` | Identifica a atividade "Processo de Contratação de Serviço" |
| Partição (raia) | Colunas com cabeçalho | Contratador, Sistema Workinhoo e Prestador |
| Nó inicial | Círculo preenchido | Início do processo, na raia do Contratador |
| Ação | Retângulo de cantos arredondados | 20 ações, nomeadas com verbo no infinitivo |
| Nó de decisão | Losango com uma entrada e saídas com condições de guarda | Validação da solicitação, validação da resposta e decisão sobre o orçamento |
| Nó de união (merge) | Losango com várias entradas e uma saída | Retornos para correção da solicitação e da resposta |
| Barras de bifurcação e de junção | Barras pretas | Avaliações realizadas em paralelo pelas duas partes |
| Nó final de atividade | Círculo com contorno e centro preenchido | Encerramento por recusa e encerramento normal |
| Nota | Retângulo com canto dobrado | Conteúdo do recibo |

As condições de guarda seguem a convenção apresentada em aula, com `[else]` no ramo complementar. Os retornos passam por nós de união porque, na UML 2, várias transições chegando diretamente a uma ação seriam interpretadas como uma junção implícita, o que exigiria a chegada de todas elas para a ação ser executada.

## Rastreabilidade

A tabela relaciona cada trecho do diagrama aos casos de uso candidatos (para alinhar com a issue #77) e ao que já existe no `workinhoo-api`.

| Trecho do diagrama | Caso de uso relacionado | Implementação atual | Situação |
|---|---|---|---|
| Buscar prestadores por serviço e localização | Buscar Prestadores | Modelo de localização descrito na wiki; ainda sem endpoint de busca | Planejado |
| Consultar perfil e portfólio do prestador | Visualizar Perfil do Prestador | `GET /api/prestadores/{prestador}/portfolios` (`PortfolioController@index`) e tela de detalhes no front | Parcial |
| Solicitar orçamento, validar, registrar e notificar o prestador | Solicitar Orçamento | `POST /api/orcamentos/nova-solicitacao` (`SolicitacaoOrcamentoRequest`, `CriaSolicitacao`, `NovaSolicitacaoOrcamentoEvent`) | Implementado |
| Responder com valor e condições, validar, registrar e notificar o contratador | Responder Solicitação de Orçamento | `POST /api/orcamentos/nova-resposta` (`RespostaOrcamentoRequest`, `RespondeSolicitacao`, `RespostaSolicitacaoOrcamentoEvent`) | Implementado |
| Analisar o orçamento, aceitar ou recusar, criar acordo e encaminhar ao WhatsApp | Aceitar ou Recusar Orçamento | `POST /api/orcamentos/aceitar/{id}` (`OrcamentoService`: `AceitaOrcamento` e `CriaAcordo` em transação), `PUT /api/orcamentos/recusar/{id}` e `GET /api/orcamentos/redirect/{id}` | Implementado (a mensagem enviada ao WhatsApp ainda é apenas uma saudação, e o escopo prevê o resumo do orçamento) |
| Marcar como finalizado, encerrar acordo e gerar recibo | Finalizar Serviço | Modelos `Acordo` (campo `finalizado`) e `Recibo` (`data_servico`) e `AcordoRequest`; ainda sem rota | Parcial |
| Avaliações em paralelo, registro e ranking | Avaliar Usuário | Telas `ModalAvaliarPrestador` e `TabAvaliacoes` no front; ainda sem suporte na API | Planejado |

## Uso no documento da AV2

Sugestão de legenda: **Figura X: Diagrama de atividades do processo de contratação de serviço do Workinhoo.** Fonte: elaborado pelos autores (2026).

O texto das seções "Objetivo" e "Descrição do processo" pode ser reaproveitado no documento. Se a equipe definir outro nome para o ator nos casos de uso (por exemplo, "Cliente" em vez de "Contratador"), basta renomear a raia no arquivo `.drawio` e exportar as imagens novamente.

## Como editar e exportar

1. Abra o arquivo `.drawio` em [app.diagrams.net](https://app.diagrams.net) (Arquivo > Abrir de > Dispositivo) ou pela extensão Draw.io Integration do VS Code.
2. Faça as alterações mantendo a notação descrita acima.
3. Exporte em Arquivo > Exportar como > PNG (zoom de 200% e fundo branco) e em Arquivo > Exportar como > SVG, substituindo os arquivos desta pasta com os mesmos nomes.
4. Faça o commit no padrão do Guia de Commits, por exemplo `docs: atualiza diagrama de atividade`, citando a issue no corpo da mensagem.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 10: Modelagem de atividades.

FOWLER, Martin. **UML essencial**: um breve guia para a linguagem-padrão de modelagem de objetos. 3. ed. Porto Alegre: Bookman, 2005.

GUEDES, Gilleanes T. A. **UML 2**: uma abordagem prática. 3. ed. São Paulo: Novatec, 2018.

WORKINHOO. **Escopo do projeto**. GitHub, 2026. Disponível em: https://github.com/quokequack/Workinhoo/wiki/Escopo-do-projeto.
