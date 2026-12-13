# Diagrama de Pacotes

O diagrama de pacotes é um diagrama estrutural da UML que agrupa os elementos do sistema em pacotes e mostra as dependências entre eles. Uma dependência, representada por uma seta tracejada com ponta aberta, indica que os elementos do pacote de origem usam elementos do pacote de destino, de modo que uma mudança no destino pode exigir mudanças na origem (BEZERRA, 2015).

No Workinhoo, os pacotes correspondem às pastas do código: no front-end, às pastas de `src/`; na API, aos namespaces de `app/` e às demais pastas do projeto Laravel. As dependências foram extraídas das declarações `use` (PHP) e `import` (TypeScript) da branch `main` da API e da versão do front-end reorganizada nos PRs [#10](https://github.com/quokequack/workinhoo-front/pull/10) e [#11](https://github.com/quokequack/workinhoo-front/pull/11), em 13/12/2026, e das referências aos templates de e-mail feitas pelas classes do pacote `Mail`.

O modelo é apresentado em dois diagramas: a visão geral do sistema e o detalhamento do pacote `app` da API, onde está a maior parte das classes. Clique em um diagrama para abri-lo em tamanho original.

## Visão geral do sistema

[![Diagrama de pacotes do Workinhoo: pacotes do front-end e da API, com a dependência HTTP/JSON entre services e routes e as dependências para Vue.js, Axios e Laravel](./diagrama-de-pacotes.svg)](./diagrama-de-pacotes.svg)

O sistema é formado por dois pacotes principais, que correspondem aos submódulos do repositório. O front-end (`workinhoo-front`) depende da API (`workinhoo-api`) apenas por meio do pacote `services`, que concentra as chamadas HTTP; nenhuma tela acessa a API diretamente. Os pacotes externos com o estereótipo «framework» ou «biblioteca» representam as dependências de terceiros, descritas em [Padrão MVC e frameworks](./mvc-e-framework.md).

| Pacote | Conteúdo | Responsabilidade |
|---|---|---|
| `router` | `index.ts` | Define as rotas da SPA (Vue Router), carrega as telas sob demanda e protege as rotas que exigem sessão |
| `views` | 15 telas, como `PaginaInicialView`, `PrestadorView` e `InicioContratadorView` | Páginas da aplicação, compostas pelos componentes |
| `components` | 48 componentes, como `PerfilCabecalho` e `ModalSolicitarOrcamento` | Partes reutilizáveis das telas, incluindo os modais |
| `composables` | `useRecuperacaoSenha.ts` e `useRevelarAoRolar.ts` | Lógica reutilizável escrita com a Composition API do Vue |
| `stores` | `auth.ts` | Estado global com Pinia, como o usuário autenticado |
| `services` | `api.ts`, `autenticacao.ts`, `catalogo.ts` e `recuperacaoSenha.ts` | Comunicação com a API por meio do Axios |
| `types` | `prestador.ts`, `solicitacao.ts` e `usuario.ts` | Interfaces TypeScript dos dados exibidos nas telas |
| `mocks` | `inicioContratador.ts`, `inicioPrestador.ts` e `prestador.ts` | Dados fictícios das telas que ainda não consomem a API |
| `utils` | `estrelas.ts` | Funções auxiliares, como a escolha do ícone de estrela pela nota |
| `assets` | Imagens (WebP), ícones (SVG) e estilos | Recursos estáticos |
| `routes` | `api.php`, `auth.php` e `web.php` | Associação entre as rotas HTTP e os métodos dos controladores |
| `app` | 101 classes PHP | Código da aplicação, detalhado no próximo diagrama |
| `database` | Migrations, seeders e factories | Estrutura e carga inicial do banco de dados |
| `resources` | Templates Blade | Corpo dos e-mails enviados pelo sistema |
| `tests` | Testes de funcionalidade e de integração (Pest) | Verificação automatizada das rotas e das ações |

## Pacote app da API

[![Diagrama de pacotes do pacote app da API do Workinhoo, com o pacote Http contendo Controllers, Requests e Resources e as dependências entre Actions, Services, DTO, Models, Events, Listeners, Mail e os demais pacotes](./diagrama-de-pacotes-api.svg)](./diagrama-de-pacotes-api.svg)

| Pacote | Classes | Responsabilidade | Exemplos |
|---|---|---|---|
| `Http\Controllers` | 11 | Receber as requisições HTTP e devolver as respostas em JSON | `SolicitacaoOrcamentoController`, `PortfolioController`, `AuthController` |
| `Http\Requests` | 11 | Validar os dados de entrada antes da execução do controlador | `SolicitacaoOrcamentoRequest`, `RespostaOrcamentoRequest`, `LoginRequest` |
| `Http\Resources` | 5 | Converter modelos na representação JSON devolvida ao front-end | `PortfolioResource`, `UsuarioAutenticadoResource` |
| `Actions` | 24 | Executar uma operação de caso de uso por classe | `CriaSolicitacao`, `AceitaOrcamento`, `CriaPrestador` |
| `Services` | 4 | Coordenar operações compostas e integrações externas | `OrcamentoService`, `TokenService`, `IbgeClient` |
| `DTO` | 9 | Transportar dados entre as camadas | `SolicitacaoOrcamentoDTO`, `NovoPrestadorDTO` |
| `Models` | 14 | Representar as entidades persistentes (Eloquent) | `Usuario`, `Prestador`, `PrestadorOrcamento`, `Acordo` |
| `Events` | 4 | Representar fatos do domínio que geram notificações | `NovaSolicitacaoOrcamentoEvent` |
| `Listeners` | 4 | Reagir aos eventos e colocar os e-mails na fila | `NovaSolicitacaoOrcamentoListener` |
| `Mail` | 4 | Montar as mensagens de e-mail | `NovaSolicitacaoOrcamentoMailable` |
| `Policies` | 1 | Regras de autorização sobre os modelos | `PortfolioPolicy` |
| `Providers` | 2 | Registrar eventos, ouvintes e políticas na inicialização | `AppServiceProvider`, `EventServiceProvider` |
| `Exceptions` | 3 | Exceções da aplicação | `SolicitacaoNaoEncontradaException` |
| `Support` | 3 | Utilitários e objetos de valor | `UUID`, `Arquivo`, `GeraSlug` |
| `Console` | 2 | Comandos Artisan para a carga de cidades e bairros | `CargaCidades`, `CargaBairros` |

## Dependências entre os pacotes

| Pacote | Depende de | Exemplo da dependência |
|---|---|---|
| `services` (front) | `routes` (API) | `autenticacao.ts` e `catalogo.ts` usam a instância do Axios de `api.ts` para enviar as requisições HTTP com JSON |
| `routes` | `Http\Controllers` | `api.php` associa `POST /api/orcamentos/nova-solicitacao` a `SolicitacaoOrcamentoController@novaSolicitacao` |
| `Http\Controllers` | `Http\Requests`, `Http\Resources`, `Actions`, `Services`, `DTO`, `Events`, `Exceptions`, `Models` | `SolicitacaoOrcamentoController` recebe `SolicitacaoOrcamentoRequest`, monta o `SolicitacaoOrcamentoDTO` e chama `CriaSolicitacao` |
| `Http\Resources` | `Models` | `PortfolioResource` converte o modelo `Portfolio` |
| `Actions` | `DTO`, `Models`, `Services`, `Exceptions`, `Support` | `CriaSolicitacao` recebe o DTO e grava `PrestadorOrcamento` |
| `Services` | `Actions`, `Models`, `Exceptions` | `OrcamentoService` coordena `AceitaOrcamento` e `CriaAcordo` |
| `DTO` | `Http\Requests` | `SolicitacaoOrcamentoDTO::fromRequest` lê os dados validados do Form Request |
| `Listeners` | `Events`, `Mail` | `NovaSolicitacaoOrcamentoListener` trata o evento e cria o `NovaSolicitacaoOrcamentoMailable` |
| `Mail` | `resources` | O e-mail de nova solicitação usa o template `emails.nova_solicitacao_orcamento` |
| `Providers` | `Events`, `Listeners`, `Models`, `Policies` | `EventServiceProvider` associa os eventos aos ouvintes |
| `Policies` | `Models` | `PortfolioPolicy` autoriza operações sobre `Portfolio` |
| `Models` | `Support` | Os modelos geram o `uuid` com o objeto de valor `UUID` |
| `Console` | `Actions` | `CargaCidades` executa `ImportaCidades` |
| `database` | `Models`, `Support` | Seeders e factories criam registros dos modelos |

## Observações de projeto

- Há uma dependência cíclica entre os pacotes `Actions` e `Services`: `ImportaCidades` (Actions) usa o `IbgeClient` (Services), enquanto `OrcamentoService`, `TokenService` e `AlterarSenhaService` (Services) usam classes de Actions. Não há ciclo entre classes, mas mover o `IbgeClient`, que é um cliente de API externa, para um pacote próprio eliminaria o ciclo entre os pacotes.
- O pacote `DTO` depende de `Http\Requests` porque os métodos `fromRequest` recebem o Form Request. Isso acopla os DTOs à camada HTTP; a dependência inversa (o controlador entregar ao DTO apenas um array validado) tornaria os DTOs reutilizáveis em comandos de console e testes.
- No front-end, todas as chamadas à API passam pelo pacote `services`, o que centraliza a configuração do Axios (cookies de sessão e token CSRF) em um único ponto.
- Os pacotes do front-end não têm dependências cíclicas: o tipo do usuário autenticado fica em `types`, e não em `stores`, para que `services` não dependa de `stores`.

## Arquivos

| Arquivo | Finalidade |
|---|---|
| `diagrama-de-pacotes.svg` e `diagrama-de-pacotes.png` | Visão geral do sistema |
| `diagrama-de-pacotes-api.svg` e `diagrama-de-pacotes-api.png` | Detalhamento do pacote `app` da API |

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 3: Mecanismos gerais (seção 3.5, Pacotes); Cap. 11: Arquitetura do sistema.

OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML)**: version 2.5.1. Needham: OMG, 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1. Acesso em: 10 dez. 2026.
