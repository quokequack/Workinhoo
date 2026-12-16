# Diagramas UML

Esta pasta reúne os diagramas UML da especificação do Workinhoo, entregue na AV2 da disciplina Análise e Projeto de Sistemas de Informação (APSI). Os diagramas modelam o processo de orçamento, que concentra os casos de uso principais do sistema: UC25 (Solicitar orçamento), UC26 (Responder orçamento), UC27 (Aceitar orçamento) e UC29 (Recusar orçamento), detalhados na pasta de [casos de uso](../casos-de-uso/README.md).

| Diagrama | Categoria UML | O que representa |
|---|---|---|
| [Diagrama de atividades](./atividade/README.md) | Comportamental | O processo de contratação de serviço, da busca do prestador à avaliação mútua |
| [Diagramas de classes VCP](./vcp/README.md) | Estrutural | As classes de fronteira, de controle e de entidade que participam de cada caso de uso principal |
| [Diagramas de sequência](./sequencia/README.md) | Interação | A troca de mensagens entre os objetos de cada caso de uso, ordenada no tempo |
| [Diagramas de comunicação](./comunicacao/README.md) | Interação | As mesmas trocas de mensagens, organizadas pelos vínculos entre os objetos |

Os diagramas VCP, de sequência e de comunicação compõem a realização dos casos de uso principais: a VCP mostra quais classes participam de cada caso de uso, e os diagramas de interação mostram como os objetos dessas classes colaboram para executar o fluxo descrito. Os diagramas de sequência e de comunicação de um mesmo caso de uso são equivalentes, pois apresentam as mesmas mensagens sob duas perspectivas (BEZERRA, 2015).

## Como os diagramas foram construídos

Cada realização partiu da descrição do caso de uso (fluxo principal, fluxos alternativos, fluxos de exceção e regras de negócio) e foi conferida com o código da API (`workinhoo-api`) e do front-end (`workinhoo-front`), na branch `main` de 16/12/2026. Assim, os nomes de classes e operações correspondem aos do código.

Os diagramas VCP, de sequência e de comunicação foram escritos em Mermaid, linguagem textual que o GitHub e o site de documentação convertem em imagem. Com isso, a fonte dos diagramas fica versionada junto com o restante da documentação e pode ser revisada em pull requests. O diagrama de atividades foi produzido como imagem (SVG, PNG e arquivo editável do diagrams.net), pois exige partições (raias), que o Mermaid não oferece.

## Categorias de classes (BCE)

As classes participantes foram categorizadas segundo o modelo fronteira, controle e entidade (BCE, do inglês *boundary*, *control* e *entity*), adotado por Bezerra (2015) na modelagem de classes de análise e apresentado em aula (OLIVEIRA, 2026).

| Estereótipo | Categoria | Responsabilidade | Exemplos no Workinhoo |
|---|---|---|---|
| «boundary» | Fronteira | Comunicar o sistema com os atores: telas usadas pelas pessoas e interfaces com sistemas externos | `ModalSolicitarOrcamento` e `SolicitacaoView` (telas do Contratador), `NovaSolicitacaoOrcamentoMailable` (e-mail enviado pelo serviço de e-mail) |
| «control» | Controle | Coordenar a realização de um caso de uso: receber as requisições, validar os dados, aplicar as regras e acionar as entidades | `IntegracaoOrcamentoController`, `PrestadorOrcamentoPolicy`, `SolicitacaoObserver`, `NotificacoesService` |
| «entity» | Entidade | Manter as informações persistentes do domínio | `PrestadorOrcamento`, `Acordo`, `Notificacao`, `Usuario`, `Prestador` |

As interações respeitam as regras de comunicação entre essas categorias:

1. atores se comunicam apenas com objetos de fronteira;
2. objetos de fronteira se comunicam apenas com atores e com controladores;
3. objetos de entidade recebem mensagens apenas de controladores;
4. controladores se comunicam com fronteiras, com entidades e com outros controladores, mas não com atores.

A única exceção aparente é o evento de modelo do Eloquent: quando uma entidade `PrestadorOrcamento` é criada ou alterada, o framework aciona o observador `SolicitacaoObserver`. Nos diagramas, essa mensagem sai da entidade, mas é o framework que a dispara, e o observador é uma classe de controle.

### Correspondência com o código

