# Diagrama de Pacotes

O diagrama de pacotes é um diagrama estrutural da UML que agrupa os elementos do sistema em pacotes e mostra as dependências entre eles. Uma dependência, representada por uma seta tracejada com ponta aberta, indica que os elementos do pacote de origem usam elementos do pacote de destino, de modo que uma mudança no destino pode exigir mudanças na origem (BEZERRA, 2015).

No Workinhoo, os pacotes correspondem às pastas do código: no front-end, às pastas de `src/`; na API, aos namespaces de `app/` e às demais pastas do projeto Laravel. As dependências foram extraídas das declarações `use` (PHP) e `import` (TypeScript, incluindo as importações dinâmicas do roteador) da branch `main` da API e do front-end, em 16/12/2026, e das referências aos templates de e-mail feitas pelas classes do pacote `Mail`.

O modelo é apresentado em dois diagramas: a visão geral do sistema e o detalhamento do pacote `app` da API, onde está a maior parte das classes. Clique em um diagrama para abri-lo em tamanho original.

## Visão geral do sistema

[![Diagrama de pacotes do Workinhoo: pacotes do front-end e da API, com a dependência HTTP/JSON entre services e routes e as dependências para Vue.js, Axios, Leaflet e Laravel](./diagrama-de-pacotes.svg)](./diagrama-de-pacotes.svg)

O sistema é formado por dois pacotes principais, que correspondem aos submódulos do repositório. O front-end (`workinhoo-front`) depende da API (`workinhoo-api`) apenas por meio do pacote `services`, que concentra as chamadas HTTP; nenhuma tela acessa a API diretamente. Os pacotes externos com o estereótipo «framework» ou «biblioteca» representam as dependências de terceiros, descritas em [Padrão MVC e frameworks](./mvc-e-framework.md).

| Pacote | Conteúdo | Responsabilidade |
|---|---|---|
| `router` | `index.ts` | Define as rotas da SPA (Vue Router), carrega as telas sob demanda e protege as rotas que exigem sessão |
| `views` | 26 telas e abas, como `PaginaInicialView`, `BuscarView`, `PrestadorView`, `SolicitacaoView` e `PerfilPrestadorView` | Páginas da aplicação, compostas pelos componentes |
| `components` | 71 componentes em 14 pastas, como `ModalSolicitarOrcamento`, `SinoNotificacoes` e `GerenciarPortfolio` | Partes reutilizáveis das telas, incluindo os modais |
| `composables` | 6 arquivos, como `useAoAlterarDados.ts` e `useNavegacaoLogada.ts` | Lógica reutilizável escrita com a Composition API do Vue |
| `stores` | `auth.ts` e `avisos.ts` | Estado global com Pinia: usuário autenticado e avisos exibidos na tela |
| `services` | 10 arquivos, como `api.ts`, `solicitacoes.ts`, `prestadores.ts`, `perfil.ts` e `adaptadores.ts` | Comunicação com a API por meio do Axios e conversão das respostas para os tipos das telas |
| `types` | 6 arquivos, como `prestador.ts`, `solicitacao.ts` e `notificacao.ts` | Interfaces TypeScript dos dados exibidos nas telas |
| `utils` | 8 arquivos, como `formatos.ts`, `datas.ts` e `solicitacoes.ts` | Funções auxiliares de formatação, datas e status |
| `mocks` | `api/` (9 arquivos) | API simulada no navegador, carregada por `main.ts` apenas quando `VITE_API_SIMULADA=true` |
| `assets` | Imagens (WebP), ícones (SVG) e estilos | Recursos estáticos |
| `routes` | `api.php`, `auth.php` e `web.php` | Associação entre as rotas HTTP e os métodos dos controladores |
| `app` | 155 classes PHP | Código da aplicação, detalhado no próximo diagrama |
| `database` | Migrations, seeders e factories | Estrutura e carga inicial do banco de dados |
| `resources` | Templates Blade | Corpo dos e-mails enviados pelo sistema |
| `tests` | Testes de funcionalidade e de integração (Pest) | Verificação automatizada das rotas e das ações |

## Pacote app da API

