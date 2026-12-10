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
| Usar o padrão MVC do Laravel com controladores enxutos | Os controladores apenas recebem a requisição e devolvem a resposta; a lógica de cada caso de uso fica em classes de ação (`Actions`) e serviços (`Services`) |
| Validar a entrada com Form Requests | A validação acontece antes da execução do controlador, e as mensagens de erro ficam junto das regras |
| Notificar por eventos e filas | O registro da solicitação não espera o envio do e-mail: o evento aciona o ouvinte, que coloca a mensagem na fila |
| Manter o vocabulário do domínio em português | Classes, tabelas e rotas usam os termos do negócio (solicitação, orçamento, acordo), o que aproxima o código da especificação |

## Referências

BEZERRA, Eduardo. **Princípios de análise e projeto de sistemas com UML**. 3. ed. Rio de Janeiro: Elsevier, 2015. Cap. 11: Arquitetura do sistema.
