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

## Avaliação do Desempenho

| Membro        | Desempenho                        | Avaliação |
|---------------|-----------------------------------|-----------|
| ...           | ...                               | ...       |
| ...           | ...                               | ...       |
| ...           | ...                               | ...       |

---

## Sprint Review

### Planejado
- ...

### Implementado
- ...

---

## Sprint Retrospective

### Problemas
- ...

### Ações
- ...
