# Módulos

![detalhamento_dos_mod](https://github.com/user-attachments/assets/8da53c8c-71fa-4488-8285-bd12d86955c6)

# Módulo de Controle de Usuários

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


# Módulo de Gerenciamento de Desafios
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
 Valida atividades registradas, calcula a pontuação correspondente e atualiza rankings.
 Padrão utilizado: Template Method (estrutura de validação e atribuição de pontuação).


# Sistema de Mensagens
 Controla o envio, recebimento e organização das mensagens de grupo.


# Sistema de Notificações
 Gera notificações baseadas em eventos internos (novos desafios, alterações de plano, mensagens recebidas).
 Padrão utilizado: Observer (gatilho automático de notificações).


# Gestão de Planos de Treino
 Gerencia a escolha, ativação e progresso dos planos de treino do usuário.