No Workinhoo, um único controlador HTTP, `IntegracaoOrcamentoController`, recebe todas as requisições do processo de orçamento (rotas de `/api/orcamentos`). Ele valida a entrada com `$request->validate`, verifica a autorização na `PrestadorOrcamentoPolicy` por meio do `Gate` do Laravel e grava as entidades dentro de transações, com bloqueio da linha da solicitação. O envio de e-mails fica nos ouvintes de eventos (`Listeners`), e as notificações exibidas no sistema são criadas pelo `NotificacoesService`, acionado pelos observadores do Eloquent (`SolicitacaoObserver`, `AcordoObserver` e `AvaliacaoObserver`). Todas essas classes foram categorizadas como «control».

As telas do front-end (componentes Vue) e as mensagens de e-mail (`Mailables`) são as fronteiras com os atores, e os modelos Eloquent são as entidades. As classes de apoio que não pertencem a nenhuma das três categorias, como os eventos (`NovaSolicitacaoOrcamentoEvent` e `RespostaSolicitacaoOrcamentoEvent`) e o recurso de resposta `SolicitacaoCompletaResource`, aparecem como argumentos ou retornos das mensagens, e não como classes participantes.

A primeira versão do módulo, formada pelo `SolicitacaoOrcamentoController`, pelo `OrcamentoService` e pelas ações `CriaSolicitacao`, `RespondeSolicitacao`, `AceitaOrcamento`, `RecusaOrcamento` e `CriaAcordo`, continua no código, mas não está associada a nenhuma rota. Por isso, essas classes não aparecem nos diagramas.

## Convenções de notação

| Elemento | Convenção adotada |
|---|---|
| Objetos | Representados como instâncias anônimas, no formato `:Classe` |
| Mensagem síncrona | Seta contínua com ponta cheia; o emissor aguarda o término da operação |
| Mensagem assíncrona | Seta contínua com ponta aberta; usada para as saídas exibidas ao ator e para o envio de e-mails pela fila |
| Retorno | Seta tracejada; informa o valor devolvido ou a resposta HTTP |
| Nome das mensagens | Entre objetos do sistema, é o nome da operação no código. Entre ator e fronteira, descreve a ação na tela, como `informarDados` e `enviar` |
| Fragmentos combinados | `alt` para alternativas com condição de guarda, `break` para a desistência do ator (fluxo alternativo), `opt` para trechos opcionais e `critical` para a transação do banco de dados |
| Uso de interação (`ref`) | Nota que atravessa as linhas de vida com a palavra `ref`, usada para trechos detalhados em outra interação |

## Situação da implementação

A tabela resume o que existe no código para cada caso de uso principal (branch `main` da API e do front-end, conferidas em 16/12/2026).

| Caso de uso | API (`workinhoo-api`) | Telas (`workinhoo-front`) | Situação |
|---|---|---|---|
| UC25 | `POST /api/orcamentos/nova-solicitacao` (`IntegracaoOrcamentoController@criar`), com verificação da RN12 e da RN21 | `ModalSolicitarOrcamento`, aberto no perfil do Prestador (`PrestadorView`) | Implementado |
| UC26 | `GET /api/orcamentos?papel=prestador` e `POST /api/orcamentos/nova-resposta` (`@responder`), com verificação da RN05 e da RN13 | `SecaoSolicitacoesRecebidas` e `ModalResponderSolicitacao`, também disponível na `SolicitacaoView` | Implementado |
| UC27 | `POST /api/orcamentos/aceitar/{idSolicitacao}` e `GET /api/orcamentos/redirect/{idSolicitacao}`, com verificação da RN14, RN15 e RN19 | `SolicitacaoView` (aceite com confirmação e botão do WhatsApp) | Implementado. A mensagem enviada ao WhatsApp traz a descrição do serviço, mas não o valor do orçamento (RF26) |
| UC29 | `PUT /api/orcamentos/recusar/{idSolicitacao}`, com verificação da RN14 e da RN15 | `SolicitacaoView` (recusa com confirmação) | Implementado |

Além dos quatro casos de uso principais, o processo de orçamento conta com o cancelamento da solicitação pelo Contratador (`PUT /api/orcamentos/cancelar/{id}`), a finalização do serviço pelo Prestador (`POST /api/orcamentos/finalizar/{id}`), que gera o recibo, e a avaliação mútua (`POST /api/avaliacoes`).

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 5: Modelagem de classes de análise; Cap. 7: Modelagem de interações.

OLIVEIRA, Augusto Cesar Melo de. **Material de aula da disciplina Análise e Projeto de Sistemas de Informação**. Maceió: IFAL, 2026.
