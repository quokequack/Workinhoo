# Diagramas de Sequência

O diagrama de sequência mostra a troca de mensagens entre os objetos que realizam um caso de uso, na ordem em que ocorrem: o tempo corre de cima para baixo, e cada objeto tem a sua linha de vida (BEZERRA, 2015). Os diagramas desta página realizam o fluxo principal, os fluxos alternativos e os fluxos de exceção dos casos de uso principais do Workinhoo, com as classes apresentadas nas [VCPs](../vcp/README.md).

Convenções adotadas (detalhadas na [página de diagramas UML](../README.md)):

- as barras de ativação indicam o período em que cada objeto executa uma operação;
- o fragmento `break` representa a desistência do ator (fluxo alternativo): quando a condição é verdadeira, o restante da interação não é executado;
- o fragmento `alt` separa o fluxo principal do fluxo de exceção, com as condições de guarda entre colchetes;
- o fragmento `critical` representa a transação do banco de dados (`DB::transaction`), na qual a solicitação é lida com bloqueio de linha (`lockForUpdate`);
- as notas com a palavra `ref` indicam trechos detalhados em outra interação, e as notas com rotas informam a requisição HTTP correspondente à mensagem;
- a mensagem assíncrona da entidade `PrestadorOrcamento` para o `SolicitacaoObserver` representa o evento de modelo do Eloquent, disparado pelo framework quando a solicitação é criada ou alterada;
- os e-mails são enviados de forma assíncrona: o ouvinte coloca a mensagem na fila, e o worker da fila faz o envio depois que a resposta HTTP já foi devolvida.

## UC25: Solicitar orçamento

A interação começa quando o Contratador abre o formulário de solicitação no perfil do Prestador. Ao confirmar o envio, a tela chama a operação `criar` do controlador, que valida os dados, localiza o Prestador e confere se ele oferece a especialidade escolhida (RN12), se a sua conta está ativa e se não é o próprio Contratador (RN21). Com tudo válido, a solicitação é gravada; o observador cria a notificação para o Prestador, e o evento de nova solicitação leva o ouvinte a colocar o e-mail na fila.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:ModalSolicitarOrcamento
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant PRE as «entity»<br/>:Prestador
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService
    participant NOT as «entity»<br/>:Notificacao
    participant LIS as «control»<br/>:NovaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:NovaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    C->>+UI: solicitarOrcamento(prestador)
    UI-)C: exibirFormulario(especialidades, bairros, horarios)
    C->>UI: informarDados(especialidade, servico, bairro, descricao, horarios, anexos)
    break Contratador desiste antes de confirmar
        C->>UI: fechar()
    end
    C->>UI: enviar()
    UI->>+CTRL: criar(prestador_id, especialidade, servico, cidade, bairro, descricao, horarios, anexos)
    Note over UI,CTRL: POST /api/orcamentos/nova-solicitacao
    CTRL->>CTRL: validate(regras)
    CTRL->>PRE: findOrFail(prestador_id)
    PRE-->>CTRL: prestador
    CTRL->>PRE: especialidades()
    PRE-->>CTRL: especialidade
    alt dados válidos, especialidade oferecida (RN12) e prestador disponível (RN21)
        critical transação DB::transaction
            CTRL->>ORC: «create» create(dados)
            ORC-)OBS: created(solicitacao)
            OBS->>+NS: novaSolicitacao(solicitacao)
            NS->>NOT: «create» create(usuario_id, "nova-solicitacao", titulo, texto)
            deactivate NS
        end
        CTRL->>+LIS: handle(evento)
        LIS->>MAIL: «create» (email, nome)
        LIS->>MAIL: queue()
        deactivate LIS
        CTRL-->>UI: 200 SolicitacaoCompletaResource
        UI-)C: exibirConfirmacao()
        MAIL-)EM: send()
        Note over MAIL,EM: envio feito depois pelo worker da fila
    else dados inválidos, especialidade não oferecida ou prestador indisponível
        CTRL-->>UI: 422 mensagens de validação
        UI-)C: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate UI
