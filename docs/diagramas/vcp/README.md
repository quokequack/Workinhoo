# Diagramas de Classes VCP

A Visão de Classes Participantes (VCP) de um caso de uso é o diagrama de classes que reúne as classes de fronteira, de controle e de entidade envolvidas na realização desse caso de uso, com as associações que permitem a troca de mensagens entre os seus objetos (BEZERRA, 2015). Esta página apresenta a VCP dos quatro casos de uso principais do Workinhoo.

As operações exibidas são as que aparecem nos [diagramas de sequência](../sequencia/README.md) e nos [diagramas de comunicação](../comunicacao/README.md), com os nomes usados no código. As associações entre entidades trazem a multiplicidade definida pelas chaves estrangeiras do banco de dados. As categorias BCE e as regras de comunicação entre elas estão descritas na [página de diagramas UML](../README.md).

Nos quatro casos de uso, as requisições chegam ao mesmo controlador, `IntegracaoOrcamentoController`, que valida os dados, consulta a política de acesso `PrestadorOrcamentoPolicy` e grava as entidades. As notificações exibidas no sistema são criadas pelo `SolicitacaoObserver`, que o Eloquent aciona sempre que uma solicitação é criada ou alterada, por meio do `NotificacoesService`.

## UC25: Solicitar orçamento

O Contratador preenche a solicitação no `ModalSolicitarOrcamento`, aberto a partir do perfil do Prestador. O controlador valida a requisição, confere se a especialidade é oferecida pelo Prestador (RN12) e se ele pode ser contratado (RN21), registra a solicitação e dispara o evento de nova solicitação. O evento é tratado pelo `NovaSolicitacaoOrcamentoListener`, que coloca na fila o e-mail destinado ao Prestador, e o observador da solicitação cria a notificação no sistema.

```mermaid
classDiagram
    direction TB
    class ModalSolicitarOrcamento {
        <<boundary>>
        especialidadeSelecionada: string
        servicoSelecionado: string
        bairroSelecionado: string
        descricao: string
        horarios: string[]
        arquivos: File[]
        +enviar() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +criar(request) SolicitacaoCompletaResource
    }
    class NovaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
    }
    class SolicitacaoObserver {
        <<control>>
        +created(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +novaSolicitacao(solicitacao) void
    }
    class NovaSolicitacaoOrcamentoMailable {
        <<boundary>>
        +email: string
        +nome: string
        +envelope() Envelope
        +content() Content
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        servico: string
        cidade: string
        bairro: string
        horarios: array
        anexos: array
        valor: decimal
        aceito: bool
    }
    class Prestador {
        <<entity>>
        descricao: string
        atende_cidade_toda: bool
        +especialidades() Especialidade[]
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
        contato: string
        excluido_em: datetime
    }
    class Especialidade {
        <<entity>>
        nome: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
        lida_em: datetime
    }
    ModalSolicitarOrcamento -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- Prestador
    IntegracaoOrcamentoController -- PrestadorOrcamento
    IntegracaoOrcamentoController -- NovaSolicitacaoOrcamentoListener
    NovaSolicitacaoOrcamentoListener -- NovaSolicitacaoOrcamentoMailable
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    PrestadorOrcamento "*" -- "1" Especialidade : serviço
    Prestador "0..1" -- "1" Usuario : perfil de
    Prestador "*" -- "*" Especialidade : oferece
    Notificacao "*" -- "1" Usuario : destinatário
    Notificacao "*" -- "0..1" PrestadorOrcamento : referente a
```

Leitura do diagrama:

- a solicitação (`PrestadorOrcamento`) pertence a um único solicitante (`Usuario`), é destinada a um único `Prestador` e se refere a uma única `Especialidade`, que o prestador deve oferecer (RN12);
- o controlador consulta o `Prestador` para conferir as especialidades oferecidas e se a conta do seu usuário não foi excluída;
- a associação entre `PrestadorOrcamento` e `SolicitacaoObserver` representa o evento de modelo do Eloquent: ao gravar a solicitação, o framework aciona o observador, que pede ao `NotificacoesService` a criação da `Notificacao` para o Prestador;
- `NovaSolicitacaoOrcamentoMailable` é uma fronteira porque representa a comunicação com um ator externo, o serviço de e-mail.

