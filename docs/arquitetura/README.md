# Arquitetura do Projeto

Esta seção descreve a arquitetura do Workinhoo, item 3 da AV2 da disciplina Análise e Projeto de Sistemas de Informação. O sistema segue a arquitetura cliente-servidor: o front-end é uma aplicação de página única (SPA) feita com Vue.js, que consome uma API REST feita com Laravel. A API concentra as regras de negócio, a validação dos dados, o acesso ao banco de dados PostgreSQL e o envio de e-mails.

| Artefato | Conteúdo |
|---|---|
| [Diagrama de pacotes](./diagrama-de-pacotes.md) | Pacotes do front-end e da API, com as dependências extraídas do código |
| [Classes e interfaces](./classes-e-interfaces.md) | Hierarquias de classes da API, contratos (interfaces) do framework implementados pelo sistema, classes do módulo de orçamento e interfaces TypeScript do front-end |
| [Padrão MVC e frameworks](./mvc-e-framework.md) | Aplicação do padrão MVC no Laravel e no Vue.js, relação com as categorias BCE e frameworks e bibliotecas utilizados |

## Visão geral

```mermaid
flowchart LR
    U(["Contratador e Prestador"]) --> F["workinhoo-front<br/>SPA Vue.js 3"]
    F -->|"HTTP/JSON (Axios)"| A["workinhoo-api<br/>API REST Laravel 13"]
    A --> B[("PostgreSQL 16")]
    A -->|"fila de e-mails"| E(["Serviço de e-mail"])
    U -.->|"negociação"| W(["WhatsApp"])
```

O repositório principal ([quokequack/Workinhoo](https://github.com/quokequack/Workinhoo)) reúne a API (`workinhoo-api`) e o front-end (`workinhoo-front`) como submódulos do Git, de modo que cada parte tem o seu próprio histórico e o seu próprio processo de integração contínua.

## Decisões de arquitetura

| Decisão | Justificativa |
|---|---|
| Separar front-end e API em aplicações distintas | Permite evoluir a interface e as regras de negócio de forma independente e prepara o front-end para funcionar como PWA (RP01) |
| Usar o padrão MVC do Laravel | Os controladores recebem a requisição e devolvem a resposta. Na maior parte dos módulos, a lógica de cada caso de uso fica em classes de ação (`Actions`) e serviços (`Services`); no processo de orçamento, ela está concentrada no `IntegracaoOrcamentoController` |
| Validar a entrada antes de alterar os dados | Os Form Requests validam a requisição antes da execução do controlador; no processo de orçamento, a validação é feita no início de cada método com `$request->validate` |
| Autorizar com políticas de acesso | As regras sobre quem pode ver, responder ou decidir uma solicitação, alterar um portfólio ou finalizar um acordo ficam nas `Policies`, separadas dos controladores |
| Gravar operações compostas em transação | Aceite e criação do acordo, finalização e recibo, e criação da avaliação são executados em transação, com bloqueio da linha da solicitação, para evitar decisões duplicadas |
| Notificar por eventos, filas e observadores | O registro da solicitação não espera o envio do e-mail: o evento aciona o ouvinte, que coloca a mensagem na fila. As notificações exibidas no sistema são criadas pelos observadores dos modelos, sempre que uma solicitação, um acordo ou uma avaliação muda |
| Manter o vocabulário do domínio em português | Classes, tabelas e rotas usam os termos do negócio (solicitação, orçamento, acordo), o que aproxima o código da especificação |

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 11: Arquitetura do sistema.
