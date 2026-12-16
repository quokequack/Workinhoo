# Classes e Interfaces

Esta página apresenta as classes e as interfaces que estruturam o Workinhoo. Na API, as classes da aplicação estendem classes do Laravel e implementam contratos (interfaces) do framework e do pacote `tymon/jwt-auth`; a aplicação não declara interfaces próprias, e as dependências entre as suas classes são resolvidas pelo contêiner de serviços do Laravel, que injeta as instâncias pelos construtores. No front-end, as interfaces TypeScript definem o formato dos dados manipulados pelas telas.

Os diagramas foram construídos a partir do código da branch `main` da API e do front-end, em 16/12/2026. A organização das classes em pacotes está no [diagrama de pacotes](./diagrama-de-pacotes.md).

## Hierarquias e contratos da API

O diagrama mostra, à esquerda, as interfaces; no centro, as classes do framework (estereótipo «Laravel») e a classe base `Controller` da aplicação; à direita, exemplos de classes do Workinhoo que as especializam. A seta contínua com triângulo vazado representa a generalização (herança), e a seta tracejada com triângulo vazado, a realização de uma interface.

```mermaid
classDiagram
    direction RL
    class ValidatesWhenResolved {
        <<interface>>
        +validateResolved() void
    }
    class Responsable {
        <<interface>>
        +toResponse(request) Response
    }
    class MailableContract {
        <<interface>>
        +send(mailer)
        +queue(queue)
        +to(address)
    }
    class AuthenticatableContract {
        <<interface>>
        +getAuthIdentifier() mixed
        +getAuthPassword() string
    }
    class JWTSubject {
        <<interface>>
        +getJWTIdentifier() mixed
        +getJWTCustomClaims() array
    }
    class Arrayable {
        <<interface>>
        +toArray() array
    }
    class Jsonable {
        <<interface>>
        +toJson(options) string
    }
    class FormRequest {
        <<Laravel>>
        +validated(key) mixed
    }
    class JsonResource {
        <<Laravel>>
        +toArray(request) array
    }
    class Mailable {
        <<Laravel>>
        +envelope() Envelope
        +content() Content
    }
    class Model {
        <<Laravel>>
        +save() bool
        +update(attributes) bool
    }
    class User {
        <<Laravel>>
    }
    class Controller {
        <<abstract>>
        +sucesso(data) JsonResponse
        +criado(registro) JsonResponse
        +semConteudo(data) JsonResponse
        +erro(data) JsonResponse
    }
    FormRequest ..|> ValidatesWhenResolved
    JsonResource ..|> Responsable
    Mailable ..|> MailableContract
    Model ..|> Arrayable
    Model ..|> Jsonable
    User --|> Model
    User ..|> AuthenticatableContract
    ReciboController --|> Controller
    PortfolioController --|> Controller
    SignupRequest --|> FormRequest
    BuscaPrestadorRequest --|> FormRequest
    SolicitacaoCompletaResource --|> JsonResource
    PerfilPrestadorResource --|> JsonResource
    NovaSolicitacaoOrcamentoMailable --|> Mailable
    RespostaSolicitacaoOrcamentoMailable --|> Mailable
    PrestadorOrcamento --|> Model
    Acordo --|> Model
    Notificacao --|> Model
    Usuario --|> User
    Usuario ..|> JWTSubject
```

| Interface | Origem | Métodos exigidos | Quem a realiza no Workinhoo |
|---|---|---|---|
| `ValidatesWhenResolved` | `Illuminate\Contracts\Validation` | `validateResolved()` | Todos os Form Requests, por herança de `FormRequest`. O Laravel valida a requisição ao injetá-la no controlador |
| `Responsable` | `Illuminate\Contracts\Support` | `toResponse($request)` | Todos os API Resources, por herança de `JsonResource`. Um resource pode ser devolvido diretamente pelo controlador |
| `Mailable` (`MailableContract`) | `Illuminate\Contracts\Mail` | `send()`, `queue()`, `to()`, entre outros | Os quatro e-mails do sistema, por herança da classe `Mailable` |
| `Authenticatable` (`AuthenticatableContract`) | `Illuminate\Contracts\Auth` | `getAuthIdentifier()`, `getAuthPassword()`, entre outros | `Usuario`, por herança de `Illuminate\Foundation\Auth\User`. É o que permite ao Sanctum autenticar o usuário por sessão |
| `JWTSubject` | `Tymon\JWTAuth\Contracts` | `getJWTIdentifier()` e `getJWTCustomClaims()` | `Usuario`, diretamente. O pacote `tymon/jwt-auth` está instalado e configurado, mas nenhum guard de autenticação o utiliza; a autenticação em uso é a do Sanctum |
| `Arrayable` e `Jsonable` | `Illuminate\Contracts\Support` | `toArray()` e `toJson()` | Todos os modelos, por herança de `Model`. Permitem devolver modelos como JSON |

