# Diagramas de Sequência

O diagrama de sequência mostra a troca de mensagens entre os objetos que realizam um caso de uso, na ordem em que ocorrem: o tempo corre de cima para baixo, e cada objeto tem a sua linha de vida (BEZERRA, 2015). Os diagramas desta página realizam o fluxo principal, os fluxos alternativos e os fluxos de exceção dos casos de uso principais do Workinhoo, com as classes apresentadas nas [VCPs](../vcp/README.md).

Convenções adotadas (detalhadas na [página de diagramas UML](../README.md)):

- as barras de ativação indicam o período em que cada objeto executa uma operação;
- o fragmento `break` representa a desistência do ator (fluxo alternativo): quando a condição é verdadeira, o restante da interação não é executado;
- o fragmento `alt` separa o fluxo principal do fluxo de exceção, com as condições de guarda entre colchetes;
- as notas com a palavra `ref` indicam trechos detalhados em outra interação, e as notas com rotas informam a requisição HTTP correspondente à mensagem;
- os e-mails são enviados de forma assíncrona: o ouvinte coloca a mensagem na fila, e o worker da fila faz o envio depois que a resposta HTTP já foi devolvida.

## UC25: Solicitar orçamento

A interação começa quando o Contratador abre o formulário de solicitação no perfil do Prestador. Ao confirmar o envio, a tela chama a operação `novaSolicitacao` do controlador. O Laravel valida a requisição com `SolicitacaoOrcamentoRequest` antes de executar o método; se os dados forem válidos, `CriaSolicitacao` registra a solicitação, e o evento de nova solicitação leva o ouvinte a colocar na fila o e-mail para o Prestador.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:ModalSolicitarOrcamento
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant REQ as «control»<br/>:SolicitacaoOrcamentoRequest
    participant ACT as «control»<br/>:CriaSolicitacao
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant LIS as «control»<br/>:NovaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:NovaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    C->>+UI: solicitarOrcamento(prestador)
    UI-)C: exibirFormulario(servicos, bairros, horarios)
    C->>UI: informarDados(servico, local, descricao, horarios)
    break Contratador desiste antes de confirmar
        C->>UI: fechar()
    end
    C->>UI: enviar()
    UI->>+CTRL: novaSolicitacao(prestador_id, especialidade_prestador_id, descricao)
    Note over UI,CTRL: POST /api/orcamentos/nova-solicitacao
    CTRL->>+REQ: validateResolved()
    REQ-->>-CTRL: resultado da validação
    Note over CTRL,REQ: verificação da RN12 planejada
    alt dados válidos
        CTRL->>+ACT: executa(dto)
        ACT->>ORC: «create» create(dados)
        ACT-->>-CTRL: solicitacao
        CTRL->>ORC: usuarioPrestador()
        ORC-->>CTRL: prestador
        CTRL->>+LIS: handle(evento)
        LIS->>MAIL: «create» (email, nome)
        LIS->>MAIL: queue()
        deactivate LIS
        CTRL-->>UI: 200 Solicitação enviada com sucesso!
        UI-)C: exibirConfirmacao()
        MAIL-)EM: send()
        Note over MAIL,EM: envio feito depois pelo worker da fila
    else dados inválidos ou incompletos
        CTRL-->>UI: 422 mensagens de validação
        UI-)C: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate UI
```

## UC26: Responder orçamento

Os passos 1 a 4 (acessar a lista de solicitações recebidas e selecionar uma delas) aparecem como uso de interação (`ref`), pois a tela de listagem está em desenvolvimento ([#64](https://github.com/quokequack/Workinhoo/issues/64)) e a API ainda não tem a rota que fornecerá essa lista. A partir da seleção, o Prestador informa o valor e as observações, e o sistema valida a resposta (RN05), registra o orçamento e notifica o Contratador por e-mail.

```mermaid
sequenceDiagram
    actor P as Prestador
    participant MOD as «boundary»<br/>:ModalResponderSolicitacao
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant REQ as «control»<br/>:RespostaOrcamentoRequest
    participant ACT as «control»<br/>:RespondeSolicitacao
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant LIS as «control»<br/>:RespostaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:RespostaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    Note over P,ORC: ref Consultar solicitações recebidas (passos 1 a 4, planejado, issue 64)
    P->>MOD: informarResposta(valor, observacoes)
    break Prestador desiste antes de confirmar
        P->>MOD: fechar()
    end
    P->>+MOD: enviar()
    MOD->>+CTRL: novaResposta(solicitacao_id, valor, observacao_prestador)
    Note over MOD,CTRL: POST /api/orcamentos/nova-resposta
    CTRL->>+REQ: validateResolved()
    REQ-->>-CTRL: resultado da validação
    alt valor válido (RN05)
        CTRL->>+ACT: executa(dto)
        ACT->>ORC: porId(solicitacao_id)
        ORC-->>ACT: solicitacao
        Note over ACT,ORC: verificação da RN13 planejada
        ACT->>ORC: update(valor, observacao_prestador)
        ACT-->>-CTRL: solicitacao
        CTRL->>ORC: solicitante()
        ORC-->>CTRL: contratador
        CTRL->>ORC: usuarioPrestador()
        ORC-->>CTRL: prestador
        CTRL->>+LIS: handle(evento)
        LIS->>MAIL: «create» (email, nome, prestador)
        LIS->>MAIL: queue()
        deactivate LIS
        CTRL-->>MOD: 200 Resposta enviada com sucesso!
        MOD-)P: exibirConfirmacao()
        MAIL-)EM: send()
        Note over MAIL,EM: envio feito depois pelo worker da fila
    else valor inválido (RN05)
        CTRL-->>MOD: 422 mensagens de validação
        MOD-)P: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate MOD
