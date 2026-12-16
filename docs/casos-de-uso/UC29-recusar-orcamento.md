# UC29: Recusar orçamento

## Sumário

O Contratador utiliza o sistema para recusar um orçamento respondido pelo Prestador.

## Atores

- Primário: Contratador.

## Fluxo Principal

1. O Contratador acessa seus orçamentos.
2. O sistema apresenta os orçamentos.
3. O Contratador seleciona um orçamento respondido.
4. O sistema apresenta os dados do orçamento, incluindo o valor e as observações informadas pelo Prestador, quando existentes.
5. O Contratador recusa o orçamento.
6. O sistema verifica se o orçamento está apto para recusa (conforme a RN14 e a RN15).
7. O sistema registra a recusa do orçamento, sem criar um acordo (conforme a RN17), e notifica o Prestador.
8. O sistema informa ao Contratador que o orçamento foi recusado, e o caso de uso termina.

## Fluxos Alternativos

**Desistência da recusa**

a) No passo 5, o Contratador opta por não recusar o orçamento naquele momento.

b) O caso de uso termina sem alterar o orçamento.

## Fluxos de Exceção

**Orçamento indisponível para recusa**

a) No passo 6, caso o orçamento não tenha sido respondido ou já possua uma decisão registrada (conforme a RN15), o sistema informa ao Contratador que o orçamento não pode ser recusado.

b) O caso de uso termina sem alterar o orçamento.

## Pré-condições

- O Contratador está autenticado no sistema.
- Existe um orçamento respondido pelo Prestador e aguardando a decisão do Contratador.

## Resultado (Pós-condições)

O orçamento é registrado como recusado, sem a criação de um acordo.

## Regras de Negócio

- RN14: Só o contratador que fez a solicitação pode aceitar ou recusar o orçamento.
- RN15: Só um orçamento respondido e ainda sem decisão pode ser aceito ou recusado.
- RN17: A recusa de um orçamento não gera acordo.

## Diagramas relacionados

- [VCP da UC29](../diagramas/vcp/README.md#uc29-recusar-orçamento)
- [Diagrama de sequência da UC29](../diagramas/sequencia/README.md#uc29-recusar-orçamento)
- [Diagrama de comunicação da UC29](../diagramas/comunicacao/README.md#uc29-recusar-orçamento)