Os nomes `MailableContract` e `AuthenticatableContract` são os apelidos usados pelo próprio Laravel para diferenciar as interfaces das classes de mesmo nome.

## Classes do módulo de orçamento

O módulo de orçamento implementa os casos de uso principais (UC25, UC26, UC27 e UC29) e também o cancelamento, a finalização do serviço e o recibo. O primeiro diagrama mostra o controlador, a política de acesso, o observador, o serviço de notificações e as entidades. As associações com navegabilidade indicam as dependências injetadas pelo construtor, e as dependências tracejadas indicam o uso de uma classe dentro de um método.

```mermaid
classDiagram
    direction TB
    class IntegracaoOrcamentoController {
        +index(request) AnonymousResourceCollection
        +show(solicitacao) SolicitacaoCompletaResource
        +criar(request) JsonResponse
        +responder(request) SolicitacaoCompletaResource
        +aceitar(idSolicitacao) SolicitacaoCompletaResource
        +recusar(idSolicitacao) SolicitacaoCompletaResource
        +cancelar(idSolicitacao) SolicitacaoCompletaResource
        +finalizar(idSolicitacao) SolicitacaoCompletaResource
        +whatsapp(request, idSolicitacao) Response
        +anexo(solicitacao, indice) Response
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        +responder(usuario, solicitacao) bool
        +decidir(usuario, solicitacao) bool
        +view(usuario, solicitacao) bool
    }
    class SolicitacaoObserver {
        -notificacoes: NotificacoesService
        +created(solicitacao) void
        +updated(solicitacao) void
    }
    class AcordoObserver {
        -notificacoes: NotificacoesService
        +updated(acordo) void
    }
    class NotificacoesService {
        +novaSolicitacao(solicitacao) void
        +solicitacaoAlterada(solicitacao) void
        +servicoConcluido(solicitacao) void
        +avaliacaoRecebida(avaliacao) void
        -enviar(usuarioId, solicitacaoId, tipo, titulo, texto) void
    }
    class StatusSolicitacao {
        <<enumeration>>
        AguardandoResposta
        Respondida
        Aceita
        Recusada
        Concluida
        Cancelada
        +daSolicitacao(solicitacao)$ StatusSolicitacao
    }
    class PrestadorOrcamento {
        descricao: string
        servico: string
        cidade: string
        bairro: string
        horarios: array
        anexos: array
        valor: decimal
        observacao_prestador: string
        aceito: bool
        respondido_em: datetime
        decidido_em: datetime
        cancelado_em: datetime
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +acordo() Acordo
        +porId(id)$ PrestadorOrcamento
    }
    class Acordo {
        finalizado: bool
        +orcamento() PrestadorOrcamento
        +recibo() Recibo
    }
    class Recibo {
        data_servico: date
        +acordo() Acordo
    }
    class Notificacao {
        tipo: string
        titulo: string
        texto: string
        lida_em: datetime
    }
    IntegracaoOrcamentoController ..> PrestadorOrcamentoPolicy : Gate
    IntegracaoOrcamentoController ..> PrestadorOrcamento
    IntegracaoOrcamentoController ..> Acordo : «create»
    IntegracaoOrcamentoController ..> Recibo : «create»
    SolicitacaoObserver --> NotificacoesService
    AcordoObserver --> NotificacoesService
    SolicitacaoObserver ..> PrestadorOrcamento : observa
    AcordoObserver ..> Acordo : observa
    NotificacoesService ..> Notificacao : «create»
    StatusSolicitacao ..> PrestadorOrcamento
    Acordo "0..1" --> "1" PrestadorOrcamento : orcamento
    Recibo "0..1" --> "1" Acordo : acordo
```

