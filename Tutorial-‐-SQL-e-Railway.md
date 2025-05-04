# Como Usar MySQL Localmente com Workbench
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

