### 🧩 Preparação do ambiente
   📦 Instalar o Node.js

   Acesse https://nodejs.org/

   Baixe e instale a versão LTS (Long Term Support).

   Verifique a instalação:
   
   ```
   node -v
   npm -v
   ```


### 🖥️ Criação do projeto React + TS
   📁 Crie uma pasta com essa estrutura
   ![image](https://github.com/user-attachments/assets/bb047a35-8c03-4287-ae06-d3397a316216)


### ⚙️ Criação do backend Node + TS

   📌 Inicialização
 
   ```
   mkdir backend
   cd backend
   npm init -y
   npm install typescript ts-node-dev @types/node express cors
   npx tsc --init
   ```

   📁 Estrutura

   ![image](https://github.com/user-attachments/assets/de668d2a-7b68-4930-8d0e-28a58bb2c6b8)

   ✏️ src/index.ts
   
   ```
   import express from 'express';
   import cors from 'cors';

   const app = express();
   app.use(cors());
   app.use(express.json());

   app.get('/', (req, res) => {
     res.send('Olá do Backend!');
   });
   
   app.listen(3001, () => {
     console.log('Servidor rodando na porta 3001');
   });
   ```

   🔧 package.json (scripts)

   ```
   "scripts": {
     "dev": "ts-node-dev src/index.ts"
   }
   ```

   ▶️ Rodar servidor

   ```npm run dev```

### 💻 Frontend com React + TypeScript

   📌 Criar projeto

   ```
   npx create-react-app frontend --template typescript
   cd frontend
   npm start
   ```

   ✏️ Exemplo de App.tsx (consumindo backend)
   
   ```
   import { useEffect, useState } from 'react';

   function App() {
     const [mensagem, setMensagem] = useState('Carregando...');

     useEffect(() => {
       // Simula um delay como se fosse de uma API
       setTimeout(() => {
         setMensagem('Olá, mundo vindo de uma "API"!');
       }, 1000);
     }, []);

     return (
       <div>
         <h1>{mensagem}</h1>
       </div>
     );
   }
        );
      }

   export default App;
   ```

### 🚀 Link Tutorial

   https://drive.google.com/drive/folders/1ZxS6G2sIYJAXhkD577nNLPOUs1XWOlEK?usp=sharing