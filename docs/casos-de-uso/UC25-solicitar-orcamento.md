# UC25: Solicitar orçamento

## Sumário

O Contratador utiliza o sistema para solicitar um orçamento a um Prestador de serviços.

## Atores

- Primário: Contratador.
- Secundário: Serviço de e-mail.

## Fluxo Principal

1. O Contratador seleciona um Prestador e solicita um orçamento.
2. O sistema solicita os dados do serviço desejado.
3. O Contratador informa o serviço, o local, a descrição e as faixas de horário desejadas e, se quiser, anexa até quatro fotos.
4. O Contratador confirma o envio da solicitação.
5. O sistema valida os dados informados.
6. O sistema registra a solicitação de orçamento.
7. O sistema notifica o Prestador por e-mail e na central de notificações.
8. O sistema informa ao Contratador que a solicitação foi enviada, e o caso de uso termina.

## Fluxos Alternativos

**Desistência da solicitação**

a) Antes da confirmação no passo 4, o Contratador desiste da solicitação.

b) O caso de uso termina sem registrar a solicitação.

## Fluxos de Exceção

**Dados inválidos ou incompletos**

a) No passo 5, caso os dados informados sejam inválidos ou incompletos, ou a especialidade não seja oferecida pelo Prestador (conforme a RN12), o sistema informa ao Contratador quais dados precisam ser corrigidos.

b) O caso de uso retorna ao passo 3.

**Prestador indisponível**

a) No passo 5, caso o Prestador tenha excluído a conta ou seja o próprio Contratador (conforme a RN21), o sistema informa que a solicitação não pode ser enviada.

b) O caso de uso termina sem registrar a solicitação.

## Pré-condições

- O Contratador está autenticado no sistema.
- O Prestador está cadastrado no sistema.

## Resultado (Pós-condições)

A solicitação de orçamento é registrada com o status "aguardando resposta" e permanece aguardando a resposta do Prestador.

## Regras de Negócio

- RN12: A solicitação de orçamento fica vinculada ao contratador que a fez, ao prestador escolhido e a uma especialidade que esse prestador oferece.
- RN21: O prestador não pode solicitar orçamento a si mesmo.

## Diagramas relacionados

- [VCP da UC25](../diagramas/vcp/README.md#uc25-solicitar-orçamento)
- [Diagrama de sequência da UC25](../diagramas/sequencia/README.md#uc25-solicitar-orçamento)
- [Diagrama de comunicação da UC25](../diagramas/comunicacao/README.md#uc25-solicitar-orçamento)
