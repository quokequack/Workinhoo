# Classes e Interfaces

Esta página apresenta as classes e as interfaces que estruturam o Workinhoo. Na API, as classes da aplicação estendem classes do Laravel e implementam contratos (interfaces) do framework e do pacote `tymon/jwt-auth`; a aplicação não declara interfaces próprias, e as dependências entre as suas classes são resolvidas pelo contêiner de serviços do Laravel, que injeta as instâncias pelos construtores. No front-end, as interfaces TypeScript definem o formato dos dados manipulados pelas telas.

Os diagramas foram construídos a partir do código da branch `main` da API e da versão do front-end reorganizada nos PRs [#10](https://github.com/quokequack/workinhoo-front/pull/10) e [#11](https://github.com/quokequack/workinhoo-front/pull/11), em 13/12/2026. A organização das classes em pacotes está no [diagrama de pacotes](./diagrama-de-pacotes.md).

## Hierarquias e contratos da API

O diagrama mostra, à esquerda, as interfaces; no centro, as classes do framework (estereótipo «Laravel») e a classe abstrata `Controller` da aplicação; à direita, exemplos de classes do Workinhoo que as especializam. A seta contínua com triângulo vazado representa a generalização (herança), e a seta tracejada com triângulo vazado, a realização de uma interface.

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
    SolicitacaoOrcamentoController --|> Controller
    PortfolioController --|> Controller
    SolicitacaoOrcamentoRequest --|> FormRequest
    RespostaOrcamentoRequest --|> FormRequest
    PortfolioResource --|> JsonResource
    NovaSolicitacaoOrcamentoMailable --|> Mailable
    RespostaSolicitacaoOrcamentoMailable --|> Mailable
    PrestadorOrcamento --|> Model
    Acordo --|> Model
    Prestador --|> Model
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

O módulo de orçamento implementa os casos de uso principais (UC25, UC26, UC27 e UC29). O primeiro diagrama mostra o controlador, o serviço, as ações e as entidades. As associações com navegabilidade indicam as dependências injetadas pelo construtor, e as dependências tracejadas indicam o uso de uma classe dentro de um método.

```mermaid
classDiagram
    direction TB
    class SolicitacaoOrcamentoController {
        -criaSolicitacao: CriaSolicitacao
        -respondeSolicitacao: RespondeSolicitacao
        -service: OrcamentoService
        -exibeAcordosPorUsuario: ExibeAcordosPorUsuario
        +novaSolicitacao(request) JsonResponse
        +novaResposta(request) JsonResponse
        +aceitaOrcamento(idSolicitacao) JsonResponse
        +recusaOrcamento(idSolicitacao) JsonResponse
        +acordosPorUsuario(idUsuario) JsonResponse
        +redirecionaWhatsapp(idSolicitacao) RedirectResponse
    }
    class OrcamentoService {
        -criaAcordoAction: CriaAcordo
        -aceitaOrcamentoAction: AceitaOrcamento
        -recusaOrcamentoAction: RecusaOrcamento
        +aceitaOrcamento(idSolicitacao) Acordo
        +recusaOrcamento(idSolicitacao) PrestadorOrcamento
        +redirecionaWhatsapp(idSolicitacao) string
        -formatoInternacionalCelular(celular) string
    }
    class CriaSolicitacao {
        +executa(dto) PrestadorOrcamento
    }
    class RespondeSolicitacao {
        +executa(dto) PrestadorOrcamento
    }
    class ExibeAcordosPorUsuario {
        +executa(idUsuario) Collection
    }
    class AceitaOrcamento {
        +executa(solicitacao) PrestadorOrcamento
    }
    class RecusaOrcamento {
        +executa(solicitacao) PrestadorOrcamento
    }
    class CriaAcordo {
        +executa(solicitacao) Acordo
    }
    class PrestadorOrcamento {
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
    }
    class Acordo {
        finalizado: bool
        +orcamento() PrestadorOrcamento
    }
    class Recibo {
        data_servico: date
        +acordo() Acordo
    }
    SolicitacaoOrcamentoController --> CriaSolicitacao
    SolicitacaoOrcamentoController --> RespondeSolicitacao
    SolicitacaoOrcamentoController --> ExibeAcordosPorUsuario
    SolicitacaoOrcamentoController --> OrcamentoService
    OrcamentoService --> AceitaOrcamento
    OrcamentoService --> RecusaOrcamento
    OrcamentoService --> CriaAcordo
    CriaSolicitacao ..> PrestadorOrcamento : «create»
    RespondeSolicitacao ..> PrestadorOrcamento
    ExibeAcordosPorUsuario ..> PrestadorOrcamento
    AceitaOrcamento ..> PrestadorOrcamento
    RecusaOrcamento ..> PrestadorOrcamento
    CriaAcordo ..> Acordo : «create»
    Acordo "0..1" --> "1" PrestadorOrcamento : orcamento
    Recibo "0..1" --> "1" Acordo : acordo
```

O segundo diagrama mostra as classes de apoio do módulo: os DTOs, criados a partir das requisições validadas; os eventos, disparados pelo controlador; os ouvintes, que tratam os eventos; e os e-mails, criados pelos ouvintes.

```mermaid
classDiagram
    direction LR
    class SolicitacaoOrcamentoController
    class SolicitacaoOrcamentoDTO {
        -solicitante_id: int
        -prestador_id: int
        -especialidade_id: int
        -descricao: string
        -valor: float
        -observacao_prestador: string
        -aceito: bool
        +fromRequest(request)$ SolicitacaoOrcamentoDTO
        +toArray() array
    }
    class RespostaOrcamentoDTO {
        +solicitacao_id: int
        -valor: float
        -observacao_prestador: string
        +fromRequest(request)$ RespostaOrcamentoDTO
        +toArray() array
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
    SolicitacaoOrcamentoController ..> SolicitacaoOrcamentoDTO : «create»
    SolicitacaoOrcamentoController ..> RespostaOrcamentoDTO : «create»
    SolicitacaoOrcamentoController ..> NovaSolicitacaoOrcamentoEvent : dispara
    SolicitacaoOrcamentoController ..> RespostaSolicitacaoOrcamentoEvent : dispara
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoEvent : trata
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoEvent : trata
    NovaSolicitacaoOrcamentoListener ..> NovaSolicitacaoOrcamentoMailable : «create»
    RespostaSolicitacaoOrcamentoListener ..> RespostaSolicitacaoOrcamentoMailable : «create»
```

## Inventário das classes da API

| Pacote | Superclasse ou contrato | Classes |
|---|---|---|
| `Http\Controllers` | `Controller` (abstrata, da aplicação) | `SolicitacaoOrcamentoController`, `PortfolioController`, `SignupController`, `AuthController`, `AlterarSenhaController`, `RecuperacaoSenhaController`, `VerificacaoEmailController` |
| `Http\Controllers` | Nenhuma | `BairroController`, `CidadeController`, `EspecialidadeController` |
| `Http\Requests` | `FormRequest` | 11 classes, como `SolicitacaoOrcamentoRequest`, `RespostaOrcamentoRequest`, `AcordoRequest`, `LoginRequest` e `SignupRequest` |
| `Http\Resources` | `JsonResource` | `PortfolioResource`, `UsuarioAutenticadoResource`, `ListaBairroResource`, `ListaCidadeResource`, `ListaEspecialidadeResource` |
| `Models` | `Model` | 13 modelos, como `Prestador`, `PrestadorOrcamento`, `Acordo`, `Recibo`, `Especialidade`, `Bairro` e `Cidade` |
| `Models` | `User` e `JWTSubject` | `Usuario` |
| `Mail` | `Mailable` | `NovaSolicitacaoOrcamentoMailable`, `RespostaSolicitacaoOrcamentoMailable`, `RecuperarSenhaMailable`, `VerificarEmailMailable` |
| `Exceptions` | `Exception` (PHP) | `SolicitacaoNaoEncontradaException`, `TokenInvalidoException`, `UsuarioNaoEncontradoException` |
| `Console` | `Command` | `CargaCidades`, `CargaBairros` |
| `Providers` | `ServiceProvider` | `AppServiceProvider`, `EventServiceProvider` |
| `Actions`, `Services`, `DTO`, `Events`, `Listeners`, `Policies` e `Support` | Nenhuma (classes simples) | 49 classes, como `CriaSolicitacao`, `OrcamentoService`, `SolicitacaoOrcamentoDTO`, `NovaSolicitacaoOrcamentoListener` e `UUID` |

## Interfaces TypeScript do front-end

No front-end, as interfaces TypeScript do arquivo `src/types/prestador.ts` descrevem os dados de um prestador exibidos no perfil, e a interface `AuthUser`, em `src/types/usuario.ts`, descreve o usuário autenticado devolvido por `GET /api/auth/me`. A composição indica que as especialidades, os itens de portfólio e as avaliações fazem parte do objeto `Prestador`.

```mermaid
classDiagram
    direction LR
    class Prestador {
        <<interface>>
        id: number
        nome: string
        roles: string[]
        nota: number
        totalAvaliacoes: number
        instagram: string
        fotoPerfil: string
        bio: string
        area: AreaAtendida
        especialidades: Especialidade[]
        portfolio: PortfolioItem[]
        avaliacoes: Avaliacao[]
    }
    class AreaAtendida {
        <<interface>>
        cidade: string
        estado: string
        bairros: string[]
    }
    class Especialidade {
        <<interface>>
        id: number
        nome: string
        servicos: string[]
        precoBase: number
    }
    class PortfolioItem {
        <<interface>>
        id: number | string
        imagemUrl: string
        alt: string
        titulo: string
        descricao: string
        data: string
        categorias: string[]
    }
    class Avaliacao {
        <<interface>>
        id: number
        nota: number
        texto: string
        autor: string
        avatarUrl: string
        data: string
    }
    class BarraRating {
        <<interface>>
        nota: number
        count: number
        percentual: number
    }
    class AuthUser {
        <<interface>>
        uuid: string
        nome: string
        email: string
        is_prestador: boolean
    }
    Prestador "1" *-- "1" AreaAtendida : area
    Prestador "1" *-- "*" Especialidade : especialidades
    Prestador "1" *-- "*" PortfolioItem : portfolio
    Prestador "1" *-- "*" Avaliacao : avaliacoes
```

A interface `BarraRating` descreve cada barra do resumo de notas da aba de avaliações. A interface `Solicitacao`, em `src/types/solicitacao.ts` (PR [#10](https://github.com/quokequack/workinhoo-front/pull/10)), descreve cada item da lista de solicitações recebidas pelo Prestador.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 8: Modelagem de classes de projeto.

LARAVEL. **Laravel 13.x documentation**. 2026. Disponível em: https://laravel.com/docs/13.x. Acesso em: 10 dez. 2026.