[![Diagrama de pacotes do pacote app da API do Workinhoo, com o pacote Http contendo Controllers, Requests e Resources e as dependências entre Actions, Services, DTO, Enums, Models, Observers, Policies, Events, Listeners, Mail e os demais pacotes](./diagrama-de-pacotes-api.svg)](./diagrama-de-pacotes-api.svg)

| Pacote | Classes | Responsabilidade | Exemplos |
|---|---|---|---|
| `Http\Controllers` | 25 | Receber as requisições HTTP e devolver as respostas em JSON | `IntegracaoOrcamentoController`, `PrestadorController`, `PerfilController`, `AvaliacaoServicoController` |
| `Http\Requests` | 20 | Validar os dados de entrada antes da execução do controlador | `SignupRequest`, `BuscaPrestadorRequest`, `TornaPrestadorRequest` |
| `Http\Resources` | 13 | Converter modelos na representação JSON devolvida ao front-end | `SolicitacaoCompletaResource`, `PerfilPrestadorResource`, `ReciboResource` |
| `Actions` | 31 | Executar uma operação de caso de uso por classe | `BuscaPrestadores`, `CriaAvaliacao`, `TornaPrestador`, `GeraRecibo` |
| `Services` | 7 | Coordenar operações compostas e integrações externas | `NotificacoesService`, `ViaCepClient`, `GeocodificacaoClient`, `IbgeClient` |
| `DTO` | 11 | Transportar dados entre as camadas | `NovaAvaliacaoDTO`, `NovoPrestadorDTO`, `ReciboDTO` |
| `Enums` | 1 | Enumerações do domínio | `StatusSolicitacao` |
| `Models` | 19 | Representar as entidades persistentes (Eloquent) | `Usuario`, `Prestador`, `PrestadorOrcamento`, `Acordo`, `Avaliacao`, `Notificacao` |
| `Observers` | 3 | Reagir à criação e à alteração dos modelos e gerar notificações | `SolicitacaoObserver`, `AcordoObserver`, `AvaliacaoObserver` |
| `Policies` | 3 | Regras de autorização sobre os modelos | `PrestadorOrcamentoPolicy`, `AcordoPolicy`, `PortfolioPolicy` |
| `Events` | 4 | Representar fatos do domínio que geram e-mails | `NovaSolicitacaoOrcamentoEvent` |
| `Listeners` | 4 | Reagir aos eventos e colocar os e-mails na fila | `NovaSolicitacaoOrcamentoListener` |
| `Mail` | 4 | Montar as mensagens de e-mail | `NovaSolicitacaoOrcamentoMailable` |
| `Providers` | 2 | Registrar eventos, ouvintes, observadores e políticas na inicialização | `AppServiceProvider`, `EventServiceProvider` |
| `Exceptions` | 3 | Exceções da aplicação | `SolicitacaoNaoEncontradaException` |
| `Support` | 3 | Utilitários e objetos de valor | `UUID`, `Arquivo`, `GeraSlug` |
| `Console` | 2 | Comandos Artisan para a carga de cidades e bairros | `CargaCidades`, `CargaBairros` |

## Dependências entre os pacotes

