# Diagramas de Comunicação

O diagrama de comunicação apresenta as mesmas mensagens do diagrama de sequência, mas organizadas a partir dos vínculos entre os objetos, e não da linha do tempo. A ordem é dada pela numeração das mensagens, que segue o padrão decimal aninhado: a mensagem 4.1 é enviada durante a execução da mensagem 4, e a 4.1.2, durante a execução da 4.1 (BEZERRA, 2015). Os diagramas desta página são equivalentes aos [diagramas de sequência](../sequencia/README.md) dos mesmos casos de uso.

Convenções adotadas:

- cada mensagem segue o formato `número [condição]: retorno := operação(argumentos)`, em que a condição de guarda e a variável de retorno são opcionais;
- a condição de guarda entre colchetes indica que a mensagem só é enviada se a condição for verdadeira; na UC25, por exemplo, `3 [desiste]: fechar()` corresponde ao fluxo alternativo de desistência, e `4 [confirma]: enviar()`, ao fluxo principal;
- cada seta agrupa as mensagens enviadas naquele sentido entre dois objetos; a distinção entre mensagens síncronas e assíncronas aparece nos diagramas de sequência;
- as notas amarelas, ligadas aos objetos por linhas pontilhadas, indicam usos de interação (`ref`) e restrições que não são mensagens.

