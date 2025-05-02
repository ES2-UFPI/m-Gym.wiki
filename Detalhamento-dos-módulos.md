# Módulos
O sistema m-Gym é composto por módulos distribuídos entre as camadas da arquitetura. A imagem abaixo representa sua organização principal:

![detalhamento_dos_mod](https://github.com/user-attachments/assets/13d66796-95d0-48b9-9a7e-c3c0b818a9b8)

# Controle de Usuários

Responsabilidades:

Gerenciar contas de usuários na plataforma, incluindo cadastro, autenticação, recuperação de senha e exclusão de conta.

Funcionalidades:

* Cadastro de novos usuários (Aluno, Instrutor, Administrador)

* Autenticação de usuários

* Recuperação de senha

* Exclusão de conta

Interfaces:

* Tela de cadastro com validação de dados pessoais

* Tela de login

* Formulário de recuperação de senha

* Tela de confirmação para exclusão de conta

Integrações:

* Sistema de envio de e-mails para recuperação de senha

Padrões de Projeto Utilizado: 

* Factory Method (para instanciar diferentes tipos de desafio com regras distintas).


# Gerenciamento de Desafios
Responsável pela criação e administração dos desafios de treino e metas físicas.

Funcionalidades:

* Criar novos desafios com regras e duração específicas

* Permitir inscrição de usuários

* Encerrar desafios de forma automática ou manual

* Consultar histórico e ranking por desafio

 Interfaces:

* Formulário de criação de desafio

* Tela de inscrição em desafio

* Tela de detalhes do desafio com ranking

 Integrações:

* Gestão de Atividades (para atribuir pontuações ao desafio)

* Sistema de Notificações (para alertar sobre novos desafios)

Padrões de Projeto Utilizado:

* Factory Method: permite a criação de diferentes tipos de desafios com regras de pontuação distintas (tempo, intensidade, frequência).


# Gestão de Atividades
 Coordena o registro das atividades físicas do usuário e aplica as regras de pontuação definidas no desafio ativo.

Funcionalidades:

* Registro de treinos (tipo, duração, foto, descrição)

* Validação de atividade

* Atribuição de pontos conforme as regras do desafio

* Atualização do ranking

Interfaces:

* Formulário de registro de atividade

* Visualização do histórico de treinos

* Feedback de pontuação

Integrações:

* Gerenciamento de Desafios (para aplicar as regras)

* Sistema de Notificações (para alertar usuário sobre pontuação obtida)

Padrões de Projeto Utilizados:

* Template Method: define o fluxo base de registro de atividade, com validações, associação ao desafio e atualização de ranking.

# Sistema de Notificações

Gera e entrega notificações relevantes para os usuários sobre eventos do sistema.

Funcionalidades:

* Notificar início ou encerramento de desafios

* Avisar sobre novos planos, atividades registradas e mensagens recebidas

* Suporte a notificações push e internas (in-app)

Interfaces:

* Tela de notificações recentes

* Badges visuais nos ícones dos módulos relevantes

Integrações:

* Todos os outros módulos para disparo de eventos

Padrões de Projeto Utilizados:

* Observer: escuta eventos disparados por outros módulos e envia notificações automaticamente com base nos gatilhos registrados.

# Serviços Externos

Centraliza a comunicação com serviços externos e funcionalidades de troca de mensagens entre usuários.

Funcionalidades:

* Envio de mensagens entre participantes de desafios

* Recebimento e exibição de mensagens agrupadas por grupo

* Notificações internas e push sobre mensagens e eventos relevantes

* Integração com serviços de terceiros (ex: Firebase)

 Interfaces:

* Tela de chat por desafio

* Tela de notificações recentes

* Badges visuais nos ícones dos módulos relevantes

 Integrações:

* Firebase Cloud Messaging (FCM): para notificações push

* Servidor de e-mail externo (opcional)

* Controle de Usuário (identificação de remetente)

* Gestão de Desafios (para agrupamento por grupo)

 Padrões de Projeto Utilizado:

* Adapter: padroniza chamadas para APIs externas (Firebase, SMTP, etc.).