| Pacote | Depende de | Exemplo da dependência |
|---|---|---|
| `services` (front) | `routes` (API) | `solicitacoes.ts` usa a instância do Axios de `api.ts` para enviar as requisições HTTP com JSON |
| `routes` | `Http\Controllers` | `api.php` associa `POST /api/orcamentos/nova-solicitacao` a `IntegracaoOrcamentoController@criar` |
| `Http\Controllers` | `Http\Requests`, `Http\Resources`, `Actions`, `Services`, `DTO`, `Events`, `Exceptions`, `Models` | `IntegracaoOrcamentoController` grava `PrestadorOrcamento`, dispara `NovaSolicitacaoOrcamentoEvent` e devolve `SolicitacaoCompletaResource` |
| `Http\Requests` e `Http\Resources` | `Enums`, `Models` | `SolicitacaoOrcamentoResource` usa `StatusSolicitacao` para exibir o status de cada solicitação |
| `Actions` | `DTO`, `Enums`, `Models`, `Services`, `Exceptions`, `Support` | `CriaAvaliacao` recebe o `NovaAvaliacaoDTO`, grava `Avaliacao` e guarda as mídias com o `Arquivo` |
| `Services` | `Actions`, `Models`, `Exceptions` | `NotificacoesService` grava `Notificacao`; `TokenService` usa ações de `Auth` |
| `Observers` | `Models`, `Services` | `SolicitacaoObserver` chama o `NotificacoesService` quando uma `PrestadorOrcamento` é criada ou alterada |
| `Policies` | `Models` | `PrestadorOrcamentoPolicy` autoriza operações sobre `PrestadorOrcamento` |
| `DTO` | `Http\Requests` | `SolicitacaoOrcamentoDTO::fromRequest` lê os dados validados do Form Request |
| `Enums` | `Models` | `StatusSolicitacao::daSolicitacao` recebe uma `PrestadorOrcamento` |
| `Listeners` | `Events`, `Mail` | `NovaSolicitacaoOrcamentoListener` trata o evento e cria o `NovaSolicitacaoOrcamentoMailable` |
| `Mail` | `resources` | O e-mail de nova solicitação usa o template `emails.nova_solicitacao_orcamento` |
| `Providers` | `Events`, `Listeners`, `Models`, `Observers`, `Policies` | `AppServiceProvider` registra os observadores dos modelos e a `PortfolioPolicy`; as demais políticas são encontradas pelo Laravel pela convenção de nomes |
| `Models` | `Support` | Os modelos geram o `uuid` com o objeto de valor `UUID` |
| `Console` | `Actions` | `CargaCidades` executa `ImportaCidades` |
| `database` | `Models`, `Support` | Seeders e factories criam registros dos modelos |

## Observações de projeto

- Há uma dependência cíclica entre os pacotes `Actions` e `Services`: `ImportaCidades` e `ResolveLocalizacaoBusca` (Actions) usam os clientes de APIs externas `IbgeClient`, `ViaCepClient` e `GeocodificacaoClient` (Services), enquanto `TokenService` e `AlterarSenhaService` (Services) usam classes de Actions. Não há ciclo entre classes, mas mover os clientes de APIs externas para um pacote próprio eliminaria o ciclo entre os pacotes.
- O pacote `DTO` depende de `Http\Requests` porque os métodos `fromRequest` recebem o Form Request. Isso acopla os DTOs à camada HTTP; a dependência inversa (o controlador entregar ao DTO apenas um array validado) tornaria os DTOs reutilizáveis em comandos de console e testes.
- O `IntegracaoOrcamentoController` concentra o processo de orçamento e valida a entrada no próprio método, sem `FormRequest`. Ainda existem no pacote a primeira versão do módulo (`SolicitacaoOrcamentoController`, `OrcamentoService` e as ações de orçamento), sem rotas associadas, que podem ser removidas em uma limpeza do código.
- No front-end, todas as chamadas à API passam pelo pacote `services`, o que centraliza a configuração do Axios (cookies de sessão e token CSRF) em um único ponto.
- Os pacotes do front-end não têm dependências cíclicas: o tipo do usuário autenticado fica em `types`, e não em `stores`, para que `services` não dependa de `stores`.

## Arquivos

| Arquivo | Finalidade |
|---|---|
| `diagrama-de-pacotes.svg` e `diagrama-de-pacotes.png` | Visão geral do sistema |
| `diagrama-de-pacotes-api.svg` e `diagrama-de-pacotes-api.png` | Detalhamento do pacote `app` da API |

Os diagramas foram gerados com o Graphviz a partir das dependências extraídas do código. As fontes editáveis são `diagrama-de-pacotes.dot` e `diagrama-de-pacotes-api.dot`; para atualizar as imagens, edite a fonte e execute `dot -Tsvg arquivo.dot -o arquivo.svg`.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 3: Mecanismos gerais (seção 3.5, Pacotes); Cap. 11: Arquitetura do sistema.

OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML)**: version 2.5.1. Needham: OMG, 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1. Acesso em: 10 dez. 2026.