O segundo diagrama mostra as classes de apoio do módulo: o recurso que converte a solicitação em JSON, os eventos disparados pelo controlador, os ouvintes que tratam os eventos e os e-mails criados pelos ouvintes.

```mermaid
classDiagram
    direction LR
    class IntegracaoOrcamentoController
    class SolicitacaoCompletaResource {
        +toArray(request) array
    }
    class NovaSolicitacaoOrcamentoEvent {
        +email: string
        +nomeProvedor: string
        +broadcastOn() array
    }
    class RespostaSolicitacaoOrcamentoEvent {
        +email: string
        +nome: string
        +prestador: string
        +broadcastOn() array
    }
    class NovaSolicitacaoOrcamentoListener {
        +handle(evento) void
    }
    class RespostaSolicitacaoOrcamentoListener {
        +handle(evento) void
    }
    class NovaSolicitacaoOrcamentoMailable {
        +email: string
        +nome: string
        +envelope() Envelope
        +content() Content
    }
    class RespostaSolicitacaoOrcamentoMailable {
        +email: string
        +nome: string
        +prestador: string
        +envelope() Envelope
        +content() Content
    }
    IntegracaoOrcamentoController ..> SolicitacaoCompletaResource : «create»
    IntegracaoOrcamentoController ..> NovaSolicitacaoOrcamentoEvent : dispara
    IntegracaoOrcamentoController ..> RespostaSolicitacaoOrcamentoEvent : dispara
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoEvent : trata
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoEvent : trata
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoMailable : «create»
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoMailable : «create»
```

A primeira versão do módulo (`SolicitacaoOrcamentoController`, `OrcamentoService`, `SolicitacaoOrcamentoDTO`, `RespostaOrcamentoDTO` e as ações `CriaSolicitacao`, `RespondeSolicitacao`, `AceitaOrcamento`, `RecusaOrcamento` e `CriaAcordo`) continua no código, mas não está associada a nenhuma rota e por isso não aparece nos diagramas.

## Inventário das classes da API

| Pacote | Superclasse ou contrato | Classes |
|---|---|---|
| `Http\Controllers` | `Controller` (da aplicação) | 9 classes: `AuthController`, `SignupController`, `AlterarSenhaController`, `RecuperacaoSenhaController`, `VerificacaoEmailController`, `PortfolioController`, `AvaliacaoController`, `ReciboController` e `SolicitacaoOrcamentoController` |
| `Http\Controllers` | Nenhuma | 15 classes, como `IntegracaoOrcamentoController`, `PrestadorController`, `PerfilController`, `AvaliacaoServicoController`, `NotificacaoController` e `TornaPrestadorController` |
| `Http\Requests` | `FormRequest` | 20 classes, como `SignupRequest`, `LoginRequest`, `BuscaPrestadorRequest`, `TornaPrestadorRequest` e `StoreAvaliacaoRequest` |
| `Http\Resources` | `JsonResource` | 13 classes, como `SolicitacaoCompletaResource`, `PerfilPrestadorResource`, `ResumoPrestadorResource`, `ReciboResource` e `NotificacaoResource` |
| `Models` | `Model` | 18 modelos, como `Prestador`, `PrestadorOrcamento`, `Acordo`, `Recibo`, `Avaliacao`, `AvaliacaoEstatistica`, `CategoriaServico` e `Notificacao` |
| `Models` | `User` e `JWTSubject` | `Usuario` |
| `Mail` | `Mailable` | `NovaSolicitacaoOrcamentoMailable`, `RespostaSolicitacaoOrcamentoMailable`, `RecuperarSenhaMailable`, `VerificarEmailMailable` |
| `Enums` | `enum` (PHP) | `StatusSolicitacao` |
| `Exceptions` | `Exception` (PHP) | `SolicitacaoNaoEncontradaException`, `TokenInvalidoException`, `UsuarioNaoEncontradoException` |
| `Console` | `Command` | `CargaCidades`, `CargaBairros` |
| `Providers` | `ServiceProvider` | `AppServiceProvider`, `EventServiceProvider` |
| `Actions`, `Services`, `DTO`, `Events`, `Listeners`, `Observers`, `Policies` e `Support` | Nenhuma (classes simples) | 66 classes, como `BuscaPrestadores`, `CriaAvaliacao`, `NotificacoesService`, `NovaAvaliacaoDTO`, `SolicitacaoObserver`, `PrestadorOrcamentoPolicy` e `UUID` |

