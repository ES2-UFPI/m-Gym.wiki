## ⚙️ Definição Tecnológica – m-Gym

A seguir estão listadas as principais tecnologias adotadas no desenvolvimento da aplicação m-Gym, com a justificativa para cada escolha, organizadas por componente.

| Componente             | Tecnologia                                                              | Justificativa / Motivação                                                                 |
|------------------------|-------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| **Frontend**           | **Next.js + React + TypeScript + TailwindCSS + shadcn/ui**           | Stack moderna e escalável para SPAs com SSR. Tipagem forte, componentes acessíveis, responsivos e personalizáveis com suporte a tema escuro. |
| **Formulários e Validação** | **react-hook-form + zod**                                          | Gerenciamento robusto de formulários com validação fluente, integração com TypeScript.     |
| **Visualização de Dados** | **Recharts + embla-carousel**                                       | Visualização dinâmica de estatísticas, progresso e carrosséis de conteúdo.                |
| **Backend (API REST)** | **FastAPI (Python)**                                                    | Framework leve, assíncrono e com alta performance. Documentação automática e integração fluida com o frontend. |
| **Banco de Dados**     | **MySQL**                                                               | SGBD relacional robusto, amplamente utilizado, ideal para estruturas relacionais como usuários, atividades e rankings. |
| **ORM**                | **SQLAlchemy**                                                          | Permite manipulação de dados em Python com consistência e integração com FastAPI.         |
| **Hospedagem Frontend**| **Vercel**                                                              | Deploy contínuo e integrado com GitHub. Otimizado para projetos Next.js.                   |
| **Hospedagem Backend** | **Railway**                                                             | Suporte nativo a projetos Python com bancos SQL. Facilita deploy, CI/CD e variáveis de ambiente. |

O editor de código-fonte a ser utilizado será o **Visual Studio Code**.
