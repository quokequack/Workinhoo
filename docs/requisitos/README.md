# Documento de Requisitos do Workinhoo

Artefato da issue [#76](https://github.com/quokequack/Workinhoo/issues/76), milestone APSI. Lista os requisitos funcionais, não funcionais e de produto do Workinhoo e informa a situação de cada um em relação ao código existente.

## 1. Objetivo e escopo

O Workinhoo é um PWA de marketplace que aproxima prestadores de serviços informais (costureiras, pedreiros, pintores, eletricistas, tatuadores, reforço escolar e outros) de pessoas que precisam desses serviços, na comunidade local de Alagoas. O sistema funciona como vitrine, ponte de contato e registro básico de interações. Não há intermediação financeira: a negociação final acontece no WhatsApp.

Este documento serve de base para os casos de uso (issue #77), para o diagrama de atividades (issue #78) e para o planejamento das próximas entregas.

## 2. Como ler este documento

### Tipos de requisito

| Tipo | Sigla | O que descreve |
|---|---|---|
| Funcional | RF | O que o sistema deve fazer. Escrito do ponto de vista do ator que o utiliza. |
| Não funcional | RNF | Restrições de qualidade (usabilidade, desempenho, segurança etc.), sempre com uma métrica ou forma de verificação. |
| De produto | RP | Características do produto como um todo, independentes de uma função: plataforma, tecnologia, escopo e limites. |
| Regra de negócio | RN | Regras do domínio que valem para vários requisitos. Ficam junto dos requisitos de produto. |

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

### 4.1 Conta e acesso

| ID | Requisito | Ator | Prior. | Situação | Referência atual |
|---|---|---|---|---|---|
| RF01 | Cadastrar-se informando nome, e-mail, telefone, senha e foto de perfil. | Visitante | Alta | Implementado | `POST /api/signup`; `RegisterView` (passo 1) |
| RF02 | Cadastrar-se também como prestador (passo 2): descrição, Instagram (opcional), cidade, especialidades, bairros atendidos ou cidade toda e localização-base (opcional). | Visitante | Alta | Implementado | `POST /api/signup` (bloco `prestador`); `StepServicos` |
| RF03 | Passar a prestar serviços depois do cadastro, por um botão no cabeçalho que leva ao passo 2. | Contratador | Média | Planejado | Não há endpoint para tornar prestador um usuário existente |
| RF04 | Entrar com e-mail e senha e manter a sessão. | Visitante | Alta | Implementado | `POST /api/auth/login`, `GET /api/auth/me`; `LoginView`, store `auth` |
| RF05 | Sair da conta. | Contratador, Prestador | Alta | Parcial | `POST /api/auth/logout`; o front ainda não chama |
| RF06 | Recuperar a senha por código enviado ao e-mail. | Visitante | Alta | Implementado | `/recuperar-senha/*`; `RecoverPasswordView` |
| RF07 | Confirmar o e-mail por código. | Visitante | Média | Parcial | `POST /api/auth/email/verificacao` e `/verificar`; sem integração no front e sem exigência no login |

### 4.2 Localização

| ID | Requisito | Ator | Prior. | Situação | Referência atual |
|---|---|---|---|---|---|
| RF08 | Escolher cidade e bairros em listas encadeadas, a partir de uma base de localidades importada do IBGE. | Visitante, Prestador | Alta | Implementado | `GET /api/cidades`, `GET /api/bairros`; comandos `CargaCidades` e `CargaBairros` |

### 4.3 Perfil e portfólio do prestador

| ID | Requisito | Ator | Prior. | Situação | Referência atual |
|---|---|---|---|---|---|
| RF09 | Consultar o perfil público do prestador: sobre, especialidades, área atendida, portfólio e avaliações. | Contratador | Alta | Parcial | Rota `/prestadores/:id` com dados fictícios; a API só expõe o portfólio |
| RF10 | Listar e visualizar os itens do portfólio de um prestador. | Contratador | Média | Parcial | `GET /api/prestadores/{prestador}/portfolios` e `GET /api/portfolios/{portfolio}`; `TabPortfolio` com dados fictícios |
| RF11 | Gerenciar o próprio portfólio: adicionar item (descrição e foto ou vídeo), editar a descrição, trocar ou remover a mídia e excluir o item. | Prestador | Média | Parcial | Endpoints `portfolios` com autenticação e política de acesso; sem tela de gestão no front |
| RF12 | Editar os dados do próprio perfil: descrição, Instagram, especialidades, bairros e localização-base. | Prestador | Média | Planejado | Não há endpoint de edição |
| RF13 | Definir categorias dentro de cada especialidade, cada uma com preço próprio (ex.: tatuagem com flash e blackwork). | Prestador | Baixa | Planejado | Escopo do projeto (wiki) |
| RF14 | Informar preços de referência (hora, diária, quinzena, mês), serviços extras e formas de pagamento aceitas, apenas como informação. | Prestador | Baixa | Planejado | Escopo do projeto (wiki) |
| RF15 | Ser direcionado ao próprio perfil após o login. | Prestador | Média | Parcial | Rota `/perfil` com telas iniciais; o login redireciona para `/` |

### 4.4 Busca e descoberta

| ID | Requisito | Ator | Prior. | Situação | Referência atual |
|---|---|---|---|---|---|
| RF16 | Navegar por categorias de serviço (especialidades). | Contratador | Média | Parcial | `GET /api/especialidades`; a home logada usa categorias fixas no front |
| RF17 | Buscar prestadores por serviço e por CEP, bairro ou cidade. | Contratador | Alta | Planejado | Não há endpoint de busca |
| RF18 | Buscar prestadores "perto de mim": identificar o bairro do usuário pelo GPS (centroide mais próximo, fórmula de Haversine) e listar quem atende o bairro ou a cidade toda, ordenados pela distância da localização-base. | Contratador | Alta | Planejado | Modelo descrito na wiki (Modelo de localização); dados de bairros já existem |
| RF19 | Exibir o Top 10 de prestadores por serviço, com base nas avaliações. | Contratador | Média | Planejado | Escopo do projeto (wiki); a home logada mostra destaques fictícios |

### 4.5 Orçamento e contratação

Esta seção corresponde ao "simulador de orçamento" e ao fechamento do serviço descritos no escopo, e ao processo do diagrama de atividades da issue #78.

| ID | Requisito | Ator | Prior. | Situação | Referência atual |
|---|---|---|---|---|---|
| RF20 | Solicitar orçamento a um prestador, informando especialidade e descrição do trabalho (e local e faixa de horário, se mantidos no escopo). | Contratador | Alta | Parcial | `POST /api/orcamentos/nova-solicitacao`; `ModalSolicitarOrcamento` sem integração com a API |
| RF21 | Notificar o prestador por e-mail quando receber uma solicitação. | Sistema | Alta | Implementado | `NovaSolicitacaoOrcamentoEvent`; e-mail em fila |
| RF22 | Responder à solicitação com valor (maior que zero) e observação. | Prestador | Alta | Parcial | `POST /api/orcamentos/nova-resposta`; sem tela no front |
| RF23 | Notificar o contratador por e-mail quando houver resposta. | Sistema | Alta | Implementado | `RespostaSolicitacaoOrcamentoEvent`; e-mail em fila |
| RF24 | Aceitar ou recusar o orçamento recebido. | Contratador | Alta | Parcial | `POST /api/orcamentos/aceitar/{id}` e `PUT /api/orcamentos/recusar/{id}`; sem tela no front |
| RF25 | Registrar um acordo entre as partes quando o orçamento é aceito. | Sistema | Alta | Implementado | `OrcamentoService` (transação); tabela `acordos` |
| RF26 | Encaminhar o contratador ao WhatsApp do prestador com o resumo do orçamento aceito. | Contratador | Alta | Parcial | `GET /api/orcamentos/redirect/{id}`; a mensagem é fixa ("Olá!"), sem o resumo |
| RF27 | Acompanhar as próprias solicitações e acordos com o status de cada um. | Contratador, Prestador | Média | Parcial | Ação `ExibeAcordosPorUsuario` sem rota; a home logada usa dados fictícios |
| RF28 | Marcar o serviço como finalizado. | Prestador | Alta | Parcial | Campo `acordos.finalizado`; sem rota |
| RF29 | Gerar automaticamente o recibo ao finalizar, com partes envolvidas, serviço, valor acordado e data de conclusão, e disponibilizá-lo ao contratador. | Sistema | Média | Parcial | Tabela `recibos` (`data_servico`); sem geração nem rota; formato a definir |

### 4.6 Avaliações

| ID | Requisito | Ator | Prior. | Situação | Referência atual |
|---|---|---|---|---|---|
| RF30 | Avaliar mutuamente contratador e prestador após a finalização do serviço, com nota e comentário. | Contratador, Prestador | Média | Planejado | Telas `ModalAvaliarPrestador` e `TabAvaliacoes`, sem API |
| RF31 | Exibir as avaliações e a nota média no perfil do prestador. | Contratador | Média | Planejado | `TabAvaliacoes` com dados fictícios |
| RF32 | Registrar as interações e lembrar as partes de avaliar após o serviço. | Sistema | Baixa | Planejado | Escopo do projeto (wiki) |

## 5. Requisitos não funcionais

| ID | Categoria | Requisito e métrica | Verificação | Situação |
|---|---|---|---|---|
| RNF01 | Usabilidade | Os fluxos de cadastro, busca e solicitação de orçamento são concluídos sem ajuda por ao menos 80% dos participantes, em até 3 minutos cada, em teste com público de baixo letramento digital. | Teste de usabilidade com usuários | A verificar |
| RNF02 | Acessibilidade | Interface em português (pt-BR), com textos simples e contraste mínimo de 4,5:1 em textos comuns (WCAG 2.1 AA). | Auditoria de acessibilidade (ex.: Lighthouse) | A verificar |
| RNF03 | Responsividade | Todas as telas funcionam de 360 px de largura até desktop, sem rolagem horizontal. | Inspeção nas larguras 360, 768 e 1280 px | A verificar |
| RNF04 | Portabilidade | Funciona nas duas últimas versões estáveis de Chrome, Edge, Firefox e Safari, em Android e iOS. | Teste manual por navegador | A verificar |
| RNF05 | Desempenho | 95% das respostas da API em até 1 segundo, exceto envio de arquivos, com 50 usuários simultâneos. | Teste de carga | A verificar |
| RNF06 | Desempenho | Maior elemento da página inicial (LCP) em até 2,5 segundos em conexão 4G simulada. | Lighthouse | A verificar |
| RNF07 | Desempenho | A busca "perto de mim" responde em até 2 segundos. | Teste de carga na busca | Planejado |
| RNF08 | Segurança | Autenticação por sessão com cookie HTTP-only e proteção CSRF (Laravel Sanctum). Senhas e códigos de verificação armazenados apenas com hash. | Inspeção do código e testes de login | Implementado |
| RNF09 | Segurança | Todo endpoint que altera dados ou expõe dados de usuários exige autenticação, e as ações sobre um recurso só podem ser feitas por quem participa dele. | Testes de feature: sem login retorna 401; terceiro retorna 403 | Parcial |
| RNF10 | Segurança | Códigos de verificação e de recuperação de senha expiram em 15 minutos. | Teste de integração com relógio simulado | A verificar |
| RNF11 | Segurança | Envio de arquivos aceita só os tipos e tamanhos previstos (foto de perfil: jpeg, jpg e png; portfólio: jpg, jpeg, png, webp e mp4, até 10 MB). | Testes de validação | Implementado |
| RNF12 | Privacidade | Dados pessoais tratados conforme a LGPD (Lei nº 13.709/2018): coletar só o necessário, informar a finalidade e permitir a exclusão da conta. | Revisão com a equipe | Planejado |
| RNF13 | Disponibilidade | 99% de disponibilidade mensal em produção. | Monitoramento de disponibilidade | A verificar |
| RNF14 | Confiabilidade | Operações compostas (cadastro de usuário e prestador; aceite e criação do acordo) executam em transação: ou concluem por inteiro ou não alteram nada. | Testes de integração | Implementado |
| RNF15 | Desempenho | Envio de e-mails em fila, sem bloquear a resposta da requisição. | Inspeção do código (`Mail::queue`) | Implementado |
| RNF16 | Manutenibilidade | O back-end só recebe código que passa em Pint, PHPStan (nível 5) e testes Pest no CI. O front deve passar em ESLint, oxlint e `vue-tsc`. | Execução do CI | Parcial |
| RNF17 | Manutenibilidade | A API tem documentação gerada a partir do código (Scramble). | Inspeção | Implementado |
| RNF18 | Interoperabilidade | Contato com o prestador por link `wa.me`, sem API paga do WhatsApp. | Inspeção | Implementado |

## 6. Requisitos de produto

### 6.1 Plataforma e tecnologia

| ID | Requisito | Situação | Observação |
|---|---|---|---|
| RP01 | O produto é um PWA: instalável no dispositivo e responsivo em diferentes navegadores e sistemas. | Planejado | O front ainda não tem manifesto nem service worker |
| RP02 | O back-end usa Laravel (PHP) e PostgreSQL. | Implementado | `workinhoo-api` |
| RP03 | O front-end usa Vue 3 e TypeScript (Vite, Pinia e Vue Router). | Implementado | `workinhoo-front` |
| RP04 | A arquitetura é uma SPA que consome uma API REST em JSON. Os repositórios `workinhoo-api` e `workinhoo-front` são submódulos do repositório principal. | Implementado | `.gitmodules` |
| RP05 | O produto roda em contêineres Docker (PHP-FPM, Nginx e PostgreSQL 16 na API; Caddy no front), com as migrações executadas na inicialização da API. | Implementado | `docker-compose.yml`, `Dockerfile`, `Caddyfile` |

### 6.2 Escopo e restrições

| ID | Requisito | Situação | Observação |
|---|---|---|---|
| RP06 | Não há intermediação financeira: sem processamento de pagamentos, controle de fluxo de caixa ou gestão formal de contratos. | Vigente | Escopo do projeto (wiki) |
| RP07 | Não há rastreamento de serviços em andamento além do vínculo entre contratador e prestador (o acordo). | Vigente | Escopo do projeto (wiki) |
| RP08 | A comunicação e a negociação final ocorrem fora do sistema, pelo WhatsApp. Não há chat interno. | Vigente | RF26 |
| RP09 | O foco inicial é a comunidade de Alagoas. | Implementado | O cadastro lista cidades de AL (`uf=al`) |

### 6.3 Regras de negócio

| ID | Regra | Situação |
|---|---|---|
| RN01 | O e-mail é único por usuário. | Implementado |
| RN02 | O prestador informa cidade e ao menos uma especialidade, e atende a cidade toda ou ao menos um bairro. | Implementado |
| RN03 | Quem atende a cidade toda é guardado com um indicador (`atende_cidade_toda`), e não com a lista de bairros, para ser encontrado também nos bairros que forem criados depois. | Parcial (cadastro pronto; busca planejada) |
| RN04 | Cada bairro é representado por um ponto central (latitude e longitude), sem polígonos, e pode ser ativado ou desativado. | Implementado |
| RN05 | O valor de um orçamento é maior que zero. | Implementado |
| RN06 | Aceitar um orçamento e criar o acordo acontecem juntos. | Implementado |
| RN07 | Só o prestador dono do portfólio pode editar ou excluir seus itens. | Implementado |
| RN08 | O telefone do prestador é convertido ao formato internacional (+55) para montar o link do WhatsApp. | Implementado |
| RN09 | O recibo só é gerado depois que o prestador marca o serviço como finalizado. | Planejado |
| RN10 | A avaliação ocorre depois da finalização, é feita pelas duas partes e alimenta o ranking Top 10 por serviço. | Planejado |
| RN11 | Entre prestadores que atendem o mesmo bairro, a busca ordena pela distância entre a localização-base e o usuário. Avaliação e tempo de resposta podem entrar como critérios futuros. | Planejado |

## 7. Como manter este documento

1. Edite este `README.md` quando um requisito mudar ou quando a situação mudar no código.
2. Mantenha os IDs. Requisito removido continua na tabela, marcado como descartado, para não quebrar referências.
3. Faça o commit no padrão do Guia de Commits, por exemplo `docs: atualiza documento de requisitos`, citando a issue no corpo da mensagem.

## Referências

VALENTE, Marco Tulio. **Engenharia de software moderna**: princípios e práticas para desenvolvimento de software com qualidade. 2020. Cap. 3: Requisitos. Disponível em: https://engsoftmoderna.info/cap3.html. Acesso em: 10 dez. 2026.

WORKINHOO. **Escopo do projeto**. GitHub, 2026. Disponível em: https://github.com/quokequack/Workinhoo/wiki/Escopo-do-projeto.

WORKINHOO. **Modelo de localização**. GitHub, 2026. Disponível em: https://github.com/quokequack/Workinhoo/wiki/Modelo-de-localiza%C3%A7%C3%A3o.

WORKINHOO. **workinhoo-api**. GitHub, 2026. Disponível em: https://github.com/igorrochap/workinhoo-api.

WORKINHOO. **workinhoo-front**. GitHub, 2026. Disponível em: https://github.com/igorrochap/workinhoo-front.
