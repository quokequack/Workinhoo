# UC27: Aceitar orçamento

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
6. O sistema verifica se o orçamento está apto para aceite (conforme a RN14 e a RN15).
7. O sistema registra o aceite do orçamento, cria um acordo entre o Contratador e o Prestador (conforme a RN06 e a RN16) e notifica o Prestador.
8. O sistema libera o contato e executa o caso de uso UC28 (Enviar orçamento ao WhatsApp), conforme a RN19, e o caso de uso termina.

## Fluxos Alternativos

**Desistência do aceite**

a) No passo 5, o Contratador opta por não aceitar o orçamento naquele momento.

b) O caso de uso termina sem alterar o orçamento.

## Fluxos de Exceção

**Orçamento indisponível para aceite**

a) No passo 6, caso o orçamento não tenha sido respondido ou já possua uma decisão registrada (conforme a RN15), o sistema informa ao Contratador que o orçamento não pode ser aceito.

b) O caso de uso termina sem alterar o orçamento ou criar um acordo.

## Pré-condições

- O Contratador está autenticado no sistema.
- Existe um orçamento respondido pelo Prestador e aguardando a decisão do Contratador.

## Resultado (Pós-condições)

O orçamento é registrado como aceito, um acordo não finalizado é criado e o Contratador é encaminhado ao WhatsApp do Prestador com as informações do orçamento.

## Regras de Negócio

- RN06: Aceitar um orçamento e criar o acordo acontecem juntos.
- RN14: Só o contratador que fez a solicitação pode aceitar ou recusar o orçamento.
- RN15: Só um orçamento respondido e ainda sem decisão pode ser aceito ou recusado.
- RN16: Cada orçamento aceito origina um único acordo, criado como não finalizado.
- RN19: O contato pelo WhatsApp só é liberado depois que o orçamento é aceito.
- RP06 e RP08 (restrições de escopo): a negociação final ocorre fora do sistema, pelo WhatsApp, sem intermediação financeira da plataforma.

## Diagramas relacionados

- [VCP da UC27](../diagramas/vcp/README.md#uc27-aceitar-orçamento)
- [Diagrama de sequência da UC27](../diagramas/sequencia/README.md#uc27-aceitar-orçamento)
- [Diagrama de comunicação da UC27](../diagramas/comunicacao/README.md#uc27-aceitar-orçamento)
