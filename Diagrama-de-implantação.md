# 🧱 Arquitetura do Sistema m-Gym

O sistema **m-Gym** é uma aplicação web voltada para o acompanhamento de atividades físicas e gamificação da experiência de treino dos usuários. Ele adota uma arquitetura modular em camadas com comunicação via **API REST**, sendo implantado de forma distribuída com o uso de serviços externos. A seguir, são detalhados os componentes do sistema e suas interações:

---

## 🧩 Componentes

### 🔹 Interface do Usuário
O usuário interage com o sistema através de um **navegador web**, acessando a aplicação via **protocolos HTTPS**.  
A interface é fornecida pela aplicação frontend desenvolvida com **Next.js 15 + React + TypeScript**, garantindo uma experiência interativa, responsiva e acessível, com suporte a tema escuro e adaptação para dispositivos móveis.

---
![ChatGPT Image 1 de mai  de 2025, 23_11_09](https://github.com/user-attachments/assets/de64e5a2-0818-4fa2-a940-3f6adac08a42)

### 🔹 Aplicação Frontend (Web)
Hospedada na **Vercel**, esta aplicação representa a **camada de visualização** do sistema.  
É responsável por renderizar as páginas, tratar ações do usuário e realizar requisições à API via **HTTP (REST)**.  
Utiliza tecnologias como **TailwindCSS**, **shadcn/ui** e **Radix UI** para garantir design moderno, acessibilidade e modularidade.

---

### 🔹 API REST
A lógica da aplicação é centralizada em uma **API REST** desenvolvida com **FastAPI (Python)**, hospedada na **Railway**.  
Esta API representa a **camada de negócio**, gerenciando autenticação, regras de pontuação, inscrições em desafios, histórico de atividades, envio de notificações e mais.  
A comunicação com o banco de dados é realizada via **TCP/IP**, e a API é responsável por responder ao frontend com dados estruturados.

---

### 🔹 Banco de Dados MySQL
Hospedado também na **Railway**, o banco de dados **MySQL** armazena informações como:
- Usuários
- Atividades
- Desafios
- Planos de treino
- Mensagens e rankings

A persistência e integridade dos dados são garantidas por meio da integração com a API REST via **protocolo TCP/IP**.

---

### 🔹 Serviços Externos
O sistema integra serviços externos para expandir suas funcionalidades:

- **Firebase Cloud Messaging (FCM)**: envio de notificações push para dispositivos dos usuários.
- **OAuth2 / Google Login**: autenticação social integrada.
- **Serviços de E-mail (opcional)**: recuperação de senha e avisos por e-mail.

Esses serviços são acessados de forma segura pela API, que atua como intermediária. As integrações seguem o padrão **Adapter**, abstraindo diferenças entre provedores.

---

## 🔁 Fluxo de Dados

1. O usuário acessa a aplicação frontend via navegador.
2. A aplicação realiza chamadas REST à API FastAPI.
3. A API processa a lógica de negócio e se comunica com o banco MySQL.
4. A API pode acionar serviços externos (como envio de notificações via Firebase).
5. A resposta é devolvida ao frontend, que atualiza a interface conforme a ação do usuário.

---


![ChatGPT Image 1 de mai  de 2025, 23_11_04](https://github.com/user-attachments/assets/3de0876c-949f-4355-b953-ccf67891bbb2)
## 🛠️ Tecnologias e Protocolos

| Camada               | Tecnologia                                                   | Protocolo         |
|----------------------|--------------------------------------------------------------|-------------------|
| **Frontend**         | Next.js 15 + React + TypeScript + TailwindCSS + shadcn/ui    | HTTPS (REST)      |
| **API REST**         | FastAPI + SQLAlchemy (Python)                                | HTTPS (REST), TCP |
| **Banco de Dados**   | MySQL                                                        | TCP/IP            |
| **Serviços Externos**| Firebase (FCM), OAuth2, SMTP (opcional)                      | HTTPS/JSON        |

---

## 🔄 Tabela Resumo do Fluxo de Comunicação

| Origem               | Destino               | Descrição da Comunicação                             | Protocolo      |
|----------------------|------------------------|--------------------------------------------------------|----------------|
| Navegador (usuário)  | Frontend (Next.js)     | Acesso à aplicação e interação com interface           | HTTPS          |
| Frontend             | API REST (FastAPI)     | Requisições de ações do usuário                        | HTTPS (REST)   |
| API REST             | Banco de Dados (MySQL) | Consulta e persistência de dados                       | TCP/IP         |
| API REST             | Firebase / OAuth2      | Notificações push, autenticação externa                | HTTPS/JSON     |
| API REST             | Frontend               | Resposta às ações processadas                          | HTTPS          |

---

✅ A arquitetura modular e desacoplada do m-Gym garante escalabilidade, separação de responsabilidades e facilidade de manutenção, com tecnologias modernas e integradas para oferecer uma experiência completa e fluida aos usuários.
