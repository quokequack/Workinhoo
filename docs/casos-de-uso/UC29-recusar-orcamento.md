# UC29 — Recusar orçamento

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
6. O sistema verifica se o orçamento está apto para recusa.
7. O sistema registra a recusa do orçamento.
8. O sistema informa ao Contratador que o orçamento foi recusado, e o caso de uso termina.

## Fluxos Alternativos

**Desistência da recusa**

a) No passo 5, o Contratador opta por não recusar o orçamento naquele momento.

b) O caso de uso termina sem alterar o orçamento.

## Fluxos de Exceção

**Orçamento indisponível para recusa**

a) No passo 6, caso o orçamento não tenha sido respondido ou já possua uma decisão registrada, o sistema informa ao Contratador que o orçamento não pode ser recusado.

b) O caso de uso termina sem alterar o orçamento.

## Pré-condições

- O Contratador está autenticado no sistema.
- Existe uma solicitação de orçamento associada ao Contratador.

## Resultado (Pós-condições)

O orçamento é registrado como recusado, sem a criação de um acordo.

## Regras de Negócio

- Somente o Contratador responsável pela solicitação pode recusar o orçamento.
- Somente orçamentos respondidos e aguardando decisão podem ser recusados.
- A recusa do orçamento não gera um acordo.
