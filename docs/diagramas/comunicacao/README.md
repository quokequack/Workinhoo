# Diagramas de Comunicação

O diagrama de comunicação apresenta as mesmas mensagens do diagrama de sequência, mas organizadas a partir dos vínculos entre os objetos, e não da linha do tempo. A ordem é dada pela numeração das mensagens, que segue o padrão decimal aninhado: a mensagem 4.1 é enviada durante a execução da mensagem 4, e a 4.1.2, durante a execução da 4.1 (BEZERRA, 2015). Os diagramas desta página são equivalentes aos [diagramas de sequência](../sequencia/README.md) dos mesmos casos de uso.

Convenções adotadas:

- cada mensagem segue o formato `número [condição]: retorno := operação(argumentos)`, em que a condição de guarda e a variável de retorno são opcionais;
- a condição de guarda entre colchetes indica que a mensagem só é enviada se a condição for verdadeira; na UC25, por exemplo, `3 [desiste]: fechar()` corresponde ao fluxo alternativo de desistência, e `4 [confirma]: enviar()`, ao fluxo principal;
- cada seta agrupa as mensagens enviadas naquele sentido entre dois objetos; a distinção entre mensagens síncronas e assíncronas aparece nos diagramas de sequência;
- as notas amarelas, ligadas aos objetos por linhas pontilhadas, indicam usos de interação (`ref`) e restrições que não são mensagens, como a transação do banco de dados.

