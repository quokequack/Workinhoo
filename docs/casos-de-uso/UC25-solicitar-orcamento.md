# UC25: Solicitar orçamento

## Sumário

O Contratador utiliza o sistema para solicitar um orçamento a um Prestador de serviços.

## Atores

- Primário: Contratador.
- Secundário: Serviço de e-mail.

## Fluxo Principal

1. O Contratador seleciona um Prestador e solicita um orçamento.
2. O sistema solicita os dados do serviço desejado.
3. O Contratador informa o serviço, o local, a descrição e o horário desejado.
4. O Contratador confirma o envio da solicitação.
5. O sistema valida os dados informados.
6. O sistema registra a solicitação de orçamento.
7. O sistema notifica o Prestador por e-mail.
8. O sistema informa ao Contratador que a solicitação foi enviada, e o caso de uso termina.

## Fluxos Alternativos

**Desistência da solicitação**

a) Antes da confirmação no passo 4, o Contratador desiste da solicitação.

b) O caso de uso termina sem registrar a solicitação.

## Fluxos de Exceção

**Dados inválidos ou incompletos**

a) No passo 5, caso os dados informados sejam inválidos ou incompletos, ou a especialidade não seja oferecida pelo Prestador (conforme a RN12), o sistema informa ao Contratador quais dados precisam ser corrigidos.

b) O caso de uso retorna ao passo 3.

## Pré-condições

- O Contratador está autenticado no sistema.
- O Prestador está cadastrado no sistema.

## Resultado (Pós-condições)

A solicitação de orçamento é registrada e permanece aguardando a resposta do Prestador.

## Regras de Negócio

- RN12: A solicitação de orçamento fica vinculada ao contratador que a fez, ao prestador escolhido e a uma especialidade que esse prestador oferece.

## Diagramas relacionados

- [VCP da UC25](../diagramas/vcp/README.md#uc25-solicitar-orçamento)
- [Diagrama de sequência da UC25](../diagramas/sequencia/README.md#uc25-solicitar-orçamento)
- [Diagrama de comunicação da UC25](../diagramas/comunicacao/README.md#uc25-solicitar-orçamento)
