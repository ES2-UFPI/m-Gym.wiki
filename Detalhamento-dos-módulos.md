# Módulos

![detalhamento_dos_mod](https://github.com/user-attachments/assets/8da53c8c-71fa-4488-8285-bd12d86955c6)

# Controle de Usuário
 Responsável pela criação de novos usuários, autenticação segura, edição de perfil e gerenciamento de sessão.
 Padrão utilizado: Singleton (para controle da sessão do usuário logado).


# Gerenciamento de Desafios
 Coordena a criação de novos desafios, inscrições, regras de pontuação e encerramento de desafios.
 Padrão utilizado: Factory Method (para instanciar diferentes tipos de desafio com regras distintas).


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