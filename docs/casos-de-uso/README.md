# Detalhamento dos Casos de Uso

Documentação elaborada no contexto da AV2 da disciplina de Análise e Projeto de Sistemas de Informação (APSI), referente à [issue #77](https://github.com/quokequack/Workinhoo/issues/77).

## Objetivo

Detalhar os casos de uso relacionados ao processo de orçamento de serviços do Workinhoo, descrevendo os atores, fluxos principais, fluxos alternativos, fluxos de exceção, pré-condições, pós-condições e regras de negócio.

## Casos de uso documentados

| Identificador | Caso de uso | Ator primário |
| --- | --- | --- |
| UC25 | [Solicitar orçamento](./UC25-solicitar-orcamento.md) | Contratador |
| UC26 | [Responder orçamento](./UC26-responder-orcamento.md) | Prestador |
| UC27 | [Aceitar orçamento](./UC27-aceitar-orcamento.md) | Contratador |
| UC29 | [Recusar orçamento](./UC29-recusar-orcamento.md) | Contratador |

A UC28 (Enviar orçamento ao WhatsApp) é um caso de uso do Sistema, incluído pela UC27, e não foi detalhada nesta entrega.

As regras de negócio citadas nos casos de uso (RN05, RN06, RN12 a RN17, RN19 e RN21) e as restrições de escopo (RP06 e RP08) estão definidas no [documento de requisitos](../requisitos/README.md).

## Realização dos casos de uso

Cada caso de uso principal foi realizado nos diagramas UML da especificação:

| Caso de uso | VCP | Sequência | Comunicação |
| --- | --- | --- | --- |
| UC25 | [VCP da UC25](../diagramas/vcp/README.md#uc25-solicitar-orçamento) | [Sequência da UC25](../diagramas/sequencia/README.md#uc25-solicitar-orçamento) | [Comunicação da UC25](../diagramas/comunicacao/README.md#uc25-solicitar-orçamento) |
| UC26 | [VCP da UC26](../diagramas/vcp/README.md#uc26-responder-orçamento) | [Sequência da UC26](../diagramas/sequencia/README.md#uc26-responder-orçamento) | [Comunicação da UC26](../diagramas/comunicacao/README.md#uc26-responder-orçamento) |
| UC27 | [VCP da UC27](../diagramas/vcp/README.md#uc27-aceitar-orçamento) | [Sequência da UC27](../diagramas/sequencia/README.md#uc27-aceitar-orçamento) | [Comunicação da UC27](../diagramas/comunicacao/README.md#uc27-aceitar-orçamento) |
| UC29 | [VCP da UC29](../diagramas/vcp/README.md#uc29-recusar-orçamento) | [Sequência da UC29](../diagramas/sequencia/README.md#uc29-recusar-orçamento) | [Comunicação da UC29](../diagramas/comunicacao/README.md#uc29-recusar-orçamento) |

## Escopo

Os casos de uso selecionados contemplam o processo de orçamento, desde a solicitação realizada pelo Contratador até o aceite ou a recusa da resposta fornecida pelo Prestador.

Os quatro casos de uso estão implementados na API e no front-end. A descrição foi conferida com o código em 16/12/2026. O Contratador também pode cancelar uma solicitação ainda sem decisão (RF33), o que encerra o processo antes do aceite ou da recusa.

## Referências

- [Escopo do projeto](https://github.com/quokequack/Workinhoo/wiki/Escopo-do-projeto)
- [Diagrama de Casos de Uso (Discussion #20)](https://github.com/quokequack/Workinhoo/discussions/20)
- [User Stories e Jobs to be Done (Discussion #21)](https://github.com/quokequack/Workinhoo/discussions/21)
- [Diagrama de Atividades](../diagramas/atividade/README.md)
- [Diagramas UML da especificação](../diagramas/README.md)
- [Documento de requisitos](../requisitos/README.md)
- [Issue #77: Detalhamento dos casos de uso](https://github.com/quokequack/Workinhoo/issues/77)

## Observação

As regras de negócio dos casos de uso foram compatibilizadas com o documento de requisitos (issue #76).
