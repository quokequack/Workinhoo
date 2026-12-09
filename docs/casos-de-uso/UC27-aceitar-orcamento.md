# UC27 — Aceitar orçamento

## Sumário

O Contratador utiliza o sistema para aceitar um orçamento respondido pelo Prestador e prosseguir com a negociação pelo WhatsApp.

## Atores

- Primário: Contratador.
- Secundário: WhatsApp.

## Fluxo Principal

1. O Contratador acessa seus orçamentos.
2. O sistema apresenta os orçamentos.
3. O Contratador seleciona um orçamento respondido.
4. O sistema apresenta os dados do orçamento, incluindo o valor e as observações informadas pelo Prestador, quando existentes.
5. O Contratador aceita o orçamento.
6. O sistema verifica se o orçamento está apto para aceite.
7. O sistema registra o aceite do orçamento e cria um acordo entre o Contratador e o Prestador.
8. O sistema executa o caso de uso UC28 — Enviar orçamento ao WhatsApp, e o caso de uso termina.

## Fluxos Alternativos

**Desistência do aceite**

a) No passo 5, o Contratador opta por não aceitar o orçamento naquele momento.

b) O caso de uso termina sem alterar o orçamento.

## Fluxos de Exceção

**Orçamento indisponível para aceite**

a) No passo 6, caso o orçamento não tenha sido respondido ou já possua uma decisão registrada, o sistema informa ao Contratador que o orçamento não pode ser aceito.

b) O caso de uso termina sem alterar o orçamento ou criar um acordo.

## Pré-condições

- O Contratador está autenticado no sistema.
- Existe uma solicitação de orçamento associada ao Contratador.

## Resultado (Pós-condições)

O orçamento é registrado como aceito, um acordo não finalizado é criado e o Contratador é encaminhado ao WhatsApp do Prestador com as informações do orçamento.

## Regras de Negócio

- Somente o Contratador responsável pela solicitação pode aceitar o orçamento.
- Somente orçamentos respondidos e aguardando decisão podem ser aceitos.
- Cada orçamento aceito deve originar apenas um acordo.
- O acordo é criado como não finalizado.
- A negociação final ocorre fora do sistema, pelo WhatsApp, sem intermediação financeira da plataforma.