## Interfaces TypeScript do front-end

No front-end, as interfaces TypeScript da pasta `src/types` descrevem os dados exibidos nas telas, já convertidos pelos adaptadores de `services/adaptadores.ts`. O diagrama mostra as interfaces do perfil do prestador (`prestador.ts`), da solicitação de orçamento (`solicitacao.ts`) e do usuário autenticado (`usuario.ts`). A composição indica que as especialidades, os itens de portfólio e as avaliações fazem parte do objeto `Prestador`, e que as partes e a resposta fazem parte da `Solicitacao`.

```mermaid
classDiagram
    direction LR
    class Prestador {
        <<interface>>
        id: number
        usuarioUuid: string
        nome: string
        nota: number
        totalAvaliacoes: number
        bio: string
        area: AreaAtendida
        especialidades: Especialidade[]
        portfolio: PortfolioItem[]
        avaliacoes: Avaliacao[]
        precosReferencia: PrecosReferencia
        formasPagamento: string[]
        extras: ServicoOferecido[]
        servicosConcluidos: number
    }
    class AreaAtendida {
        <<interface>>
        cidade: string
        estado: string
        atendeCidadeToda: boolean
        bairros: string[]
    }
    class Especialidade {
        <<interface>>
        id: number
        nome: string
        precoBase: number
        servicos: ServicoOferecido[]
    }
    class ServicoOferecido {
        <<interface>>
        nome: string
        preco: number
    }
    class PortfolioItem {
        <<interface>>
        id: number | string
        tipoMidia: imagem | video
        imagemUrl: string
        titulo: string
        descricao: string
    }
    class Avaliacao {
        <<interface>>
        id: number
        nota: number
        texto: string
        autor: string
        tags: string[]
    }
    class PrecosReferencia {
        <<interface>>
        hora: number
        diaria: number
        quinzena: number
        mes: number
    }
    class Solicitacao {
        <<interface>>
        id: number
        papel: PapelSolicitacao
        status: StatusSolicitacao
        especialidade: string
        descricao: string
        horarios: string[]
        anexos: string[]
        contratador: ParteSolicitacao
        prestador: PrestadorSolicitacao
        resposta: RespostaOrcamento
        reciboId: number
    }
    class ParteSolicitacao {
        <<interface>>
        uuid: string
        nome: string
        contato: string
    }
    class PrestadorSolicitacao {
        <<interface>>
        id: number
        profissao: string
    }
    class RespostaOrcamento {
        <<interface>>
        valor: number
        observacao: string
        respondidaEm: string
    }
    class AuthUser {
        <<interface>>
        uuid: string
        nome: string
        email: string
        is_prestador: boolean
        email_verificado: boolean
        prestador_id: number
    }
    Prestador "1" *-- "1" AreaAtendida : area
    Prestador "1" *-- "*" Especialidade : especialidades
    Especialidade "1" *-- "*" ServicoOferecido : servicos
    Prestador "1" *-- "*" PortfolioItem : portfolio
    Prestador "1" *-- "*" Avaliacao : avaliacoes
    Prestador "1" *-- "1" PrecosReferencia : precosReferencia
    Solicitacao "1" *-- "1" ParteSolicitacao : contratador
    Solicitacao "1" *-- "1" PrestadorSolicitacao : prestador
    Solicitacao "1" *-- "0..1" RespostaOrcamento : resposta
    PrestadorSolicitacao --|> ParteSolicitacao
```

Os tipos `StatusSolicitacao` (`aguardando`, `respondida`, `aceita`, `recusada`, `concluida` e `cancelada`) e `PapelSolicitacao` (`contratador` e `prestador`) são uniões de textos. As demais interfaces da pasta descrevem o resumo do prestador nas listas (`PrestadorResumo`), o recibo (`Recibo`), as notificações (`notificacao.ts`) e os catálogos de cidades, bairros e categorias (`catalogo.ts`).

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 8: Modelagem de classes de projeto.

LARAVEL. **Laravel 13.x documentation**. 2026. Disponível em: https://laravel.com/docs/13.x. Acesso em: 10 dez. 2026.