## UC26: Responder orçamento

O Prestador encontra a solicitação na seção de solicitações recebidas da sua tela inicial (`SecaoSolicitacoesRecebidas`) ou na tela de detalhes da solicitação, e informa o valor e as observações no `ModalResponderSolicitacao`. O controlador valida a resposta (RN05), confere na política de acesso se quem responde é o Prestador destinatário (RN13) e se a solicitação ainda está aberta, e grava o valor. O e-mail para o Contratador é montado em `RespostaSolicitacaoOrcamentoMailable`.

```mermaid
classDiagram
    direction TB
    class SecaoSolicitacoesRecebidas {
        <<boundary>>
        solicitacoes: Solicitacao[]
        +abrirResposta(solicitacao) void
    }
    class ModalResponderSolicitacao {
        <<boundary>>
        valor: number
        observacoes: string
        +enviar() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +index(request) SolicitacaoCompletaResource[]
        +responder(request) SolicitacaoCompletaResource
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        <<control>>
        +responder(usuario, solicitacao) bool
    }
    class RespostaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
    }
    class SolicitacaoObserver {
        <<control>>
        +updated(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +solicitacaoAlterada(solicitacao) void
    }
    class RespostaSolicitacaoOrcamentoMailable {
        <<boundary>>
        +email: string
        +nome: string
        +prestador: string
        +envelope() Envelope
        +content() Content
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        respondido_em: datetime
        aceito: bool
        cancelado_em: datetime
        +solicitante() Usuario
        +usuarioPrestador() Usuario
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
    }
    SecaoSolicitacoesRecebidas -- IntegracaoOrcamentoController
    SecaoSolicitacoesRecebidas -- ModalResponderSolicitacao
    ModalResponderSolicitacao -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- PrestadorOrcamentoPolicy
    IntegracaoOrcamentoController -- PrestadorOrcamento
    IntegracaoOrcamentoController -- RespostaSolicitacaoOrcamentoListener
    RespostaSolicitacaoOrcamentoListener -- RespostaSolicitacaoOrcamentoMailable
    PrestadorOrcamentoPolicy -- PrestadorOrcamento
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
    Notificacao "*" -- "1" Usuario : destinatário
```

Leitura do diagrama:

- a lista de solicitações recebidas vem da operação `index`, chamada com o filtro `papel=prestador`, e o modal de resposta é aberto a partir dela; o mesmo modal também é usado na tela de detalhes da solicitação;
- a `PrestadorOrcamentoPolicy` decide, pela operação `responder`, se o usuário autenticado é o Prestador destinatário (RN13); o controlador a aciona por meio do `Gate` do Laravel;
- as operações privadas `alterar` e `exigeAberta` executam a gravação em transação, com bloqueio da linha, e recusam solicitações canceladas ou já decididas.

## UC27: Aceitar orçamento

O Contratador aceita o orçamento na tela de detalhes da solicitação (`SolicitacaoView`), depois de confirmar a ação. O controlador confere na política de acesso se quem decide é o Contratador que fez a solicitação (RN14) e se o orçamento foi respondido e ainda não tem decisão (RN15). Na mesma transação, marca o orçamento como aceito e cria o acordo (RN06 e RN16). Com o contato liberado (RN19), o Contratador pode abrir a conversa com o Prestador no WhatsApp, o que corresponde à UC28, incluída por este caso de uso.

```mermaid
classDiagram
    direction TB
    class SolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        acaoPendente: Acao
        +carregar() void
        +executar() void
        +abrirWhatsapp() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +show(solicitacao) SolicitacaoCompletaResource
        +aceitar(idSolicitacao) SolicitacaoCompletaResource
        +whatsapp(request, idSolicitacao) JsonResponse
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        <<control>>
        +decidir(usuario, solicitacao) bool
        +view(usuario, solicitacao) bool
    }
    class SolicitacaoObserver {
        <<control>>
        +updated(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +solicitacaoAlterada(solicitacao) void
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        decidido_em: datetime
        cancelado_em: datetime
        +acordo() Acordo
        +usuarioPrestador() Usuario
    }
    class Acordo {
        <<entity>>
        finalizado: bool
        +orcamento() PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
        contato: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
    }
    SolicitacaoView -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- PrestadorOrcamentoPolicy
    IntegracaoOrcamentoController -- PrestadorOrcamento
    IntegracaoOrcamentoController -- Acordo
    PrestadorOrcamentoPolicy -- PrestadorOrcamento
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "1" -- "0..1" Acordo : origina
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
    Notificacao "*" -- "1" Usuario : destinatário
```