## UC25: Solicitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:ModalSolicitarOrcamento"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    PRE["«entity»<br/>:Prestador"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    NOT["«entity»<br/>:Notificacao"]
    LIS["«control»<br/>:NovaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:NovaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])
    N1["4.1.4 é executada em transação"]:::nota

    C -->|"1: solicitarOrcamento(prestador)<br/>2: informarDados(especialidade, servico, bairro, descricao, horarios, anexos)<br/>3 [desiste]: fechar()<br/>4 [confirma]: enviar()"| UI
    UI -->|"1.1: exibirFormulario(especialidades, bairros, horarios)<br/>4.2 [dados válidos]: exibirConfirmacao()<br/>4.3 [inválidos, especialidade não oferecida ou prestador indisponível]: indicarCorrecoes(erros)"| C
    UI -->|"4.1: resposta := criar(prestador_id, especialidade, servico, cidade, bairro, descricao, horarios, anexos)"| CTRL
    CTRL -->|"4.1.1: validate(regras)"| CTRL
    CTRL -->|"4.1.2: prestador := findOrFail(prestador_id)<br/>4.1.3: especialidade := especialidades()"| PRE
    CTRL -->|"4.1.4 [válido, RN12 e RN21]: «create» create(dados)"| ORC
    ORC -->|"4.1.4.1: created(solicitacao)"| OBS
    OBS -->|"4.1.4.1.1: novaSolicitacao(solicitacao)"| NS
    NS -->|"4.1.4.1.1.1: «create» create(usuario_id, nova-solicitacao, titulo, texto)"| NOT
    CTRL -->|"4.1.5 [válido]: handle(evento)"| LIS
    LIS -->|"4.1.5.1: «create» (email, nome)<br/>4.1.5.2: queue()"| MAIL
    MAIL -->|"4.1.5.2.1: send()"| EM
    N1 -.- CTRL

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

As mensagens 1 a 4 são enviadas pelo Contratador à tela de solicitação. A mensagem 4.1 corresponde à requisição `POST /api/orcamentos/nova-solicitacao`, e as mensagens aninhadas nela (4.1.1 a 4.1.5) são executadas pelo controlador. A mensagem 4.1.4.1 é o evento de modelo do Eloquent que aciona o observador, e o envio do e-mail (4.1.5.2.1) é feito pelo worker da fila, depois da resposta ao Contratador.

## UC26: Responder orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    P(["«actor»<br/>Prestador"])
    SEC["«boundary»<br/>:SecaoSolicitacoesRecebidas"]
    MOD["«boundary»<br/>:ModalResponderSolicitacao"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    POL["«control»<br/>:PrestadorOrcamentoPolicy"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    LIS["«control»<br/>:RespostaSolicitacaoOrcamentoListener"]
    MAIL["«boundary»<br/>:RespostaSolicitacaoOrcamentoMailable"]
    EM(["«actor»<br/>Serviço de e-mail"])
    N1["3.1.2 a 3.1.5 são executadas na mesma<br/>transação, com bloqueio da linha"]:::nota

    P -->|"1: acessarSolicitacoesRecebidas()<br/>2: abrirResposta(solicitacao)"| SEC
    SEC -->|"1.2: exibirSolicitacoes(solicitacoes)"| P
    SEC -->|"1.1: lista := index(papel = prestador)"| CTRL
    SEC -->|"2.1: abrir(solicitacao)"| MOD
    P -->|"3: informarResposta(valor, observacoes)<br/>4 [desiste]: fechar()<br/>5 [confirma]: enviar()"| MOD
    MOD -->|"5.2 [respondida]: exibirConfirmacao()<br/>5.3 [inválida, sem permissão ou solicitação indisponível]: indicarCorrecoes(erros)"| P
    MOD -->|"5.1: resposta := responder(solicitacao_id, valor, observacao)"| CTRL
    CTRL -->|"5.1.1: validate(regras)<br/>5.1.4: exigeAberta(solicitacao)"| CTRL
    CTRL -->|"1.1.1: solicitacoes := query()->get()<br/>5.1.2 [valor válido]: solicitacao := lockForUpdate()->findOrFail(id)<br/>5.1.5 [autorizado e aberta]: update(valor, observacao_prestador, respondido_em)<br/>5.1.6: solicitante() e usuarioPrestador()"| ORC
    CTRL -->|"5.1.3: autorizado := responder(usuario, solicitacao)"| POL
    ORC -->|"5.1.5.1: updated(solicitacao)"| OBS
    OBS -->|"5.1.5.1.1: solicitacaoAlterada(solicitacao)"| NS
    CTRL -->|"5.1.7 [respondida]: handle(evento)"| LIS
    LIS -->|"5.1.7.1: «create» (email, nome, prestador)<br/>5.1.7.2: queue()"| MAIL
    MAIL -->|"5.1.7.2.1: send()"| EM
    N1 -.- CTRL

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A mensagem 1.1 corresponde à requisição `GET /api/orcamentos?papel=prestador`, e a 5.1, à requisição `POST /api/orcamentos/nova-resposta`. A política de acesso (5.1.3) confere a RN13, e a operação `exigeAberta` (5.1.4) recusa solicitações canceladas ou já decididas. A notificação "orcamento-recebido" é criada pelo serviço de notificações durante a mensagem 5.1.5.1.1.

## UC27: Aceitar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:SolicitacaoView"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    POL["«control»<br/>:PrestadorOrcamentoPolicy"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    ACO["«entity»<br/>:Acordo"]
    WA(["«actor»<br/>WhatsApp"])
    N1["3.1.1 a 3.1.5 são executadas na mesma<br/>transação (RN06 e RN16)"]:::nota

    C -->|"1: abrirSolicitacao(id)<br/>2: aceitar()<br/>3 [desiste]: fechar()<br/>3 [confirma]: confirmar()<br/>4 [aceito]: abrirWhatsapp()"| UI
    UI -->|"1.2: exibirOrcamento(valor, observacao)<br/>2.1: pedirConfirmacao()<br/>3.2 [aceito]: exibirContatoLiberado()<br/>3.3 [indisponível para aceite]: informarIndisponibilidade()"| C
    UI -->|"1.1: solicitacao := show(solicitacao)<br/>3.1: resposta := aceitar(idSolicitacao)<br/>4.1: url := whatsapp(idSolicitacao, formato = json)"| CTRL
    CTRL -->|"1.1.1: view(usuario, solicitacao)<br/>3.1.2: autorizado := decidir(usuario, solicitacao)<br/>4.1.2: view(usuario, solicitacao)"| POL
    CTRL -->|"3.1.3: exigeAberta(solicitacao)<br/>4.1.4: url := montarUrl(telefone, descricao)"| CTRL
    CTRL -->|"3.1.1: solicitacao := lockForUpdate()->findOrFail(id)<br/>3.1.4 [apto para aceite]: update(aceito = true, decidido_em)<br/>4.1.1: solicitacao := findOrFail(id)<br/>4.1.3: prestador := usuarioPrestador()"| ORC
    ORC -->|"3.1.4.1: updated(solicitacao)"| OBS
    OBS -->|"3.1.4.1.1: solicitacaoAlterada(solicitacao)"| NS
    CTRL -->|"3.1.5 [apto para aceite]: «create» firstOrCreate(orcamento_id, finalizado = false)"| ACO
    UI -->|"4.2: abrirConversa(url)"| WA
    N1 -.- CTRL

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A mensagem 3.1 registra o aceite e cria o acordo; a 4.1 obtém o endereço do WhatsApp (UC28, incluída) e a 4.2 abre a conversa com o Prestador. As mensagens reflexivas 3.1.3 e 4.1.4 representam as operações privadas do próprio controlador. Quando o orçamento não está apto para aceite, as mensagens 3.1.4 e 3.1.5 não são enviadas, e a tela informa a indisponibilidade ao Contratador (3.3).

## UC29: Recusar orçamento

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}}}%%
flowchart TB
    C(["«actor»<br/>Contratador"])
    UI["«boundary»<br/>:SolicitacaoView"]
    CTRL["«control»<br/>:IntegracaoOrcamentoController"]
    POL["«control»<br/>:PrestadorOrcamentoPolicy"]
    ORC["«entity»<br/>:PrestadorOrcamento"]
    OBS["«control»<br/>:SolicitacaoObserver"]
    NS["«control»<br/>:NotificacoesService"]
    N1["ref: Consultar orçamento<br/>(mesma interação da UC27)"]:::nota
    N2["nenhum acordo é criado (RN17)"]:::nota

    C -->|"1: recusar()<br/>2 [desiste]: fechar()<br/>2 [confirma]: confirmar()"| UI
    UI -->|"1.1: pedirConfirmacao()<br/>2.2 [apto para recusa]: exibirConfirmacao()<br/>2.3 [indisponível para recusa]: informarIndisponibilidade()"| C
    UI -.- N1
    UI -->|"2.1: resposta := recusar(idSolicitacao)"| CTRL
    CTRL -->|"2.1.2: autorizado := decidir(usuario, solicitacao)"| POL
    CTRL -->|"2.1.3: exigeAberta(solicitacao)"| CTRL
    CTRL -->|"2.1.1: solicitacao := lockForUpdate()->findOrFail(id)<br/>2.1.4 [apto para recusa]: update(aceito = false, decidido_em)"| ORC
    ORC -->|"2.1.4.1: updated(solicitacao)"| OBS
    OBS -->|"2.1.4.1.1: solicitacaoAlterada(solicitacao)"| NS
    N2 -.- ORC

    classDef nota fill:#fff5ad,stroke:#aaaa33,color:#333333
```

A recusa altera apenas os campos `aceito` e `decidido_em` do orçamento (2.1.4) e não envolve a entidade `Acordo` (RN17). A notificação "orcamento-recusado" é criada para o Prestador durante a mensagem 2.1.4.1.1.

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 7: Modelagem de interações.

GUEDES, Gilleanes T. A. **UML 2**: uma abordagem prática. 3. ed. São Paulo: Novatec, 2018.

OBJECT MANAGEMENT GROUP. **OMG Unified Modeling Language (OMG UML)**: version 2.5.1. Needham: OMG, 2017. Disponível em: https://www.omg.org/spec/UML/2.5.1. Acesso em: 10 dez. 2026.
