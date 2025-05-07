# 🚀 Tutorial: Criando uma Aplicação Simples com FastAPI

Este tutorial irá guiá-lo na criação de uma API simples usando **FastAPI**, desde a preparação do ambiente até a implementação de múltiplas rotas (GET, POST, PUT e DELETE).
Link para tutorial: [Tutorial FastAPI](https://drive.google.com/file/d/1syF2Mij5gUleDklYbMqcbJNWboJBeH6S/view?usp=drive_link)

---

## ✅ Pré-requisitos

Antes de começar, você precisa ter:

- [Python](https://www.python.org/downloads/) instalado (recomenda-se a versão 3.10+)
- [Visual Studio Code](https://code.visualstudio.com/download)
- Extensão **Python** instalada no VSCode

Para verificar se o Python está corretamente instalado:
```bash
python --version
```
--------------------------------------

## 🧱 Passo 1: Criar o Projeto
Abra o terminal e crie um diretório para o projeto:
```bash
mkdir testApi
cd testApi
```

Crie um novo arquivo:
```bash
touch server.py
```

## 📦 Passo 2: Instalar FastAPI e Uvicorn
Instale o FastAPI e o servidor ASGI (Uvicorn) com:
```bash
pip install fastapi[all]
```

## ✍️ Passo 3: Criar a Aplicação
No arquivo server.py, insira o seguinte código:
```bash
from fastapi import FastAPI

# Criação da aplicação
app = FastAPI()

@app.get("/")
async def root():
    return {"message": "Hello World"}

@app.get("/quadrado/{n}")
def quadrado(n: int):
    result = n * n
    texto = f'O quadrado de {n} é {result}'
    return {"resultado": result, "texto": texto}

@app.post("/profile")
def signup():
    return {"message": "Profile created"}

@app.put("/profile")
def update_profile():
    return {"message": "Profile updated"}

@app.delete("/profile")
def delete_profile():
    return {"message": "Profile deleted"}
```

---

## 🔄 Métodos HTTP e Ações REST

No padrão REST, as ações de uma API são baseadas em métodos HTTP. Abaixo estão as rotas usadas na aplicação e suas respectivas ações REST:

| Método HTTP | Caminho da Rota     | Ação REST       | Descrição                                      |
|-------------|---------------------|------------------|------------------------------------------------|
| `GET`       | `/`                 | Read (Ler)       | Retorna uma mensagem inicial                  |
| `GET`       | `/quadrado/{n}`     | Read (Ler)       | Calcula e retorna o quadrado de um número     |
| `POST`      | `/profile`          | Create (Criar)   | Cria um novo perfil fictício                  |
| `PUT`       | `/profile`          | Update (Atualizar)| Atualiza os dados de um perfil               |
| `DELETE`    | `/profile`          | Delete (Excluir) | Remove um perfil                              |

Essa tabela resume como a aplicação implementa as operações CRUD (Create, Read, Update, Delete) seguindo o estilo REST.

---

## ▶️ Passo 4: Executar o Servidor
No terminal, execute:
```bash
python -m uvicorn server:app --reload
```
- server: é o nome do arquivo server.py

- app: é o nome do objeto da aplicação

- --reload: reinicia o servidor automaticamente a cada modificação

Acesse no navegador com o http informado após a execução do comando



