# Diagramas de Classes VCP

A Visão de Classes Participantes (VCP) de um caso de uso é o diagrama de classes que reúne as classes de fronteira, de controle e de entidade envolvidas na realização desse caso de uso, com as associações que permitem a troca de mensagens entre os seus objetos (BEZERRA, 2015). Esta página apresenta a VCP dos quatro casos de uso principais do Workinhoo.

As operações exibidas são as que aparecem nos [diagramas de sequência](../sequencia/README.md) e nos [diagramas de comunicação](../comunicacao/README.md), com os nomes usados no código. As associações entre entidades trazem a multiplicidade definida pelas chaves estrangeiras do banco de dados. As categorias BCE e as regras de comunicação entre elas estão descritas na [página de diagramas UML](../README.md).

## UC25: Solicitar orçamento

O Contratador preenche a solicitação na tela `ModalSolicitarOrcamento`. O controlador valida a requisição com `SolicitacaoOrcamentoRequest`, registra a solicitação por meio de `CriaSolicitacao` e dispara o evento de nova solicitação, tratado por `NovaSolicitacaoOrcamentoListener`, que coloca na fila o e-mail `NovaSolicitacaoOrcamentoMailable` destinado ao Prestador.

```mermaid
classDiagram
    direction TB
    class ModalSolicitarOrcamento {
        <<boundary>>
        servicoSelecionado: string
        bairroSelecionado: string
        cidadeSelecionada: string
        descricao: string
        horarios: string[]
        +enviar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +novaSolicitacao(request) JsonResponse
        -enviaEmailPrestador(solicitacao) void
    }
    class SolicitacaoOrcamentoRequest {
        <<control>>
        +authorize() bool
        +rules() array
        +messages() array
    }
    class CriaSolicitacao {
        <<control>>
        +executa(dto) PrestadorOrcamento
    }
    class NovaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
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
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
        contato: string
    }
    class Prestador {
        <<entity>>
        descricao: string
        atende_cidade_toda: bool
    }
    class Especialidade {
        <<entity>>
        nome: string
    }
    ModalSolicitarOrcamento -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- SolicitacaoOrcamentoRequest
    SolicitacaoOrcamentoController -- CriaSolicitacao
    SolicitacaoOrcamentoController -- NovaSolicitacaoOrcamentoListener
    NovaSolicitacaoOrcamentoListener -- NovaSolicitacaoOrcamentoMailable
    CriaSolicitacao -- PrestadorOrcamento
    SolicitacaoOrcamentoController -- PrestadorOrcamento
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    PrestadorOrcamento "*" -- "1" Especialidade : serviço
    Prestador "0..1" -- "1" Usuario : perfil de
    Prestador "*" -- "*" Especialidade : oferece
```

Leitura do diagrama:

- a solicitação (`PrestadorOrcamento`) pertence a um único solicitante (`Usuario`), é destinada a um único `Prestador` e se refere a uma única `Especialidade`, que o prestador deve oferecer (RN12);
- um `Usuario` pode ter no máximo um perfil de `Prestador`, e cada prestador oferece várias especialidades;
- `NovaSolicitacaoOrcamentoMailable` é uma fronteira porque representa a comunicação com um ator externo, o serviço de e-mail.

## UC26: Responder orçamento