Leitura do diagrama:

- cada orçamento aceito origina no máximo um `Acordo`, criado como não finalizado (RN16); o controlador usa `firstOrCreate`, de modo que um segundo aceite não cria outro acordo;
- a operação `whatsapp` só devolve o endereço da conversa depois do aceite (RN19); o número vem do campo `contato` do `Usuario` vinculado ao `Prestador`, convertido para o formato internacional com o código 55;
- a operação `view` da política de acesso permite consultar a solicitação apenas às duas partes envolvidas.

## UC29: Recusar orçamento

A recusa usa a mesma tela de detalhes da solicitação e o mesmo caminho do aceite até a política de acesso. O controlador apenas registra a decisão no orçamento, sem criar acordo (RN17). Por isso, a entidade `Acordo` não participa deste caso de uso.

```mermaid
classDiagram
    direction TB
    class SolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        acaoPendente: Acao
        +carregar() void
        +executar() void
    }
    class IntegracaoOrcamentoController {
        <<control>>
        +show(solicitacao) SolicitacaoCompletaResource
        +recusar(idSolicitacao) SolicitacaoCompletaResource
        -alterar(id, acao) PrestadorOrcamento
        -exigeAberta(solicitacao) void
    }
    class PrestadorOrcamentoPolicy {
        <<control>>
        +decidir(usuario, solicitacao) bool
        +view(usuario, solicitacao) bool
    }
    class SolicitacaoObserver {
        <<control>>
        +updated(solicitacao) void
    }
    class NotificacoesService {
        <<control>>
        +solicitacaoAlterada(solicitacao) void
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        decidido_em: datetime
    }
    class Usuario {
        <<entity>>
        nome: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    class Notificacao {
        <<entity>>
        tipo: string
        titulo: string
        texto: string
    }
    SolicitacaoView -- IntegracaoOrcamentoController
    IntegracaoOrcamentoController -- PrestadorOrcamentoPolicy
    IntegracaoOrcamentoController -- PrestadorOrcamento
    PrestadorOrcamentoPolicy -- PrestadorOrcamento
    PrestadorOrcamento -- SolicitacaoObserver
    SolicitacaoObserver -- NotificacoesService
    NotificacoesService -- Notificacao
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Notificacao "*" -- "1" Usuario : destinatário
```

## Observações sobre o código

- O código centraliza as requisições do processo de orçamento em um único controlador, `IntegracaoOrcamentoController`. Por esse motivo, a mesma classe aparece nas quatro VCPs, cada uma exibindo apenas as operações usadas no caso de uso correspondente.
- A validação da entrada é feita no próprio controlador, com `$request->validate`, e não em classes `FormRequest`. As regras de autorização ficam na `PrestadorOrcamentoPolicy`, e as regras que dependem do estado da solicitação (RN15 e solicitação ainda aberta) ficam na operação privada `exigeAberta`.
- No front-end, as telas chamam a API por meio das funções de `services/solicitacoes.ts` (`solicitarOrcamento`, `responderSolicitacao`, `aceitarOrcamento`, `recusarOrcamento` e `obterLinkWhatsapp`). Como essas funções apenas repassam os dados, elas não aparecem como classes participantes.
- A API ainda mantém o `SolicitacaoOrcamentoController`, o `OrcamentoService` e as ações `CriaSolicitacao`, `RespondeSolicitacao`, `AceitaOrcamento`, `RecusaOrcamento` e `CriaAcordo`, da primeira versão do módulo. Essas classes não estão associadas a nenhuma rota e, por isso, não participam dos casos de uso.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 5: Modelagem de classes de análise; Cap. 7: Modelagem de interações.
