# Documento de Requisitos do Workinhoo

Artefato da issue [#76](https://github.com/quokequack/Workinhoo/issues/76), milestone APSI. Lista os requisitos funcionais e não funcionais (de produto, organizacionais e externos), as restrições de escopo e as regras de negócio do Workinhoo, e informa a situação de cada um em relação ao código existente.

## 1. Objetivo e escopo

O Workinhoo é um PWA de marketplace que aproxima prestadores de serviços informais (costureiras, pedreiros, pintores, eletricistas, tatuadores, reforço escolar e outros) de pessoas que precisam desses serviços, na comunidade local de Alagoas. O sistema funciona como vitrine, ponte de contato e registro básico de interações. Não há intermediação financeira: a negociação final acontece no WhatsApp.

Este documento serve de base para os [casos de uso](../casos-de-uso/README.md) (issue #77), para o [diagrama de atividades](../diagramas/atividade/README.md) (issue #78), para os demais [diagramas UML](../diagramas/README.md) e para o planejamento das próximas entregas.

## 2. Como ler este documento

### Tipos de requisito

| Tipo | Sigla | O que descreve |
|---|---|---|
| Funcional | RF | O que o sistema deve fazer. Escrito do ponto de vista do ator que o utiliza. |
| Não funcional de produto | RNF, RP | Especifica ou restringe o comportamento do software: usabilidade, desempenho, segurança, confiabilidade e portabilidade, sempre com uma métrica ou forma de verificação. |
| Não funcional organizacional | RNF, RP | Vem das políticas e dos procedimentos da equipe: linguagem, frameworks, ambiente de execução e processo de desenvolvimento. |
| Não funcional externo | RNF | Vem de fatores externos ao sistema, como leis e normas. |
| Restrição de escopo | RP | Limite do produto definido no escopo do projeto. |
| Regra de negócio | RN | Regra do domínio que vale para vários requisitos e casos de uso. |

A divisão dos requisitos não funcionais em de produto, organizacionais e externos segue Sommerville (2011), como no material da disciplina (OLIVEIRA, 2026). Os IDs RP da primeira versão foram mantidos para não quebrar referências.

### Prioridade

| Prioridade | Critério |
|---|---|
| Alta | Indispensável ao fluxo central: cadastro, busca, orçamento e acordo. |
| Média | Importante, mas o fluxo central funciona sem ela. |
| Baixa | Desejável, sem impacto no fluxo central. |

### Situação

| Situação | Significado |
|---|---|
| Implementado | Existe no código e funciona de ponta a ponta no que se aplica. |
| Parcial | Existe em uma camada (API ou front) ou de forma incompleta. |
| Planejado | Previsto no escopo, sem código. |
| A verificar | Meta de requisito não funcional ainda não medida. |
| Vigente | Restrição de escopo que vale por definição, sem nada a implementar. |

### Qualidade dos requisitos

Cada requisito deve ser correto, preciso, completo, consistente e verificável (VALENTE, 2020). Por isso os RF descrevem comportamentos observáveis e os RNF trazem métrica e forma de verificação. As metas numéricas dos RNF são propostas e podem ser ajustadas pela equipe.

## 3. Perfis de usuário

Os nomes seguem as raias do [diagrama de atividades](../diagramas/atividade/README.md) e a página Escopo do Projeto da wiki.

| Ator | Descrição |
|---|---|
| Visitante | Pessoa sem login. Acessa a página inicial, o cadastro, o login e a recuperação de senha. |
| Contratador | Usuário autenticado que busca prestadores e solicita orçamentos. |
| Prestador | Usuário autenticado que oferece serviços (campo `is_prestador`). |
| Sistema | Ações automáticas: e-mails, registro de acordo, recibo e ranking. |

## 4. Requisitos funcionais

A situação de cada requisito foi conferida no código da branch `main` da API e do front-end em 16/12/2026. A coluna UC indica os casos de uso do catálogo da equipe ([Discussion #20](https://github.com/quokequack/Workinhoo/discussions/20)) ligados a cada requisito. Os critérios para validar cada requisito estão na seção 4.7.

### 4.1 Conta e acesso

| ID | Requisito | Ator | Prior. | Situação | UC | Referência atual |
|---|---|---|---|---|---|---|
| RF01 | Cadastrar-se informando nome, e-mail, telefone, senha e foto de perfil. | Visitante | Alta | Implementado | UC01 | `POST /api/signup`; `CadastrarView` (etapa 1) |
| RF02 | Cadastrar-se também como prestador (passo 2): descrição, Instagram (opcional), cidade, especialidades, bairros atendidos ou cidade toda e localização-base (opcional). | Visitante | Alta | Implementado | UC03 | `POST /api/signup` (bloco `prestador`); `EtapaServicos` e `ModalLocalizacaoMapa` |
| RF03 | Passar a prestar serviços depois do cadastro, por um botão no cabeçalho que leva ao passo 2. | Contratador | Média | Implementado | UC04 | `POST /api/prestadores` (`TornaPrestadorController`); `TornarPrestadorView` |
| RF04 | Entrar com e-mail e senha e manter a sessão. | Visitante | Alta | Implementado | UC02 | `POST /api/auth/login`, `GET /api/auth/me`; `EntrarView`, store `auth` |
| RF05 | Sair da conta. | Contratador, Prestador | Alta | Implementado | Fora do catálogo | `POST /api/auth/logout`; opção "Sair" do menu da área logada |
| RF06 | Recuperar a senha por código enviado ao e-mail. | Visitante | Alta | Implementado | Fora do catálogo | `/recuperar-senha/*`; `RecuperarSenhaView` |
| RF07 | Confirmar o e-mail por código. | Contratador, Prestador | Média | Implementado | Fora do catálogo | `POST /api/auth/email/verificacao` e `/verificar`; seção de e-mail da `ConfiguracoesView`. O login não exige o e-mail confirmado |
| RF35 | Gerenciar a própria conta: alterar nome, telefone, e-mail, foto e senha e excluir a conta. | Contratador, Prestador | Média | Implementado | Fora do catálogo | Rotas de `/api/perfil` (`PerfilController`); `ConfiguracoesView` |

### 4.2 Localização

| ID | Requisito | Ator | Prior. | Situação | UC | Referência atual |
|---|---|---|---|---|---|---|
| RF08 | Escolher cidade e bairros em listas encadeadas, a partir de uma base de localidades importada do IBGE. | Visitante, Prestador | Alta | Implementado | UC03, UC09 | `GET /api/cidades`, `GET /api/bairros`; comandos `CargaCidades` e `CargaBairros` |

### 4.3 Perfil e portfólio do prestador

| ID | Requisito | Ator | Prior. | Situação | UC | Referência atual |
|---|---|---|---|---|---|---|
| RF09 | Consultar o perfil público do prestador: sobre, especialidades, área atendida, portfólio e avaliações. | Contratador | Alta | Implementado | UC22 | `GET /api/prestadores/{prestador}` (`PerfilPrestadorResource`); `PrestadorView` com as abas Sobre, Portfólio e Avaliações |
| RF10 | Listar e visualizar os itens do portfólio de um prestador. | Contratador | Média | Implementado | UC23 | `GET /api/prestadores/{prestador}/portfolios`; `AbaPortfolio` e `ModalImagemPortfolio` |
| RF11 | Gerenciar o próprio portfólio: adicionar item (descrição e foto ou vídeo), editar a descrição, trocar ou remover a mídia e excluir o item. | Prestador | Média | Implementado | UC14 a UC16 | Rotas de `portfolios` com autenticação e `PortfolioPolicy`; `GerenciarPortfolio` e `ModalItemPortfolio` em `/perfil` |
| RF12 | Editar os dados do próprio perfil: descrição, Instagram, especialidades, bairros e localização-base. | Prestador | Média | Implementado | UC05, UC06, UC09 | `PUT /api/perfil/prestador`; `FormPerfilProfissional` em `/perfil` |
| RF13 | Definir categorias dentro de cada especialidade, cada uma com preço próprio (ex.: tatuagem com flash e blackwork). | Prestador | Baixa | Implementado | UC07, UC08 | `PUT /api/perfil/prestador/servicos` (`servicos` e `preco_base` em `prestador_especialidades`); `GerenciarServicos` |
| RF14 | Informar preços de referência (hora, diária, quinzena, mês), serviços extras e formas de pagamento aceitas, apenas como informação. | Prestador | Baixa | Implementado | UC10, UC11, UC13 | Colunas `precos_referencia`, `extras` e `formas_pagamento` de `prestadores`; `GerenciarServicos` e `AbaSobre` |
| RF15 | Ser direcionado ao próprio perfil após o login. | Prestador | Média | Parcial | UC02 | O login leva a `/inicio`, que mostra ao prestador a sua tela inicial (`InicioPrestadorView`); o perfil fica em `/perfil` |

### 4.4 Busca e descoberta

| ID | Requisito | Ator | Prior. | Situação | UC | Referência atual |
|---|---|---|---|---|---|---|
| RF16 | Navegar por categorias de serviço (especialidades). | Contratador | Média | Implementado | Fora do catálogo | `GET /api/categorias-servicos`; `CategoriasView` e `CategoriaView` |
| RF17 | Buscar prestadores por serviço e por CEP, bairro ou cidade. | Contratador | Alta | Parcial | UC18, UC19, UC40 | `GET /api/prestadores` aceita serviço, cidade, bairro e CEP (`ViaCepClient`); a `BuscarView` ainda não tem campo de CEP |
| RF18 | Buscar prestadores "perto de mim": identificar o bairro do usuário pelo GPS (centroide mais próximo, fórmula de Haversine) e listar quem atende o bairro ou a cidade toda, ordenados pela distância da localização-base. | Contratador | Alta | Implementado | UC20, UC24, UC39 | `GET /api/bairros/proximo` e `GET /api/prestadores` com latitude e longitude (`BuscaPrestadores`, ordenação por `distancia_km`); botão de localização da `BuscarView` |
| RF19 | Exibir o Top 10 de prestadores por serviço, com base nas avaliações. | Contratador | Média | Implementado | UC21, UC37 | `GET /api/prestadores/top-10` e `GET /api/prestadores/destaques`; ranking da `BuscarView` e destaques da tela inicial |

### 4.5 Orçamento e contratação

Esta seção corresponde ao "simulador de orçamento" e ao fechamento do serviço descritos no escopo, e ao processo do diagrama de atividades da issue #78.

| ID | Requisito | Ator | Prior. | Situação | UC | Referência atual |
|---|---|---|---|---|---|---|
| RF20 | Solicitar orçamento a um prestador, informando a especialidade, a descrição do trabalho, o local e a faixa de horário. | Contratador | Alta | Implementado | UC25 | `POST /api/orcamentos/nova-solicitacao` (`IntegracaoOrcamentoController@criar`), com local, faixas de horário e anexos; `ModalSolicitarOrcamento`, que aceita até 4 fotos |
| RF21 | Notificar o prestador por e-mail quando receber uma solicitação. | Sistema | Alta | Implementado | UC25 | `NovaSolicitacaoOrcamentoEvent` (e-mail em fila) e notificação `nova-solicitacao` (`SolicitacaoObserver`) |
| RF22 | Responder à solicitação com valor (maior que zero) e observação opcional. | Prestador | Alta | Implementado | UC26 | `POST /api/orcamentos/nova-resposta` (`IntegracaoOrcamentoController@responder`); `ModalResponderSolicitacao` |
| RF23 | Notificar o contratador por e-mail quando houver resposta. | Sistema | Alta | Implementado | UC26 | `RespostaSolicitacaoOrcamentoEvent` (e-mail em fila) e notificação `orcamento-recebido` |
| RF24 | Aceitar ou recusar o orçamento recebido. | Contratador | Alta | Implementado | UC27, UC29 | `POST /api/orcamentos/aceitar/{id}` e `PUT /api/orcamentos/recusar/{id}`; botões da `SolicitacaoView` |
| RF25 | Registrar um acordo entre as partes quando o orçamento é aceito. | Sistema | Alta | Implementado | UC27, UC33 | `IntegracaoOrcamentoController@aceitar` (transação com `lockForUpdate`); tabela `acordos` |
| RF26 | Encaminhar o contratador ao WhatsApp do prestador com o resumo do orçamento aceito. | Sistema | Alta | Parcial | UC28, UC41 | `GET /api/orcamentos/redirect/{id}`; o link `wa.me` leva a descrição do serviço, mas não o valor nem as condições do orçamento |
| RF27 | Acompanhar as próprias solicitações e acordos com o status de cada um. | Contratador, Prestador | Média | Implementado | Fora do catálogo | `GET /api/orcamentos` (filtro `papel`) e `StatusSolicitacao`; `SolicitacoesView` e `CartaoSolicitacao` |
| RF28 | Marcar o serviço como finalizado. | Prestador | Alta | Implementado | UC30 | `POST /api/orcamentos/finalizar/{id}`; botão da `SolicitacaoView` |
| RF29 | Gerar automaticamente o recibo ao finalizar, com partes envolvidas, serviço, valor acordado e data de conclusão, e disponibilizá-lo ao contratador. | Sistema | Média | Implementado | UC31, UC32 | Recibo criado ao finalizar (tabela `recibos`); `GET /api/recibos/{recibo}`; `ReciboView` |
| RF33 | Cancelar uma solicitação de orçamento enquanto ela não foi aceita nem recusada. | Contratador | Média | Implementado | Fora do catálogo | `PUT /api/orcamentos/cancelar/{id}`; botão da `SolicitacaoView`; notificação `solicitacao-cancelada` |

### 4.6 Avaliações e notificações

| ID | Requisito | Ator | Prior. | Situação | UC | Referência atual |
|---|---|---|---|---|---|---|
| RF30 | Avaliar mutuamente contratador e prestador após a finalização do serviço, com nota e comentário. | Contratador, Prestador | Média | Implementado | UC34, UC35 | `POST /api/avaliacoes` (`CriaAvaliacao`), com nota, texto e etiquetas; `ModalAvaliarPrestador` |
| RF31 | Exibir as avaliações e a nota média no perfil do prestador. | Contratador | Média | Implementado | UC38 | `PerfilPrestadorResource` (média e quantidade); `AbaAvaliacoes` e `ResumoAvaliacoes` |
| RF32 | Registrar as interações e lembrar as partes de avaliar após o serviço. | Sistema | Baixa | Implementado | UC36, UC43 | Notificações `servico-concluido` e `avaliar` (`AcordoObserver`, `NotificacoesService`); `GET /api/prestadores/{prestador}/avaliacao-pendente` |
| RF34 | Receber notificações no sistema sobre solicitações, respostas, decisões, conclusão do serviço e avaliações, e marcá-las como lidas. | Contratador, Prestador | Média | Implementado | Fora do catálogo | `GET /api/notificacoes` e `PUT /api/notificacoes/lidas`; `SinoNotificacoes` |

### 4.7 Como validar os requisitos funcionais

Critério de aceitação de cada requisito funcional, como na coluna "Como validar / testar" da planilha de levantamento de requisitos da disciplina. Os critérios das funcionalidades que já existem servem de base para os testes em Pest da issue #79.

| ID | Como validar / testar |
|---|---|
| RF01 | Cadastrar um usuário com dados válidos e conferir o registro e o login; repetir com e-mail já cadastrado e com foto em formato inválido e conferir a rejeição. |
| RF02 | Cadastrar um prestador com especialidades e bairros e conferir os vínculos gravados; repetir sem especialidade e sem bairro (e sem "cidade toda") e conferir a rejeição. |
| RF03 | Com um contratador logado, abrir "Tornar-se prestador", preencher os dados profissionais e conferir que a conta passa a ser de prestador. |
| RF04 | Entrar com credenciais válidas e conferir a sessão em `GET /api/auth/me`; com senha errada, conferir a recusa. |
| RF05 | Sair da conta e conferir que `GET /api/auth/me` passa a responder 401. |
| RF06 | Pedir o código, informar o código recebido e trocar a senha; conferir o login com a nova senha e a recusa de código inválido ou expirado. |
| RF07 | Na tela de configurações, pedir o código de confirmação, informá-lo e conferir o preenchimento de `email_verified_at`; com código inválido, conferir a recusa. |
| RF08 | Escolher uma cidade de AL e conferir que a lista traz só os bairros ativos dessa cidade. |
| RF09 | Abrir o perfil de um prestador e conferir que sobre, especialidades, área atendida, portfólio e avaliações vêm da API e batem com o cadastro. |
| RF10 | Listar o portfólio de um prestador e abrir um item, conferindo mídia e descrição. |
| RF11 | Como prestador, adicionar, editar, trocar a mídia e excluir um item do próprio portfólio; como outro usuário, tentar o mesmo e conferir a resposta 403. |
| RF12 | Editar descrição, Instagram, especialidades, bairros e localização-base e conferir os novos dados no perfil público. |
| RF13 | Criar duas categorias com preços diferentes em uma especialidade e conferir a exibição no perfil. |
| RF14 | Informar preços de referência, serviços extras e formas de pagamento e conferir que aparecem no perfil apenas como informação. |
| RF15 | Entrar como prestador e conferir que a tela inicial exibida é a do prestador, com acesso direto ao perfil. |
| RF16 | Conferir que as categorias exibidas vêm de `GET /api/categorias-servicos` e que cada uma filtra os prestadores. |
| RF17 | Buscar por serviço com CEP, bairro e cidade e conferir que só aparecem prestadores daquele serviço que atendem a região. |
| RF18 | Simular uma posição de GPS e conferir o bairro identificado e a ordenação pela distância da localização-base. |
| RF19 | Com avaliações cadastradas, conferir que o Top 10 de cada serviço segue a ordem das notas. |
| RF20 | Enviar uma solicitação completa e conferir o registro com o contratador logado, o prestador, a especialidade, o local e o horário; sem descrição, conferir a rejeição. |
| RF21 | Criar uma solicitação e conferir que um e-mail para o prestador entrou na fila (`Mail::fake`). |
| RF22 | Responder com valor positivo, com e sem observação, e conferir o registro; com valor zero, negativo ou vazio, conferir a rejeição. |
| RF23 | Responder uma solicitação e conferir que um e-mail para o contratador entrou na fila (`Mail::fake`). |
| RF24 | Aceitar e recusar orçamentos respondidos e conferir o campo `aceito`; tentar decidir um orçamento sem resposta ou já decidido e conferir a rejeição. |
| RF25 | Aceitar um orçamento e conferir que foi criado exatamente um acordo não finalizado; simular falha na criação do acordo e conferir que o aceite foi desfeito. |
| RF26 | Aceitar um orçamento e conferir que o link gerado usa o telefone do prestador com 55 e traz o resumo do orçamento. |
| RF27 | Com solicitações e acordos em situações diferentes, conferir a lista e o status exibidos para cada parte. |
| RF28 | Como prestador do acordo, marcar o serviço como finalizado e conferir o campo `finalizado`; como terceiro, conferir a resposta 403. |
| RF29 | Finalizar um acordo e conferir o recibo com partes, serviço, valor e data de conclusão, visível para o contratador. |
| RF30 | Depois da finalização, avaliar pelas duas partes e conferir o registro; antes da finalização, conferir a recusa. |
| RF31 | Com avaliações registradas, conferir no perfil a lista de avaliações e a nota média calculada. |
| RF32 | Finalizar um serviço e conferir que as duas partes recebem o lembrete para avaliar. |
| RF33 | Cancelar uma solicitação aberta e conferir o status "cancelada"; tentar cancelar uma solicitação já decidida e conferir a rejeição. |
| RF34 | Executar cada etapa do orçamento e conferir a notificação gerada para a outra parte; marcar como lidas e conferir `lida_em`. |
| RF35 | Alterar nome, e-mail, foto e senha e conferir os novos dados; excluir a conta e conferir que o login deixa de funcionar. |

## 5. Requisitos não funcionais

Seguem a classificação de Sommerville (2011) adotada no material da disciplina (OLIVEIRA, 2026): requisitos de produto, que especificam ou restringem o comportamento do software; requisitos organizacionais, que vêm das políticas e dos procedimentos da equipe; e requisitos externos, que vêm de fatores externos ao sistema, como leis.

### 5.1 Requisitos de produto

| ID | Categoria | Requisito e métrica | Verificação | Situação |
|---|---|---|---|---|
| RNF01 | Usabilidade | Os fluxos de cadastro, busca e solicitação de orçamento são concluídos sem ajuda por ao menos 80% dos participantes, em até 3 minutos cada, em teste com público de baixo letramento digital. | Teste de usabilidade com usuários | A verificar |
| RNF02 | Acessibilidade | Interface em português (pt-BR), com textos simples e contraste mínimo de 4,5:1 em textos comuns (WCAG 2.1 AA). | Auditoria de acessibilidade (ex.: Lighthouse) | A verificar |
| RNF03 | Responsividade | Todas as telas funcionam de 360 px de largura até desktop, sem rolagem horizontal. | Inspeção nas larguras 360, 768 e 1280 px | A verificar |
| RNF04 | Portabilidade | Funciona nas duas últimas versões estáveis de Chrome, Edge, Firefox e Safari, em Android e iOS. | Teste manual por navegador | A verificar |
| RNF05 | Desempenho | 95% das respostas da API em até 1 segundo, exceto envio de arquivos, com 50 usuários simultâneos. | Teste de carga | A verificar |
| RNF06 | Desempenho | Maior elemento da página inicial (LCP) em até 2,5 segundos em conexão 4G simulada. | Lighthouse | A verificar |
| RNF07 | Desempenho | A busca "perto de mim" responde em até 2 segundos. | Teste de carga na busca | A verificar |
| RNF08 | Segurança | Autenticação por sessão com cookie HTTP-only e proteção CSRF (Laravel Sanctum). Senhas e códigos de verificação armazenados apenas com hash. | Inspeção do código e testes de login | Implementado |
| RNF09 | Segurança | Todo endpoint que altera dados ou expõe dados de usuários exige autenticação, e as ações sobre um recurso só podem ser feitas por quem participa dele. | Testes de feature: sem login retorna 401; terceiro retorna 403 (`PrestadorOrcamentoPolicy`, `PortfolioPolicy`, `AcordoPolicy`) | Implementado |
| RNF10 | Segurança | Códigos de verificação e de recuperação de senha expiram em 15 minutos. | Teste de integração com relógio simulado (pendente, issue #79) | Implementado |
| RNF11 | Segurança | Envio de arquivos aceita só os tipos e tamanhos previstos (foto de perfil: jpeg, jpg e png; portfólio: jpg, jpeg, png, webp e mp4, até 10 MB). | Testes de validação | Implementado |
| RNF13 | Disponibilidade | 99% de disponibilidade mensal em produção. | Monitoramento de disponibilidade | A verificar |
| RNF14 | Confiabilidade | Operações compostas (cadastro de usuário e prestador; aceite e criação do acordo) executam em transação: ou concluem por inteiro ou não alteram nada. | Testes de integração | Implementado |
| RNF15 | Desempenho | Envio de e-mails em fila, sem bloquear a resposta da requisição. | Inspeção do código (`Mail::queue`) | Implementado |
| RNF18 | Interoperabilidade | Contato com o prestador por link `wa.me`, sem API paga do WhatsApp. | Inspeção | Implementado |
| RP01 | Portabilidade | O produto é um PWA: instalável no dispositivo e responsivo em diferentes navegadores e sistemas. | Auditoria PWA do Lighthouse; hoje o front ainda não tem manifesto nem service worker | Planejado |

### 5.2 Requisitos organizacionais

| ID | Categoria | Requisito | Verificação | Situação |
|---|---|---|---|---|
| RNF16 | Desenvolvimento | O back-end só recebe código que passa em Pint, PHPStan (nível 5) e testes Pest no CI. O front deve passar em ESLint, oxlint e `vue-tsc`. | Execução do CI | Parcial |
| RNF17 | Desenvolvimento | A API tem documentação gerada a partir do código (Scramble). | Inspeção | Implementado |
| RP02 | Desenvolvimento | O back-end usa Laravel (PHP) e PostgreSQL. | Inspeção do `workinhoo-api` | Implementado |
| RP03 | Desenvolvimento | O front-end usa Vue 3 e TypeScript (Vite, Pinia e Vue Router). | Inspeção do `workinhoo-front` | Implementado |
| RP04 | Desenvolvimento | A arquitetura é uma SPA que consome uma API REST em JSON. Os repositórios `workinhoo-api` e `workinhoo-front` são submódulos do repositório principal. | Inspeção do `.gitmodules` | Implementado |
| RP05 | Ambiental | O produto roda em contêineres Docker (PHP-FPM, Nginx e PostgreSQL 16 na API; Caddy no front), com as migrações executadas na inicialização da API. | Inspeção de `docker-compose.yml`, `Dockerfile` e `Caddyfile` | Implementado |

### 5.3 Requisitos externos

| ID | Categoria | Requisito e métrica | Verificação | Situação |
|---|---|---|---|---|
| RNF12 | Legal (privacidade) | Dados pessoais tratados conforme a LGPD (Lei nº 13.709/2018): coletar só o necessário, informar a finalidade e permitir a exclusão da conta. | Revisão com a equipe; a exclusão da conta existe (`DELETE /api/perfil`) | Parcial |

## 6. Restrições de escopo e regras de negócio

### 6.1 Restrições de escopo

| ID | Restrição | Situação | Observação |
|---|---|---|---|
| RP06 | Não há intermediação financeira: sem processamento de pagamentos, controle de fluxo de caixa ou gestão formal de contratos. | Vigente | Escopo do projeto (wiki) |
| RP07 | Não há rastreamento de serviços em andamento além do vínculo entre contratador e prestador (o acordo). | Vigente | Escopo do projeto (wiki) |
| RP08 | A comunicação e a negociação final ocorrem fora do sistema, pelo WhatsApp. Não há chat interno. | Vigente | RF26 |
| RP09 | O foco inicial é a comunidade de Alagoas. | Implementado | O cadastro lista cidades de AL (`uf=al`) |

### 6.2 Regras de negócio

As regras RN12 a RN17 vêm dos casos de uso detalhados na issue #77 ([docs/casos-de-uso](../casos-de-uso/README.md)). As regras RN18 a RN21 foram incluídas a partir do comportamento implementado na API.

| ID | Regra | Situação |
|---|---|---|
| RN01 | O e-mail é único por usuário. | Implementado |
| RN02 | O prestador informa cidade e ao menos uma especialidade, e atende a cidade toda ou ao menos um bairro. | Implementado |
| RN03 | Quem atende a cidade toda é guardado com um indicador (`atende_cidade_toda`), e não com a lista de bairros, para ser encontrado também nos bairros que forem criados depois. | Implementado |
| RN04 | Cada bairro é representado por um ponto central (latitude e longitude), sem polígonos, e pode ser ativado ou desativado. | Implementado |
| RN05 | O valor de um orçamento é maior que zero. | Implementado |
| RN06 | Aceitar um orçamento e criar o acordo acontecem juntos. | Implementado |
| RN07 | Só o prestador dono do portfólio pode editar ou excluir seus itens. | Implementado |
| RN08 | O telefone do prestador é convertido ao formato internacional (+55) para montar o link do WhatsApp. | Implementado |
| RN09 | O recibo só é gerado depois que o prestador marca o serviço como finalizado. | Implementado |
| RN10 | A avaliação ocorre depois da finalização, é feita pelas duas partes e alimenta o ranking Top 10 por serviço. | Implementado |
| RN11 | Entre prestadores que atendem o mesmo bairro, a busca ordena pela distância entre a localização-base e o usuário. Avaliação e tempo de resposta podem entrar como critérios futuros. | Implementado |
| RN12 | A solicitação de orçamento fica vinculada ao contratador que a fez, ao prestador escolhido e a uma especialidade que esse prestador oferece. | Implementado |
| RN13 | Só o prestador destinatário da solicitação pode respondê-la. | Implementado |
| RN14 | Só o contratador que fez a solicitação pode aceitar ou recusar o orçamento. | Implementado |
| RN15 | Só um orçamento respondido e ainda sem decisão pode ser aceito ou recusado. | Implementado |
| RN16 | Cada orçamento aceito origina um único acordo, criado como não finalizado. | Implementado |
| RN17 | A recusa de um orçamento não gera acordo. | Implementado |
| RN18 | Só o contratador pode cancelar a solicitação, e apenas enquanto ela não foi aceita, recusada ou concluída. | Implementado |
| RN19 | O contato pelo WhatsApp só é liberado depois que o orçamento é aceito. | Implementado |
| RN20 | Cada parte avalia um mesmo serviço uma única vez. | Implementado |
| RN21 | O prestador não pode solicitar orçamento a si mesmo. | Implementado |

## 7. Como manter este documento

1. Edite este `README.md` quando um requisito mudar ou quando a situação mudar no código.
2. Mantenha os IDs. Requisito removido continua na tabela, marcado como descartado, para não quebrar referências.
3. Faça o commit no padrão do Guia de Commits, por exemplo `docs: atualiza documento de requisitos`, citando a issue no corpo da mensagem.

## Referências

OLIVEIRA, Augusto Cesar Melo de. **Engenharia de Requisitos**. Maceió: IFAL, 2026. Material da disciplina Análise e Projeto de Sistemas de Informação.

SOMMERVILLE, Ian. **Engenharia de software**. 9. ed. São Paulo: Pearson Prentice Hall, 2011.

VALENTE, Marco Tulio. **Engenharia de software moderna**: princípios e práticas para desenvolvimento de software com produtividade. [S. l.]: Independente, 2020. Cap. 3: Requisitos. Disponível em: https://engsoftmoderna.info/cap3.html. Acesso em: 10 dez. 2026.

WORKINHOO. **Escopo do projeto**. GitHub, 2026. Disponível em: https://github.com/quokequack/Workinhoo/wiki/Escopo-do-projeto.

WORKINHOO. **Modelo de localização**. GitHub, 2026. Disponível em: https://github.com/quokequack/Workinhoo/wiki/Modelo-de-localiza%C3%A7%C3%A3o.

WORKINHOO. **workinhoo-api**. GitHub, 2026. Disponível em: https://github.com/igorrochap/workinhoo-api.

WORKINHOO. **workinhoo-front**. GitHub, 2026. Disponível em: https://github.com/igorrochap/workinhoo-front.