O Prestador encontra a solicitação na lista de solicitações recebidas (`SecaoSolicitacoesRecebidas`, na `InicioPrestadorView`) e informa o valor e as observações em `ModalResponderSolicitacao`. O controlador valida a resposta com `RespostaOrcamentoRequest`, que exige um valor numérico maior que zero (RN05), e a registra por meio de `RespondeSolicitacao`. O e-mail para o Contratador é montado em `RespostaSolicitacaoOrcamentoMailable`.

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
        valorEmCentavos: number
        observacoes: string
        +enviar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +novaResposta(request) JsonResponse
        -enviaEmailSolicitante(solicitacao) void
    }
    class RespostaOrcamentoRequest {
        <<control>>
        +authorize() bool
        +rules() array
        +messages() array
    }
    class RespondeSolicitacao {
        <<control>>
        +executa(dto) PrestadorOrcamento
    }
    class RespostaSolicitacaoOrcamentoListener {
        <<control>>
        +handle(evento) void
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
        aceito: bool
        +solicitante() Usuario
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
        email: string
    }
    class Prestador {
        <<entity>>
        descricao: string
        +solicitacoesOrcamento() PrestadorOrcamento[]
    }
    SecaoSolicitacoesRecebidas -- SolicitacaoOrcamentoController
    ModalResponderSolicitacao -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- RespostaOrcamentoRequest
    SolicitacaoOrcamentoController -- RespondeSolicitacao
    SolicitacaoOrcamentoController -- RespostaSolicitacaoOrcamentoListener
    RespostaSolicitacaoOrcamentoListener -- RespostaSolicitacaoOrcamentoMailable
    RespondeSolicitacao -- PrestadorOrcamento
    SolicitacaoOrcamentoController -- PrestadorOrcamento
    SolicitacaoOrcamentoController -- Prestador
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
```

Leitura do diagrama:

- a listagem das solicitações recebidas usa a associação entre `Prestador` e `PrestadorOrcamento` (operação `solicitacoesOrcamento()`, já existente no modelo); a tela de listagem está em desenvolvimento ([#64](https://github.com/quokequack/Workinhoo/issues/64)), e a rota que fornecerá a lista ao front-end ainda não existe;
- o controlador se associa a `PrestadorOrcamento` para obter o solicitante e o usuário do prestador, usados no e-mail de resposta, e a `Prestador` para listar as solicitações recebidas.

## UC27: Aceitar orçamento

O Contratador aceita o orçamento na tela de detalhes da solicitação (`DetalhesSolicitacaoView`, planejada na issue [#71](https://github.com/quokequack/Workinhoo/issues/71)). O controlador delega a operação ao `OrcamentoService`, que, na mesma transação, marca o orçamento como aceito (`AceitaOrcamento`) e cria o acordo (`CriaAcordo`). Em seguida, o serviço monta o endereço do WhatsApp do Prestador, o que corresponde à UC28, incluída por este caso de uso.

```mermaid
classDiagram
    direction TB
    class DetalhesSolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        +aceitar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +aceitaOrcamento(idSolicitacao) JsonResponse
        +redirecionaWhatsapp(idSolicitacao) RedirectResponse
    }
    class OrcamentoService {
        <<control>>
        +aceitaOrcamento(idSolicitacao) Acordo
        +redirecionaWhatsapp(idSolicitacao) string
        -formatoInternacionalCelular(celular) string
    }
    class AceitaOrcamento {
        <<control>>
        +executa(solicitacao) PrestadorOrcamento
    }
    class CriaAcordo {
        <<control>>
        +executa(solicitacao) Acordo
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +usuarioPrestador() Usuario
        +porId(id)$ PrestadorOrcamento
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
    DetalhesSolicitacaoView -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- OrcamentoService
    OrcamentoService -- AceitaOrcamento
    OrcamentoService -- CriaAcordo
    OrcamentoService -- PrestadorOrcamento
    AceitaOrcamento -- PrestadorOrcamento
    CriaAcordo -- Acordo
    PrestadorOrcamento "1" -- "0..1" Acordo : origina
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
    Prestador "0..1" -- "1" Usuario : perfil de
```

Leitura do diagrama:

- cada orçamento aceito origina no máximo um `Acordo`, criado como não finalizado (RN16);
- o número de WhatsApp vem do campo `contato` do `Usuario` vinculado ao `Prestador`, e a operação privada `formatoInternacionalCelular` o converte para o formato internacional (+55).

## UC29: Recusar orçamento

A recusa usa a mesma tela de detalhes da solicitação. O `OrcamentoService` localiza o orçamento e delega a gravação da recusa a `RecusaOrcamento`, sem criar acordo (RN17). Por isso, a entidade `Acordo` não participa deste caso de uso.

```mermaid
classDiagram
    direction TB
    class DetalhesSolicitacaoView {
        <<boundary>>
        solicitacao: Solicitacao
        +recusar() void
    }
    class SolicitacaoOrcamentoController {
        <<control>>
        +recusaOrcamento(idSolicitacao) JsonResponse
    }
    class OrcamentoService {
        <<control>>
        +recusaOrcamento(idSolicitacao) PrestadorOrcamento
    }
    class RecusaOrcamento {
        <<control>>
        +executa(solicitacao) PrestadorOrcamento
    }
    class PrestadorOrcamento {
        <<entity>>
        descricao: string
        valor: decimal
        observacao_prestador: string
        aceito: bool
        +porId(id)$ PrestadorOrcamento
    }
    class Usuario {
        <<entity>>
        nome: string
    }
    class Prestador {
        <<entity>>
        descricao: string
    }
    DetalhesSolicitacaoView -- SolicitacaoOrcamentoController
    SolicitacaoOrcamentoController -- OrcamentoService
    OrcamentoService -- RecusaOrcamento
    OrcamentoService -- PrestadorOrcamento
    RecusaOrcamento -- PrestadorOrcamento
    PrestadorOrcamento "*" -- "1" Usuario : solicitante
    PrestadorOrcamento "*" -- "1" Prestador : destinatário
```

## Observações sobre o código

- O código centraliza as requisições do processo de orçamento em um único controlador HTTP, `SolicitacaoOrcamentoController`. Por esse motivo, a mesma classe aparece nas quatro VCPs, cada uma exibindo apenas as operações usadas no caso de uso correspondente.
- A coluna `especialidade_prestador_id` da tabela `prestadores_orcamentos` referencia a tabela `especialidades`, como representado na VCP da UC25. O relacionamento `especialidadePrestador()` do modelo `PrestadorOrcamento`, porém, aponta para a tabela associativa `prestador_especialidades`. Convém alinhar o modelo à chave estrangeira antes de implementar a verificação da RN12.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 5: Modelagem de classes de análise; Cap. 7: Modelagem de interações.

OLIVEIRA, Augusto Cesar Melo de. **Material de aula da disciplina Análise e Projeto de Sistemas de Informação**. Maceió: IFAL, 2026.
