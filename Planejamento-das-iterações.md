## Histórico de revisões deste documento

| Data       | Versão | Descrição                          | Ator            |
|------------|--------|------------------------------------|-----------------|
| 10/05/2025 | 0.1    | Sprint 1: Planejamento             | [Yasmine Silva](https://github.com/yasmineecosta) |
| 12/05/2025 | 0.2    | Sprint 1: Correção Planejamento    | [Yasmine Silva](https://github.com/yasmineecosta) |
| …          | …      | …                                  | …               |

# Sprint 1
## Informações do Sprint

| Descrição        | Valor               |
|------------------|---------------------|
| Data de início   | 13/05/2025          |
| Data de término  | 27/05/2025          |
| Total de pontos  | 76                  |
| Duração          | 14 dias             |
| Líder            | [Yasmine Silva](https://github.com/yasmineecosta)  |

## Papéis

| Papel                 | Nome                        |
|-----------------------|-----------------------------|
| Desenvolvedor e Revisor | [Yasmine Silva](https://github.com/yasmineecosta)                |
| Desenvolvedor e Revisor | [Pedro Soares](https://github.com/pedroFeitosaSoares)               |
| Desenvolvedor e Revisor | [Felipe Lages](https://github.com/Felps-LDL)              |

## História Planejada do Sprint

Esta sprint tem como objetivo desenvolver as funcionalidades **essenciais** que possibilitam a entrada, identificação e personalização de usuários no sistema m-Gym. Essas funcionalidades são consideradas prioritárias por fornecerem a base para todas as interações futuras dentro da plataforma, como criação de desafios, rankings e histórico de atividades.

A equipe definiu que, nesta sprint, seriam desenvolvidas as seguintes funcionalidades:

- Cadastro de usuários (RF1)
- Login de usuário (implícito)
- Criação de perfil de usuários (RF2)
- Edição de perfil (RF3)

Durante o planejamento, cada funcionalidade foi decomposta em atividades técnicas menores e estimadas em pontos utilizando a técnica **Planning Poker**. O backlog da sprint totalizou **76 pontos**.

A equipe optou por priorizar essas funcionalidades com base na lógica de dependência do sistema (autenticação e identificação de usuários são pré-requisitos para todas as demais funcionalidades). Ao final da sprint, espera-se que o sistema permita que um novo usuário se registre, personalize seu perfil e consiga se autenticar para uso contínuo da plataforma.

As tarefas foram registradas como **issues no GitHub** e associadas ao **quadro do projeto**. Cada item também está vinculado ao seu respectivo requisito funcional e caso de uso, conforme especificado na [documentação de requisitos do m-Gym](https://docs.google.com/document/d/16krlg11nvGx558T7Ka0UFo6GCrP7J_-tR-mPeuOJzVA/edit?usp=sharing).

| Backlog Item               | Atividade                                                     | Issue | Pontos | Responsável                           | Finalizada |
|----------------------------|---------------------------------------------------------------|--------|--------|---------------------------------------|------------|
| RF1 - Cadastro de usuários | criar interface de cadastro de usuário                        | [#1](https://github.com/ES2-UFPI/m-Gym/issues/1)     | 2      | [Felipe Lages](https://github.com/Felps-LDL)(Front-end)                     | ✅          |
| RF1 - Cadastro de usuários | validação dos campos do formulário                            | [#2](https://github.com/ES2-UFPI/m-Gym/issues/2)     | 2      | [Felipe Lages](https://github.com/Felps-LDL)(Front-end)                     | ✅          |
| RF1 - Cadastro de usuários | model de usuário com validações                               | [#4](https://github.com/ES2-UFPI/m-Gym/issues/4)     | 4      | [Yasmine Silva](https://github.com/yasmineecosta) (Backend)                     | ✅          |
| RF1 - Cadastro de usuários | endpoint de cadastro de usuário                               | [#5](https://github.com/ES2-UFPI/m-Gym/issues/5)     | 2      | [Yasmine Silva](https://github.com/yasmineecosta) (Backend)                     | ✅          |
| RF1 - Cadastro de usuários | integração da tela de cadastro com a API                      | [#7](https://github.com/ES2-UFPI/m-Gym/issues/7)     | 4      | [Yasmine Silva](https://github.com/yasmineecosta) (Backend), [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend) | ✅          |
| RF1 - Cadastro de usuários | verificação de unicidade de e-mail no cadastro                | [#10](https://github.com/ES2-UFPI/m-Gym/issues/10)    | 5      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Banco de Dados), [Yasmine Silva](https://github.com/yasmineecosta) (Banco de Dados)           | ✅          |
| RF1 - Cadastro de usuários | teste de cadastro de novo usuário                             | [#13](https://github.com/ES2-UFPI/m-Gym/issues/13)    | 2      | [Yasmine Silva](https://github.com/yasmineecosta), [Pedro Soares](https://github.com/pedroFeitosaSoares) (QA)                         | ✅          |
| Login de usuário           | criar interface de login                                      | [#6](https://github.com/ES2-UFPI/m-Gym/issues/6)     | 1      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend)                     | ✅          |
| Login de usuário           | feat: endpoint de autenticação do usuário                     | [#3](https://github.com/ES2-UFPI/m-Gym/issues/3)     | 5      | [Yasmine Silva](https://github.com/yasmineecosta) (Backend)                     | ✅          |
| Login de usuário           | tratamento de erros no login                                  | [#8](https://github.com/ES2-UFPI/m-Gym/issues/8)     | 3      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend), [Yasmine Silva](https://github.com/yasmineecosta)(Frontend)                     | ✅          |
| Login de usuário           | redirecionamento pós-login                                    | [#9](https://github.com/ES2-UFPI/m-Gym/issues/9)     | 3      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend)                     | ✅          |
| Login de usuário           | middleware de autenticação JWT                                | [#11](https://github.com/ES2-UFPI/m-Gym/issues/11)    | 5      | [Felipe Lages](https://github.com/Felps-LDL) (Backend)                     | ✅          |
| Login de usuário           | testar login e acesso autenticado                             | [#12](https://github.com/ES2-UFPI/m-Gym/issues/12)    | 2      | [Yasmine Silva](https://github.com/yasmineecosta), [Pedro Soares](https://github.com/pedroFeitosaSoares) (QA)                         | ✅          |
| RF2 - Criação de perfil         | Tela inicial de criação de perfil                              | [#17](https://github.com/ES2-UFPI/m-Gym/issues/17)    | 1      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend)                     | ✅          |
| RF2 - Criação de perfil         | Model e relacionamento do perfil com usuário                   | [#22](https://github.com/ES2-UFPI/m-Gym/issues/22)    | 2      | [Felipe Lages](https://github.com/Felps-LDL) (Backend)                     | ✅          |
| RF2 - Criação de perfil         | endpoint de criação de perfil                                  | [#23](https://github.com/ES2-UFPI/m-Gym/issues/23)    | 5      | [Yasmine Silva](https://github.com/yasmineecosta) (Backend)                     | ✅          |
| RF2 - Criação de perfil         | Validação do formulário de perfil                              | [#24](https://github.com/ES2-UFPI/m-Gym/issues/24)    | 3      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend), [Yasmine Silva](https://github.com/yasmineecosta) (Frontend)                     | ✅          |
| RF2 - Criação de perfil         | Integração da criação de perfil com backend                    | [#25](https://github.com/ES2-UFPI/m-Gym/issues/25)    | 4      | [Felipe Lages](https://github.com/Felps-LDL) (Frontend), [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend)       | ✅          |
| RF2 - Criação de perfil         | Criação de perfis distintos com sucesso                        | [#26](https://github.com/ES2-UFPI/m-Gym/issues/26)    | 3      | [Felipe Lages](https://github.com/Felps-LDL), [Pedro Soares](https://github.com/pedroFeitosaSoares) (QA)                         | ✅          |
| RF3 - Edição de perfil          | interface de edição de perfil com dados carregados              | [#14](https://github.com/ES2-UFPI/m-Gym/issues/14)    | 4      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend)                     | ✅          |
| RF3 - Edição de perfil          | campos adicionais na edição de perfil                           | [#15](https://github.com/ES2-UFPI/m-Gym/issues/15)    | 2      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend)                     | ✅          |
| RF3 - Edição de perfil          | endpoint de atualização de perfil                               | [#16](https://github.com/ES2-UFPI/m-Gym/issues/16)    | 2      | [Yasmine Silva](https://github.com/yasmineecosta) (Backend)                     | ✅          |
| RF3 - Edição de perfil          | feedback de edição de perfil (sucesso/erro)                     | [#18](https://github.com/ES2-UFPI/m-Gym/issues/18)    | 3      |  [Pedro Soares](https://github.com/pedroFeitosaSoares), [Yasmine Silva](https://github.com/yasmineecosta) (Frontend)                     | ✅          |
| RF3 - Edição de perfil          | atualizar dados do perfil no banco                              | [#19](https://github.com/ES2-UFPI/m-Gym/issues/19)    | 4      | [Pedro Soares](https://github.com/pedroFeitosaSoares), [Yasmine Silva](https://github.com/yasmineecosta) (Banco de Dados)            | ✅          |
| RF3 - Edição de perfil          | confirmação visual de perfil atualizado                         | [#20](https://github.com/ES2-UFPI/m-Gym/issues/20)    | 1      | [Pedro Soares](https://github.com/pedroFeitosaSoares) (Frontend), [Felipe Lages](https://github.com/Felps-LDL) (Frontend)                     | ✅          |
| RF3 - Edição de perfil          | edição de perfil com validações                                 | [#21](https://github.com/ES2-UFPI/m-Gym/issues/21)    | 2      | [Pedro Soares](https://github.com/pedroFeitosaSoares), [Felipe Lages](https://github.com/Felps-LDL), [Yasmine Silva](https://github.com/yasmineecosta) (QA)                         | ✅          |

## 📊 Avaliação do Desempenho

| Membro           | Desempenho                                                           | Avaliação |
|------------------|----------------------------------------------------------------------|-----------|
| Yasmine Silva    | Concluiu todas as tarefas atribuídas no backend com êxito            | 1.0       |
| Pedro Soares     | Contribuiu para a implementação de frontend e testes das rotas iniciais e avançadas além de contribuir na resolução de bugs         | 1.0       |
| Felipe Lages     | Trabalhou no modelo de autenticação e validação do usuário           | 1.0       |

---

## 🧾 Sprint Review

### ✅ Planejado

- Implementar sistema de autenticação (cadastro e login) no backend com FastAPI
- Criar e editar perfis de usuário
- Estabelecer base da estrutura backend com FastAPI
- Criar estrutura inicial da API REST com FastAPI
- Iniciar testes básicos das rotas implementadas

### 🚀 Implementado

- Sistema completo de autenticação (cadastro e login) no backend com FastAPI
- Criação e edição de perfis de usuário funcional
- Backend executando com sucesso via FastAPI
- Integração básica com frontend iniciada
- Testes manuais realizados nas rotas de autenticação e perfil

---

## 🔄 Sprint Retrospective

### 🛠 Problemas

- Falta de Implementações mais profundas
- Tempo limitado para testes automatizados
- Documentação técnica inicial ainda precisa de mais detalhes

### ✅ Ações para Melhoria

- Iniciar implementações de novas funcionalidades no início da proxima sprint
- Melhorar a documentação de uso e desenvolvimento da API com FastAPI
- Realizar reuniões de alinhamento semanais para acompanhamento de progresso
- Adotar um padrão de commits e organização de PRs


# Sprint 2

## Informações do Sprint

| Descrição        | Valor               |
|------------------|---------------------|
| Data de início   | 12/06/2025          |
| Data de término  | 26/06/2025          |
| Total de pontos  | 61                  |
| Duração          | 14 dias             |
| Líder            | [Pedro Soares](https://github.com/PedroFeitosaSoares)  |

## Papéis

| Papel                 | Nome                        |
|-----------------------|-----------------------------|
| Desenvolvedor e Revisor | [Yasmine Silva](https://github.com/yasmineecosta)
| Desenvolvedor e Revisor | [Pedro Soares](https://github.com/pedroFeitosaSoares) |
| Desenvolvedor e Revisor | [Felipe Lages](https://github.com/Felps-LDL) |

## História Planejada do Sprint

Esta sprint tem como objetivo implementar as funcionalidades relacionadas à criação e participação em desafios, bem como o registro e visualização de atividades físicas realizadas pelos usuários. Essas funcionalidades são fundamentais para a proposta gamificada e social da plataforma.

Serão desenvolvidos os seguintes requisitos funcionais:

- RF4: Criação de Desafios Fitness
- RF5: Participação em Desafios
- RF6: Registro de Atividades
- RF7: Histórico de Atividades

| Backlog Item               | Atividade                                                     | Issue | Pontos | Responsável                           | Finalizada |
|----------------------------|---------------------------------------------------------------|--------|--------|---------------------------------------|------------|
| RF4 - Criação de Desafios  | Modelagem de dados do desafio                                 | [#52](https://github.com/ES2-UFPI/m-Gym/issues/52)     | 5      | Felipe Lages                          | ✅          |
| RF4 - Criação de Desafios  | Endpoint de criação de desafio                                | [#53](https://github.com/ES2-UFPI/m-Gym/issues/53)    | 3      | Yasmine Silva                         | ✅          |
| RF4 - Criação de Desafios  | Interface de criação de desafio                               | [#54](https://github.com/ES2-UFPI/m-Gym/issues/54)     | 4      | Pedro Soares                          | ✅          |
| RF4 - Criação de Desafios  | Validação de campos                                           | [#55](https://github.com/ES2-UFPI/m-Gym/issues/55)     | 3      | Pedro Soares                          | ✅          |
| RF4 - Criação de Desafios  | Integração front + back                                       | [#56](https://github.com/ES2-UFPI/m-Gym/issues/56)     | 3      | Pedro & Yasmine                       | ✅          |
| RF4 - Criação de Desafios  | TDD da funcionalidade                                             | [#57](https://github.com/ES2-UFPI/m-Gym/issues/57)     | 2      | Todos                                 | ✅          |
| RF5 - Participação         | Listagem de desafios disponíveis (Backend /GET)                        | [#58](https://github.com/ES2-UFPI/m-Gym/issues/58)     | 3      | Yasmine Silva                         | ✅          |
| RF5 - Participação         | Interface para listar desafios                                | [#59](https://github.com/ES2-UFPI/m-Gym/issues/59)     | 3      | Pedro Soares                          | ✅          |
| RF5 - Participação         | Tela de detalhes do desafio                                   | [#60](https://github.com/ES2-UFPI/m-Gym/issues/60)    | 3      | Pedro Soares                          | ✅          |
| RF5 - Participação         | Endpoint para participar (POST)                         | [#61](https://github.com/ES2-UFPI/m-Gym/issues/61)     | 3      | Yasmine Silva                         | ✅          |
| RF5 - Participação         | Feedback visual de participação                               | [#62](https://github.com/ES2-UFPI/m-Gym/issues/62)     | 2      | Pedro Soares                          | ✅          |
| RF5 - Participação         | Integração front + back                                       | [#63](https://github.com/ES2-UFPI/m-Gym/issues/63)    | 2      | Pedro & Yasmine                       | ✅          |
| RF5 - Participação         | TDD da funcionalidade                                  | [#64](https://github.com/ES2-UFPI/m-Gym/issues/64)     | 2      | Todos                                   | ✅          |
| RF6 - Registro de Atividades | Model de atividades no banco                                | [#65](https://github.com/ES2-UFPI/m-Gym/issues/65)     | 4      | Felipe Lages                          | ✅          |
| RF6 - Registro de Atividades | Endpoint de registro (POST)                                 | [#66](https://github.com/ES2-UFPI/m-Gym/issues/66)     | 3      | Yasmine Silva                         | ✅          |
| RF6 - Registro de Atividades | Interface de postagem de atividade                          | [#67](https://github.com/ES2-UFPI/m-Gym/issues/67)     | 3      | Pedro Soares                          | ✅          |
| RF6 - Registro de Atividades | Validação da atividade                                       | [#68](https://github.com/ES2-UFPI/m-Gym/issues/68)     | 2      | Pedro Soares                          | ✅          |
| RF6 - Registro de Atividades | Integração front + back                                     | [#69](https://github.com/ES2-UFPI/m-Gym/issues/69)     | 2      | Pedro & Yasmine                       | ✅          |
| RF6 - Registro de Atividades | TDD da funcionalidade                              | [#70](https://github.com/ES2-UFPI/m-Gym/issues/70)     | 2      | Todos                                    | ✅          |
| RF7 - Histórico de Atividades | Endpoint para buscar histórico                             | [#71](https://github.com/ES2-UFPI/m-Gym/issues/71)     | 2      | Yasmine Silva                         | ✅          |
| RF7 - Histórico de Atividades | Interface de histórico de atividades                       | [#72](https://github.com/ES2-UFPI/m-Gym/issues/72)     | 3      | Pedro Soares                          | ✅          |
| RF7 - Histórico de Atividades | TDD da funcionalidade                                          | [#73](https://github.com/ES2-UFPI/m-Gym/issues/73)     | 2      | Todos                                    | ✅          |

## 📊 Avaliação do Desempenho

| Membro         | Desempenho                                                                                                                                  | Avaliação | Commit |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------|-----------|--------|
| Yasmine Silva  | Implementou rotas críticas de backend (criação de desafios, registro de atividades, histórico) e participou da integração, além de desenvolver o TDD do backend | 1.0       | [#1Commit](https://github.com/ES2-UFPI/m-Gym/commit/3a6344d9f4bdbbc26cfa749e0be72e28e4a02572) |
| Pedro Soares   | Desenvolveu interfaces para desafios e atividades, realizou integração com backend e validações                                            | 1.0       | [#2Commit](https://github.com/ES2-UFPI/m-Gym/commit/e5d4152871e9e002e5d61ce89be63ad3ab5dbc4b) |
| Felipe Lages   | Responsável pelos modelos de banco e validações no backend                                                                                 | 1.0       | [#3Commit](https://github.com/ES2-UFPI/m-Gym/commit/ca63346061556be27cbef1dc211da7e2814e223d) |


---

## 🧾 Sprint Review

### ✅ Planejado
- Criação de desafios e visualização
- Participação e inscrição em desafios
- Registro de atividades com upload e comentários
- Histórico de atividades

### 🚀 Implementado
-  Modelagem e criação dos endpoints de *desafios* (POST, GET)
-  Interface de criação e visualização de desafios no frontend
-  Endpoint e interface para *participação em desafios* (inscrição do usuário)
-  Registro de atividades físicas com upload de imagem e campos de comentário
-  Interface de postagem de atividade 
-  Integração da funcionalidade de atividades 
-  Endpoint para consulta de *histórico de atividades concluídas*
-  Interface de histórico e testes automatizados

---

## 🔄 Sprint Retrospective

### 🛠 Problemas
- Integração entre backend e frontend apresentou desafios (principalmente upload de imagem)
- Algumas tarefas de frontend foram iniciadas tardiamente, gerando sobrecarga próxima ao fim da sprint

### ✅ Ações para Melhoria
- Realizar *pull requests* menores e frequentes para facilitar revisão de código
- Iniciar o desenvolvimento de testes assim que os modelos e rotas forem definidos
- Estabelecer encontros rápidos diários para acompanhamento (mesmo que assíncronos)