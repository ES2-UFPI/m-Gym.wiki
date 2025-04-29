# 📖 Visão Geral
O sistema do **m-Gym** seguirá o padrão arquitetural em camadas, adotando uma organização que separa claramente a **Visualização**, a **Lógica** e os **Dados**, além da adição de uma camada dedicada à comunicação com **Serviços Externos** (Padrão Microservices: decomposição de funcionalidades complexas em serviços menores, permitindo escalabilidade e manutenção modular.)

![camadas](https://github.com/user-attachments/assets/3ae30f73-7e03-4238-88a7-dc58b90d5d23)

## 🔹 Camada 1: Visualização / Apresentação
A camada de visualização representa a interface com a qual os usuários irão interagir.
 Ela é responsável por:
Exibir informações de forma clara e acessível, como o feed de atividades, rankings e desafios fitness.
Capturar ações dos usuários (ex: clicar em "Registrar atividade", "Participar de desafio") e encaminhá-las corretamente para a camada de Lógica.
Atualizar a interface conforme as respostas recebidas após o processamento das ações.

### Exemplo:
 Quando um usuário clicar para registrar uma nova atividade física, a camada de Visualização irá capturar essa ação, reunir as informações necessárias (tipo de atividade, duração, foto, observações) e enviar essa solicitação para a camada de Lógica, aguardando a resposta para atualizar a interface.

## 🔹 Camada 2: Camada de Lógica (de Negócio)
A camada de Lógica é responsável por implementar as regras que definem o funcionamento correto do m-Gym (regras da aplicação). Ela processa e valida todas as requisições vindas da Visualização antes de alterar qualquer dado. Entre suas responsabilidades estão:
Validar as ações dos usuários conforme as regras dos desafios, planos e interações.
Processar cálculos, como a pontuação conquistada em cada atividade.
Gerenciar o fluxo de informações entre a Visualização, a Persistência de Dados e Serviços Externos.

### Exemplo:
 Recebendo a solicitação de registro de atividade, a Lógica verifica se o usuário está inscrito em um desafio ativo, calcula a pontuação a ser atribuída, atualiza as informações necessárias e determina as respostas que a Visualização deverá exibir.


## 🔹 Camada 3: Camada de Dados (Persistência de Dados)
A camada de Persistência de Dados é responsável por ler, armazenar, recuperar, atualizar e excluir os dados da aplicação. Suas funções principais são:
Gerenciar registros de usuários, atividades, desafios, planos e mensagens (entidades).
Garantir a consistência e segurança dos dados manipulados. 

### Exemplo:
 Após a camada de Lógica validar e calcular a pontuação de uma atividade registrada, ela enviará a solicitação à camada de Dados para gravar essa nova atividade no banco, atualizar o histórico do usuário e alterar sua posição no ranking.

## 🔹 Camada 4: Serviços Externos
O m-Gym contará também com uma camada dedicada a integração com serviços externos, necessária para funcionalidades complementares. Essa camada é responsável por:
Gerenciar o envio de notificações automáticas aos usuários.
Realizar autenticação segura de usuários em plataformas externas (conta Google), interagindo com os serviços de autenticação providos por essa plataforma para que seja implementada.
Integrar com APIs de terceiros para funcionalidades adicionais. 

### Exemplo:
 Quando um desafio for finalizado, a camada de Lógica poderá solicitar que a camada de Serviços Externos envie uma notificação para todos os usuários participantes, informando o encerramento e os resultados.

## 📋 Resumo do Fluxo de Comunicação
  1. A camada de Visualização captura a ação do usuário.

  2. A camada de Lógica valida e processa essa ação.

  3. A camada de Lógica interage com a camada de Dados para efetivar alterações.

  4. A camada de Lógica, se necessário, interage com a camada de Serviços Externos.

  5. Após o processamento, a Visualização é atualizada conforme o resultado.