```

## UC27: Aceitar orçamento

O aceite e a criação do acordo ocorrem dentro do fragmento `critical`, que representa a transação do banco de dados (`DB::transaction`): ou as duas gravações acontecem, ou nenhuma acontece (RN06). Depois do aceite, a tela solicita o endereço do WhatsApp do Prestador, o que corresponde à UC28 (Enviar orçamento ao WhatsApp), incluída por este caso de uso.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:DetalhesSolicitacaoView
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant SRV as «control»<br/>:OrcamentoService
    participant ACE as «control»<br/>:AceitaOrcamento
    participant CRI as «control»<br/>:CriaAcordo
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant ACO as «entity»<br/>:Acordo
    actor WA as WhatsApp

    Note over C,ORC: ref Consultar orçamento respondido (passos 1 a 4, planejado, issues 64 e 71)
    break Contratador desiste do aceite
        C->>UI: fechar()
    end
    C->>+UI: aceitar()
    UI->>+CTRL: aceitaOrcamento(idSolicitacao)
    Note over UI,CTRL: POST /api/orcamentos/aceitar/{idSolicitacao}
    CTRL->>+SRV: aceitaOrcamento(idSolicitacao)
    SRV->>ORC: porId(idSolicitacao)
    ORC-->>SRV: solicitacao
    Note over SRV,ORC: verificação da RN14 e da RN15 planejada
    alt orçamento apto para aceite (RN14 e RN15)
        critical transação DB::transaction (RN06 e RN16)
            SRV->>+ACE: executa(solicitacao)
            ACE->>ORC: update(aceito = true)
            ACE-->>-SRV: solicitacao
            SRV->>+CRI: executa(solicitacao)
            CRI->>ACO: «create» create(orcamento_id, finalizado = false)
            CRI-->>-SRV: acordo
        end
        SRV-->>CTRL: acordo
        CTRL-->>UI: 200 Acordo criado!
        Note over UI,WA: UC28 Enviar orçamento ao WhatsApp (incluído)
        UI->>CTRL: redirecionaWhatsapp(idSolicitacao)
        Note over UI,CTRL: GET /api/orcamentos/redirect/{idSolicitacao}
        CTRL->>SRV: redirecionaWhatsapp(idSolicitacao)
        SRV->>ORC: porId(idSolicitacao)
        ORC-->>SRV: solicitacao
        SRV->>ORC: usuarioPrestador()
        ORC-->>SRV: prestador
        SRV->>SRV: formatoInternacionalCelular(contato)
        SRV-->>CTRL: url wa.me
        CTRL-->>UI: 302 redirecionamento para a url
        UI-)WA: abrirConversa(url)
    else orçamento indisponível para aceite
        SRV-->>CTRL: orçamento indisponível
        CTRL-->>UI: erro
        UI-)C: informarIndisponibilidade()
    end
    deactivate SRV
    deactivate CTRL
    deactivate UI
```

## UC29: Recusar orçamento

A recusa segue o mesmo caminho do aceite até o `OrcamentoService`, mas a ação `RecusaOrcamento` apenas registra a decisão no orçamento, sem criar acordo (RN17).

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:DetalhesSolicitacaoView
    participant CTRL as «control»<br/>:SolicitacaoOrcamentoController
    participant SRV as «control»<br/>:OrcamentoService
    participant REC as «control»<br/>:RecusaOrcamento
    participant ORC as «entity»<br/>:PrestadorOrcamento

    Note over C,ORC: ref Consultar orçamento respondido (passos 1 a 4, planejado, issues 64 e 71)
    break Contratador desiste da recusa
        C->>UI: fechar()
    end
    C->>+UI: recusar()
    UI->>+CTRL: recusaOrcamento(idSolicitacao)
    Note over UI,CTRL: PUT /api/orcamentos/recusar/{idSolicitacao}
    CTRL->>+SRV: recusaOrcamento(idSolicitacao)
    SRV->>ORC: porId(idSolicitacao)
    ORC-->>SRV: solicitacao
    Note over SRV,ORC: verificação da RN14 e da RN15 planejada
    alt orçamento apto para recusa (RN14 e RN15)
        SRV->>+REC: executa(solicitacao)
        REC->>ORC: update(aceito = false)
        REC-->>-SRV: solicitacao
        Note over SRV,ORC: nenhum acordo é criado (RN17)
        SRV-->>CTRL: solicitacao
        CTRL-->>UI: 200 Orçamento recusado com sucesso!
        UI-)C: exibirConfirmacao()
    else orçamento indisponível para recusa
        SRV-->>CTRL: orçamento indisponível
        CTRL-->>UI: erro
        UI-)C: informarIndisponibilidade()
    end
    deactivate SRV
    deactivate CTRL
    deactivate UI
```

## Situação no código

Os diagramas representam o comportamento especificado nos casos de uso. As verificações indicadas nas notas como planejadas (RN12 na UC25, RN13 na UC26, RN14 e RN15 na UC27 e na UC29) ainda não existem no código, e as telas que iniciam a UC26, a UC27 e a UC29 estão em desenvolvimento. O resumo do que já está implementado está na seção [Situação da implementação](../README.md#situação-da-implementação).

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 7: Modelagem de interações.

GUEDES, Gilleanes T. A. **UML 2**: uma abordagem prática. 3. ed. São Paulo: Novatec, 2018.

OLIVEIRA, Augusto Cesar Melo de. **Material de aula da disciplina Análise e Projeto de Sistemas de Informação**. Maceió: IFAL, 2026.