## UC25: Solicitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:ModalSolicitarOrcamento"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    REQ["«control»<br/>:SolicitacaoOrcamentoRequest"]
    ACT["«control»<br/>:CriaSolicitacao"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    LIS["«control»<br/>:NovaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:NovaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])

    C -->|"1: solicitarOrcamento(prestador)<br/>2: informarDados(servico, local, descricao, horarios)<br/>3 [desiste]: fechar()<br/>4 [confirma]: enviar()"| UI
    UI -->|"1.1: exibirFormulario(servicos, bairros, horarios)<br/>4.2 [dados válidos]: exibirConfirmacao()<br/>4.3 [dados inválidos ou incompletos]: indicarCorrecoes(erros)"| C
    UI -->|"4.1: resposta := novaSolicitacao(prestador_id, especialidade_prestador_id, descricao)"| CTRL
    CTRL -->|"4.1.1: resultado := validateResolved()"| REQ
    CTRL -->|"4.1.2 [dados válidos]: solicitacao := executa(dto)"| ACT
    ACT -->|"4.1.2.1: «create» create(dados)"| ORC
    CTRL -->|"4.1.3 [dados válidos]: prestador := usuarioPrestador()"| ORC
    CTRL -->|"4.1.4 [dados válidos]: handle(evento)"| LIS
    LIS -->|"4.1.4.1: «create» (email, nome)<br/>4.1.4.2: queue()"| MAIL
    MAIL -->|"4.1.4.2.1: send()"| EM
```

As mensagens 1 a 4 são enviadas pelo Contratador à tela de solicitação. A mensagem 4.1 corresponde à requisição `POST /api/orcamentos/nova-solicitacao`, e as mensagens aninhadas nela (4.1.1 a 4.1.4) são executadas pelo controlador. O envio do e-mail (4.1.4.2.1) é feito pelo worker da fila, depois da resposta ao Contratador.

## UC26: Responder orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    P(["«actor»<br/>Prestador"])
    MOD["«boundary»<br/>:ModalResponderSolicitacao"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    REQ["«control»<br/>:RespostaOrcamentoRequest"]
    ACT["«control»<br/>:RespondeSolicitacao"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    LIS["«control»<br/>:RespostaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:RespostaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])
    N1["ref: Consultar solicitações recebidas<br/>(passos 1 a 4, planejado, issue 64)"]:::nota

    P -->|"1: informarResposta(valor, observacoes)<br/>2 [desiste]: fechar()<br/>3 [confirma]: enviar()"| MOD
    MOD -->|"3.2 [valor válido]: exibirConfirmacao()<br/>3.3 [valor inválido]: indicarCorrecoes(erros)"| P
    MOD -.- N1
    MOD -->|"3.1: resposta := novaResposta(solicitacao_id, valor, observacao_prestador)"| CTRL
    CTRL -->|"3.1.1: resultado := validateResolved()"| REQ
    CTRL -->|"3.1.2 [valor válido]: solicitacao := executa(dto)"| ACT
    ACT -->|"3.1.2.1: solicitacao := porId(solicitacao_id)<br/>3.1.2.2: update(valor, observacao_prestador)"| ORC
    CTRL -->|"3.1.3 [valor válido]: contratador := solicitante()<br/>3.1.4 [valor válido]: prestador := usuarioPrestador()"| ORC
    CTRL -->|"3.1.5 [valor válido]: handle(evento)"| LIS
    LIS -->|"3.1.5.1: «create» (email, nome, prestador)<br/>3.1.5.2: queue()"| MAIL
    MAIL -->|"3.1.5.2.1: send()"| EM

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A resposta é registrada pela mensagem 3.1.2, que localiza a solicitação (3.1.2.1) e grava o valor e as observações (3.1.2.2). As mensagens 3.1.3 e 3.1.4 obtêm o Contratador e o Prestador, cujos nomes e e-mail compõem a notificação enviada pela mensagem 3.1.5.

## UC27: Aceitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:DetalhesSolicitacaoView"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    SRV["«control»<br/>:OrcamentoService"]
    ACE["«control»<br/>:AceitaOrcamento"]
    CRI["«control»<br/>:CriaAcordo"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    ACO["«entity»<br/>:Acordo"]
    WA(["«actor»<br/>WhatsApp"])
    N1["ref: Consultar orçamento respondido<br/>(passos 1 a 4, planejado, issues 64 e 71)"]:::nota
    N2["2.1.1.2 e 2.1.1.3 são executadas na<br/>mesma transação (RN06 e RN16)"]:::nota

    C -->|"1 [desiste]: fechar()<br/>2 [confirma]: aceitar()"| UI
    UI -->|"2.4 [indisponível para aceite]: informarIndisponibilidade()"| C
    UI -.- N1
    UI -->|"2.1: resposta := aceitaOrcamento(idSolicitacao)<br/>2.2 [apto para aceite]: url := redirecionaWhatsapp(idSolicitacao)"| CTRL
    CTRL -->|"2.1.1: acordo := aceitaOrcamento(idSolicitacao)<br/>2.2.1: url := redirecionaWhatsapp(idSolicitacao)"| SRV
    SRV -->|"2.1.1.1: solicitacao := porId(idSolicitacao)<br/>2.2.1.1: solicitacao := porId(idSolicitacao)<br/>2.2.1.2: prestador := usuarioPrestador()"| ORC
    SRV -->|"2.1.1.2 [apto para aceite]: solicitacao := executa(solicitacao)"| ACE
    ACE -->|"2.1.1.2.1: update(aceito = true)"| ORC
    SRV -->|"2.1.1.3 [apto para aceite]: acordo := executa(solicitacao)"| CRI
    CRI -->|"2.1.1.3.1: «create» create(orcamento_id, finalizado = false)"| ACO
    SRV -->|"2.2.1.3: numero := formatoInternacionalCelular(contato)"| SRV
    UI -->|"2.3 [apto para aceite]: abrirConversa(url)"| WA
    N2 -.- SRV

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A mensagem 2.1 registra o aceite e cria o acordo; a 2.2 obtém o endereço do WhatsApp (UC28, incluída) e a 2.3 abre a conversa com o Prestador. A mensagem reflexiva 2.2.1.3 representa a chamada da operação privada `formatoInternacionalCelular` pelo próprio `OrcamentoService`. Quando o orçamento não está apto para aceite, as mensagens 2.1.1.2 a 2.3 não são enviadas, e a tela informa a indisponibilidade ao Contratador (2.4).

## UC29: Recusar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:DetalhesSolicitacaoView"]
    CTRL["«control»<br/>:SolicitacaoOrcamentoController"]
    SRV["«control»<br/>:OrcamentoService"]
    REC["«control»<br/>:RecusaOrcamento"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    N1["ref: Consultar orçamento respondido<br/>(passos 1 a 4, planejado, issues 64 e 71)"]:::nota
    N2["nenhum acordo é criado (RN17)"]:::nota

    C -->|"1 [desiste]: fechar()<br/>2 [confirma]: recusar()"| UI
    UI -->|"2.2 [apto para recusa]: exibirConfirmacao()<br/>2.3 [indisponível para recusa]: informarIndisponibilidade()"| C
    UI -.- N1
    UI -->|"2.1: resposta := recusaOrcamento(idSolicitacao)"| CTRL
    CTRL -->|"2.1.1: solicitacao := recusaOrcamento(idSolicitacao)"| SRV
    SRV -->|"2.1.1.1: solicitacao := porId(idSolicitacao)"| ORC
    SRV -->|"2.1.1.2 [apto para recusa]: solicitacao := executa(solicitacao)"| REC
    REC -->|"2.1.1.2.1: update(aceito = false)"| ORC
    N2 -.- REC

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A recusa altera apenas o campo `aceito` do orçamento (2.1.1.2.1) e não envolve a entidade `Acordo` (RN17).

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 7: Modelagem de interações.

GUEDES, Gilleanes T. A. **UML 2**: uma abordagem prática. 3. ed. São Paulo: Novatec, 2018.

OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML)**: version 2.5.1. Needham: OMG, 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1. Acesso em: 10 dez. 2026.
