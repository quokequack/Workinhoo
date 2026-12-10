# Padrão MVC e Frameworks

O Workinhoo é construído com dois frameworks: o **Laravel**, na API, e o **Vue.js**, no front-end. O Laravel organiza a aplicação segundo o padrão MVC (Model-View-Controller), e o Vue.js organiza a interface em componentes. Esta página descreve os frameworks e as bibliotecas utilizados, mostra como o padrão MVC aparece no código e o relaciona às categorias de classes usadas na modelagem (BCE).

## Frameworks e bibliotecas

As versões abaixo são as declaradas no `composer.json` da API e no `package.json` do front-end; entre parênteses, a versão instalada quando ela consta do arquivo de bloqueio ou da imagem Docker.

| Camada | Tecnologia | Versão | Uso no Workinhoo |
|---|---|---|---|
| API | Laravel | ^13.0 (13.8.0) | Framework MVC: rotas, controladores, validação, ORM Eloquent, eventos, filas e e-mails |
| API | PHP | ^8.3 (8.4 na imagem Docker) | Linguagem da API |
| API | Laravel Sanctum | ^4.0 | Autenticação da SPA por sessão, com cookie HTTP-only e proteção CSRF |
| API | Scramble | ^0.13 | Documentação OpenAPI gerada a partir das rotas, disponível em `/docs/api` no ambiente local |
| API | Pest | ^4.4 | Testes automatizados |
| API | PostgreSQL | 16 | Banco de dados relacional |
| Front-end | Vue.js | ^3.5 | Framework de interface baseado em componentes reativos |
| Front-end | Vue Router | ^5.0 | Navegação entre as telas da SPA |
| Front-end | Pinia | ^3.0 | Gerenciamento do estado global, como o usuário autenticado |
| Front-end | Axios | ^1.16 | Cliente HTTP usado para chamar a API |
| Front-end | Leaflet | ^1.9 | Mapa em que o prestador marca a sua localização de referência durante o cadastro |
| Front-end | TypeScript e Vite | ~5.9 e ^7.3 | Tipagem estática e ferramenta de build |

## O padrão MVC

O padrão MVC divide a aplicação em três responsabilidades (BEZERRA, 2015):

- **Model (modelo):** os dados e as regras de negócio;
- **View (visão):** a apresentação dos dados ao usuário;
- **Controller (controlador):** o tratamento das ações do usuário, que aciona o modelo e devolve o resultado para a visão.

No Workinhoo, essas responsabilidades estão distribuídas entre as duas aplicações. A API não gera as telas: ela devolve dados em JSON, e as telas são montadas pelo front-end. Por isso, a camada de visão do sistema é a SPA em Vue.js, enquanto o modelo e o controlador ficam na API.

```mermaid
flowchart LR
    U(["Contratador ou Prestador"])
    subgraph V["View"]
        SPA["SPA Vue.js<br/>views e components"]
        JSON["Representação JSON<br/>Http/Resources e respostas"]
        MAIL["Templates Blade<br/>dos e-mails"]
    end
    subgraph C["Controller"]
        ROT["routes/api.php"]
        CTRL["Http/Controllers"]
        REQ["Http/Requests<br/>(validação)"]
    end
    subgraph M["Model"]
        ACT["Actions e Services<br/>(regras de negócio)"]
        MOD["Models<br/>(Eloquent)"]
    end
    DB[("PostgreSQL")]
    U -->|"ação na tela"| SPA
    SPA -->|"requisição HTTP"| ROT
    ROT --> CTRL
    CTRL --> REQ
    CTRL --> ACT
    ACT --> MOD
    MOD --> DB
    CTRL --> JSON
    JSON -->|"resposta HTTP"| SPA
    ACT -.->|"eventos e filas"| MAIL
```

| Camada MVC | Onde está no código | Responsabilidade no Workinhoo |
|---|---|---|
| Model | `app/Models` (Eloquent), `app/Actions` e `app/Services` | Os modelos mapeiam as tabelas e os relacionamentos; as ações e os serviços aplicam as regras de negócio, como criar o acordo na mesma transação do aceite |
| View | `workinhoo-front/src/views` e `src/components`; na API, `app/Http/Resources` e `resources/views/emails` | As telas exibem os dados e capturam as ações do usuário; na API, a visão é a representação JSON das respostas e o corpo dos e-mails |
| Controller | `routes/api.php`, `app/Http/Controllers` e `app/Http/Requests` | As rotas direcionam cada requisição a um método de controlador; os Form Requests validam a entrada; o controlador aciona as ações e devolve a resposta |

