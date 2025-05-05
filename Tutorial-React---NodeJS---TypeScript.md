### 🧩 Preparação do ambiente
   📦 Instalar o Node.js

   Acesse https://nodejs.org/

   Baixe e instale a versão LTS (Long Term Support).

   Verifique a instalação:
   
   ![image](https://github.com/user-attachments/assets/ffb6f803-f667-4827-98f5-74c7ef5d2759)


### 🖥️ Criação do projeto React + TS
   📁 Crie uma pasta com essa estrutura
   ![image](https://github.com/user-attachments/assets/bb047a35-8c03-4287-ae06-d3397a316216)


### ⚙️ Criação do backend Node + TS

   📌 Inicialização
 
   ![image](https://github.com/user-attachments/assets/6b4bb6ce-2e8f-4e3f-8480-b34381e79518)

   📁 Estrutura

   ![image](https://github.com/user-attachments/assets/de668d2a-7b68-4930-8d0e-28a58bb2c6b8)

   ✏️ src/index.ts
   
   `import express from 'express';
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
`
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

   🔧 package.json (scripts)

   "scripts": {
     "dev": "ts-node-dev src/index.ts"
   }

   ▶️ Rodar servidor

   npm run dev

### 💻 Frontend com React + TypeScript

   📌 Criar projeto

   npx create-react-app frontend --template typescript
   cd frontend
   npm start

   ✏️ Exemplo de App.tsx (consumindo backend)
   

   import { useEffect, useState } from 'react';

   function App() {
     const [mensagem, setMensagem] = useState('');

     useEffect(() => {
          fetch('http://localhost:3001')
         .then(res => res.text())
         .then(data => setMensagem(data));
     }, []);

     return (
       <div>
         <h1>{mensagem}</h1>
       </div>
     );
   }

   export default App;


### 💾 Exemplo de Persistência (local e servidor)

   Backend: adicionar rota POST simulando persistência em memória
   
   `oi`
   const mensagens: string[] = [];

   app.post('/mensagem', (req, res) => {
     const { texto } = req.body;
     mensagens.push(texto);
     res.json({ sucesso: true });
   });

   app.get('/mensagem', (req, res) => {
     res.json(mensagens);
   });

   Frontend: formulário para enviar mensagens

   const [input, setInput] = useState('');
   const [mensagens, setMensagens] = useState<string[]>([]);

   const enviar = async () => {
     await fetch('http://localhost:3001/mensagem', {
       method: 'POST',
       headers: { 'Content-Type': 'application/json' },
       body: JSON.stringify({ texto: input })
     });
     buscarMensagens();
   };

   const buscarMensagens = async () => {
     const res = await fetch('http://localhost:3001/mensagem');
     const dados = await res.json();
     setMensagens(dados);
   };