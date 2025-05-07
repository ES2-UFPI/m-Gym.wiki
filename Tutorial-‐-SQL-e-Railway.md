# Como Usar MySQL Localmente com Workbench
Vídeo para tutorial Local: [MySQL localmente](https://drive.google.com/file/d/1v3Ra9EyV7gPzrB1-phpSo2WnkqoaiU8b/view?usp=sharing)

Vídeo para tutorial remoto: [MySQL remotamente](https://drive.google.com/file/d/1-JA09ssagLS1wQGPdye8wJ5G4QOgEFvh/view?usp=sharing)

##  Requisitos
* [MySQL Server](https://dev.mysql.com/downloads/installer/)

* [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)

## Instalação do MySQL Server + Workbench
* Acesse [MySQL Installer](https://dev.mysql.com/downloads/installer/)

* Baixe a versão Web Installer (ou Full Installer)

Selecione para instalação:

 - MySQL Server

 - MySQL Workbench

Durante a instalação, defina uma senha para o usuário root

## Conectando ao Servidor no MySQL Workbench

1. Abra o MySQL Workbench

2. Clique em + para nova conexão

3. Configure:

> * Connection Name: Local MySQL

> * Hostname: 127.0.0.1

> * Port: 3306

> * Username: root

> * Password: clique em "Store in Vault…" e informe sua senha

4. Clique em Test Connection

5. Depois, clique em OK e abra a conexão

## Criando Tabelas e Inserindo Dados

Cole este script no SQL Editor:

``` 
CREATE DATABASE IF NOT EXISTS teste;
USE teste;

CREATE TABLE usuarios (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE atividades (
    atv_id INT AUTO_INCREMENT PRIMARY KEY,
    descricao VARCHAR(200) NOT NULL,
    usuario_id INT,
    FOREIGN KEY (usuario_id) REFERENCES usuarios(user_id)
);

INSERT INTO usuarios (nome, email) VALUES
('Ana Clara', 'ana.clara@email.com'),
('Bruno Costa', 'bruno.costa@email.com'),
('Camila Rocha', 'camila.rocha@email.com'),
('Diego Martins', 'diego.martins@email.com'),
('Eduarda Lima', 'eduarda.lima@email.com');

INSERT INTO atividades (descricao, usuario_id) VALUES
('Treino funcional', 1),
('Spinning', 2),
('Pilates', 3),
('Musculação', 1),
('Crossfit', 4),
('Yoga', 5),
('Cardio leve', 2),
('Zumba', 3);
```
 Consultas de Exemplo

```
SELECT u.nome, u.email, a.descricao
FROM usuarios u
JOIN atividades a ON u.user_id = a.usuario_id;

SELECT u.nome, COUNT(a.atv_id) AS total_atividades
FROM usuarios u
LEFT JOIN atividades a ON u.user_id = a.usuario_id
GROUP BY u.user_id, u.nome;
```

#Como Usar o Banco de Dados no Railway
## Criando um Banco no Railway

1. Vá para https://railway.app/

2. Faça login

3. Clique em "New Project" > "Provision MySQL"

4. O banco será criado automaticamente

## Pegando as Credenciais

1. Dentro do projeto, clique no banco de dados

2. Vá em "Connect"

3. Pegue os dados de conexão, exemplo:

```
mysql -h turntable.proxy.rlwy.net \
      -u root \
      -p <SENHA> \
      --port 23137 \
      --protocol=TCP railway
```

## Interpretando os dados:

| Variável | Valor|
|-----|-----|
| Host | turntable.proxy.rlwy.net|
| Port | 23137 |
| User | root |
| Password |(a senha gerada) |
| Database | Railway |

## Conectando pelo MySQL Workbench
1. Abra o Workbench

2. Clique em + e configure:

* >  Connection Name: Railway DB

* > Host: turntable.proxy.rlwy.net

* > Port: 23137

* > Username: root

* > Password: Cole a senha (store in vault)

3. Clique em Test Connection

4. Conecte e selecione o banco railway

5. Execute os scripts SQL normalmente
