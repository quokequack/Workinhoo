# UC26: Responder orçamento

## Sumário

O Prestador utiliza o sistema para responder a uma solicitação de orçamento recebida de um Contratador.

## Atores

- Primário: Prestador.
- Secundário: Serviço de e-mail.

## Fluxo Principal

1. O Prestador acessa as solicitações de orçamento recebidas, na tela inicial ou na lista de solicitações.
2. O sistema apresenta as solicitações.
3. O Prestador seleciona uma solicitação.
4. O sistema apresenta os dados da solicitação selecionada.
5. O Prestador informa o valor do orçamento e as observações sobre o serviço.
6. O Prestador confirma o envio da resposta.
7. O sistema valida os dados informados (conforme a RN05 e a RN13).
8. O sistema registra a resposta do orçamento.
9. O sistema notifica o Contratador por e-mail e na central de notificações.
10. O sistema informa ao Prestador que a resposta foi enviada, e o caso de uso termina.

## Fluxos Alternativos

**Resposta sem observações**

a) No passo 5, o Prestador informa apenas o valor do orçamento.

b) O caso de uso prossegue a partir do passo 6.

**Desistência da resposta**

a) Antes da confirmação no passo 6, o Prestador desiste de responder à solicitação.

b) O caso de uso termina sem registrar a resposta.

## Fluxos de Exceção

**Valor inválido**

a) No passo 7, caso o valor não seja informado ou não seja maior que zero (conforme a RN05), o sistema informa ao Prestador que o valor deve ser numérico e maior que zero.

b) O caso de uso retorna ao passo 5.

**Solicitação indisponível**

a) No passo 7, caso o Contratador tenha cancelado a solicitação ou ela já tenha uma decisão registrada, o sistema informa ao Prestador que a solicitação não pode mais ser alterada.

b) O caso de uso termina sem registrar a resposta.

## Pré-condições

- O Prestador está autenticado no sistema.
- Existe uma solicitação de orçamento destinada ao Prestador e aguardando resposta.

## Resultado (Pós-condições)

A resposta do orçamento é registrada e permanece aguardando a decisão do Contratador.

## Regras de Negócio

- RN05: O valor de um orçamento é maior que zero.
- As observações do Prestador são opcionais.
- RN13: Só o prestador destinatário da solicitação pode respondê-la.

## Diagramas relacionados

- [VCP da UC26](../diagramas/vcp/README.md#uc26-responder-orçamento)
- [Diagrama de sequência da UC26](../diagramas/sequencia/README.md#uc26-responder-orçamento)
- [Diagrama de comunicação da UC26](../diagramas/comunicacao/README.md#uc26-responder-orçamento)