```

## UC26: Responder orçamento

O Prestador vê as solicitações recebidas na sua tela inicial, carregadas pela operação `index` com o filtro `papel=prestador`, e abre o modal de resposta. Ao enviar, o controlador valida o valor (RN05) e, dentro da transação, confere na política de acesso se o usuário é o Prestador destinatário (RN13) e se a solicitação ainda está aberta. A resposta é gravada, o observador notifica o Contratador no sistema e o ouvinte coloca o e-mail de resposta na fila.

```mermaid
sequenceDiagram
    actor P as Prestador
    participant SEC as «boundary»<br/>:SecaoSolicitacoesRecebidas
    participant MOD as «boundary»<br/>:ModalResponderSolicitacao
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant POL as «control»<br/>:PrestadorOrcamentoPolicy
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService
    participant LIS as «control»<br/>:RespostaSolicitacaoOrcamentoListener
    participant MAIL as «boundary»<br/>:RespostaSolicitacaoOrcamentoMailable
    actor EM as Serviço de e-mail

    P->>+SEC: acessarSolicitacoesRecebidas()
    SEC->>CTRL: index(papel = prestador)
    Note over SEC,CTRL: GET /api/orcamentos?papel=prestador
    CTRL->>ORC: query()->whereHas(prestador)->get()
    ORC-->>CTRL: solicitacoes
    CTRL-->>SEC: 200 lista de solicitações
    SEC-)P: exibirSolicitacoes(solicitacoes)
    P->>SEC: abrirResposta(solicitacao)
    SEC->>+MOD: abrir(solicitacao)
    P->>MOD: informarResposta(valor, observacoes)
    break Prestador desiste antes de confirmar
        P->>MOD: fechar()
    end
    P->>MOD: enviar()
    MOD->>+CTRL: responder(solicitacao_id, valor, observacao)
    Note over MOD,CTRL: POST /api/orcamentos/nova-resposta
    CTRL->>CTRL: validate(regras)
    alt valor válido (RN05)
        critical transação DB::transaction
            CTRL->>ORC: lockForUpdate()->findOrFail(solicitacao_id)
            ORC-->>CTRL: solicitacao
            CTRL->>+POL: responder(usuario, solicitacao)
            POL-->>-CTRL: autorizado
            CTRL->>CTRL: exigeAberta(solicitacao)
            alt Prestador destinatário (RN13) e solicitação aberta
                CTRL->>ORC: update(valor, observacao_prestador, respondido_em)
                ORC-)OBS: updated(solicitacao)
                OBS->>+NS: solicitacaoAlterada(solicitacao)
                Note over NS: cria a notificação "orcamento-recebido" para o Contratador
                deactivate NS
            else outro usuário ou solicitação cancelada ou decidida
                CTRL-->>MOD: 403 ou 422
                MOD-)P: informarErro(mensagem)
            end
        end
        opt resposta registrada
            CTRL->>ORC: solicitante() e usuarioPrestador()
            ORC-->>CTRL: contratador, prestador
            CTRL->>+LIS: handle(evento)
            LIS->>MAIL: «create» (email, nome, prestador)
            LIS->>MAIL: queue()
            deactivate LIS
            CTRL-->>MOD: 200 SolicitacaoCompletaResource
            MOD-)P: exibirConfirmacao()
            MAIL-)EM: send()
            Note over MAIL,EM: envio feito depois pelo worker da fila
        end
    else valor ausente, zero ou negativo (RN05)
        CTRL-->>MOD: 422 mensagens de validação
        MOD-)P: indicarCorrecoes(erros)
    end
    deactivate CTRL
    deactivate MOD
    deactivate SEC