### O padrão no código

O fluxo do aceite de um orçamento (UC27) ilustra as três camadas. A rota associa a URL ao método do controlador:

```php title="workinhoo-api/routes/api.php"
Route::prefix('orcamentos')->group(function () {
    Route::controller(SolicitacaoOrcamentoController::class)->group(function () {
        Route::post('/nova-solicitacao', 'novaSolicitacao');
        Route::post('/nova-resposta', 'novaResposta');
        Route::post('/aceitar/{idSolicitacao}', 'aceitaOrcamento');
        Route::put('/recusar/{idSolicitacao}', 'recusaOrcamento');
        Route::get('/redirect/{idSolicitacao}', 'redirecionaWhatsapp');
    });
});
```

O controlador não contém regras de negócio: ele delega a operação ao serviço e devolve a resposta em JSON.

```php title="workinhoo-api/app/Http/Controllers/Orcamento/SolicitacaoOrcamentoController.php"
public function aceitaOrcamento(int $idSolicitacao): JsonResponse
{
    try {
        $this->service->aceitaOrcamento($idSolicitacao);

        return $this->sucesso('Acordo criado!');
    } catch (\Exception $e) {
        Log::error($e->getMessage());

        return response()->json($e->getMessage(), Response::HTTP_INTERNAL_SERVER_ERROR);
    }
}
```

A regra de negócio fica no modelo, no sentido amplo do MVC: o serviço localiza o orçamento e executa, na mesma transação, as ações que o marcam como aceito e criam o acordo (RN06).

```php title="workinhoo-api/app/Services/OrcamentoService.php"
public function aceitaOrcamento(int $idSolicitacao): Acordo
{
    $solicitacao = PrestadorOrcamento::porId($idSolicitacao);

    if (! $solicitacao) {
        throw SolicitacaoNaoEncontradaException::exception();
    }

    return DB::transaction(function () use ($solicitacao) {
        $this->aceitaOrcamentoAction->executa($solicitacao);

        return $this->criaAcordoAction->executa($solicitacao);
    });
}
```

### MVC e as categorias BCE

O MVC e as categorias fronteira, controle e entidade (BCE), usadas nos [diagramas VCP](../diagramas/vcp/README.md), separam responsabilidades de forma parecida, mas não são equivalentes. O MVC organiza a implementação da interação com o usuário, enquanto o BCE organiza as classes que realizam cada caso de uso. A principal diferença está nas classes de controle: no BCE, o controle inclui a lógica do caso de uso, que no MVC pertence ao modelo.

| Elemento do código | Camada MVC | Categoria BCE |
|---|---|---|
| Telas e componentes Vue | View | «boundary» |
| Mailables e templates de e-mail | View | «boundary» (fronteira com o serviço de e-mail) |
| Controladores e Form Requests | Controller | «control» |
| Actions, Services e Listeners | Model (regras de negócio) | «control» |
| Models Eloquent | Model | «entity» |

## Organização do front-end

O Vue.js organiza a interface em componentes de arquivo único (`.vue`), que reúnem o template da tela, o estado reativo e a lógica, escrita com a Composition API (`<script setup>`). As telas (`views`) são compostas por componentes (`components`); o Vue Router carrega cada tela sob demanda e bloqueia as rotas que exigem sessão; o Pinia guarda o usuário autenticado (`stores/auth.ts`); e o pacote `services` concentra as chamadas à API feitas com o Axios. Assim, a separação entre apresentação, estado e acesso a dados também existe no front-end, embora o Vue não siga o MVC de forma estrita.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 11: Arquitetura do sistema (seção 11.1.3, O padrão MVC e sua relação com a arquitetura lógica).

LARAVEL. **Laravel 13.x documentation**. 2026. Disponível em: https://laravel.com/docs/13.x. Acesso em: 10 dez. 2026.

VUE.JS. **Vue.js guide**. 2026. Disponível em: https://vuejs.org/guide/introduction.html. Acesso em: 10 dez. 2026.