```

## UC27: Aceitar orçamento

A tela de detalhes carrega a solicitação pela operação `show`, que só a entrega às duas partes envolvidas. Depois que o Contratador confirma o aceite, a transação lê a solicitação com bloqueio, confere a política de acesso (RN14) e o estado do orçamento (RN15), marca o orçamento como aceito e cria o acordo (RN06 e RN16). Com o contato liberado (RN19), o Contratador pode abrir a conversa no WhatsApp, o que corresponde à UC28 (Enviar orçamento ao WhatsApp), incluída por este caso de uso.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:SolicitacaoView
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant POL as «control»<br/>:PrestadorOrcamentoPolicy
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService
    participant ACO as «entity»<br/>:Acordo
    actor WA as WhatsApp

    C->>+UI: abrirSolicitacao(id)
    UI->>CTRL: show(solicitacao)
    Note over UI,CTRL: GET /api/orcamentos/{solicitacao}
    CTRL->>POL: view(usuario, solicitacao)
    CTRL-->>UI: 200 SolicitacaoCompletaResource
    UI-)C: exibirOrcamento(valor, observacao)
    C->>UI: aceitar()
    UI-)C: pedirConfirmacao()
    break Contratador desiste do aceite
        C->>UI: fechar()
    end
    C->>UI: confirmar()
    UI->>+CTRL: aceitar(idSolicitacao)
    Note over UI,CTRL: POST /api/orcamentos/aceitar/{idSolicitacao}
    critical transação DB::transaction (RN06 e RN16)
        CTRL->>ORC: lockForUpdate()->findOrFail(idSolicitacao)
        ORC-->>CTRL: solicitacao
        CTRL->>+POL: decidir(usuario, solicitacao)
        POL-->>-CTRL: autorizado
        CTRL->>CTRL: exigeAberta(solicitacao)
        alt Contratador da solicitação (RN14) e orçamento respondido e sem decisão (RN15)
            CTRL->>ORC: update(aceito = true, decidido_em)
            ORC-)OBS: updated(solicitacao)
            OBS->>+NS: solicitacaoAlterada(solicitacao)
            Note over NS: cria a notificação "orcamento-aceito" para o Prestador
            deactivate NS
            CTRL->>ACO: «create» firstOrCreate(orcamento_id, finalizado = false)
            CTRL-->>UI: 200 SolicitacaoCompletaResource
            UI-)C: exibirContatoLiberado()
        else outro usuário ou orçamento indisponível para aceite
            CTRL-->>UI: 403 ou 422
            UI-)C: informarIndisponibilidade(mensagem)
        end
    end
    deactivate CTRL
    opt orçamento aceito: UC28 Enviar orçamento ao WhatsApp (RN19)
        C->>UI: abrirWhatsapp()
        UI->>+CTRL: whatsapp(idSolicitacao, formato = json)
        Note over UI,CTRL: GET /api/orcamentos/redirect/{idSolicitacao}
        CTRL->>ORC: findOrFail(idSolicitacao)
        CTRL->>POL: view(usuario, solicitacao)
        CTRL->>ORC: usuarioPrestador()
        ORC-->>CTRL: prestador
        CTRL->>CTRL: montarUrl(telefone com 55, descrição do serviço)
        CTRL-->>-UI: 200 { url }
        UI-)WA: abrirConversa(url)
    end
    deactivate UI
```

## UC29: Recusar orçamento

A recusa segue o mesmo caminho do aceite até a verificação do estado do orçamento, mas apenas registra a decisão, sem criar acordo (RN17). O observador notifica o Prestador.

```mermaid
sequenceDiagram
    actor C as Contratador
    participant UI as «boundary»<br/>:SolicitacaoView
    participant CTRL as «control»<br/>:IntegracaoOrcamentoController
    participant POL as «control»<br/>:PrestadorOrcamentoPolicy
    participant ORC as «entity»<br/>:PrestadorOrcamento
    participant OBS as «control»<br/>:SolicitacaoObserver
    participant NS as «control»<br/>:NotificacoesService

    Note over C,ORC: ref Consultar orçamento (mesma interação da UC27: GET /api/orcamentos/{solicitacao})
    C->>+UI: recusar()
    UI-)C: pedirConfirmacao()
    break Contratador desiste da recusa
        C->>UI: fechar()
    end
    C->>UI: confirmar()
    UI->>+CTRL: recusar(idSolicitacao)
    Note over UI,CTRL: PUT /api/orcamentos/recusar/{idSolicitacao}
    critical transação DB::transaction
        CTRL->>ORC: lockForUpdate()->findOrFail(idSolicitacao)
        ORC-->>CTRL: solicitacao
        CTRL->>+POL: decidir(usuario, solicitacao)
        POL-->>-CTRL: autorizado
        CTRL->>CTRL: exigeAberta(solicitacao)
        alt Contratador da solicitação (RN14) e orçamento respondido e sem decisão (RN15)
            CTRL->>ORC: update(aceito = false, decidido_em)
            Note over CTRL,ORC: nenhum acordo é criado (RN17)
            ORC-)OBS: updated(solicitacao)
            OBS->>+NS: solicitacaoAlterada(solicitacao)
            Note over NS: cria a notificação "orcamento-recusado" para o Prestador
            deactivate NS
            CTRL-->>UI: 200 SolicitacaoCompletaResource
            UI-)C: exibirConfirmacao()
        else outro usuário ou orçamento indisponível para recusa
            CTRL-->>UI: 403 ou 422
            UI-)C: informarIndisponibilidade(mensagem)
        end
    end
    deactivate CTRL
    deactivate UI
```

## Situação no código

Os quatro casos de uso estão implementados de ponta a ponta: as telas chamam as rotas da API, e as regras RN12 a RN17, RN19 e RN21 são verificadas no `IntegracaoOrcamentoController` e na `PrestadorOrcamentoPolicy`. O resumo do que está implementado em todo o sistema está na seção [Situação da implementação](../README.md#situação-da-implementação).

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 7: Modelagem de interações.

GUEDES, Gilleanes T. A. **UML 2**: uma abordagem prática. 3. ed. São Paulo: Novatec, 2018.

OLIVEIRA, Augusto Cesar Melo de. **Material de aula da disciplina Análise e Projeto de Sistemas de Informação**. Maceió: IFAL, 2026.
