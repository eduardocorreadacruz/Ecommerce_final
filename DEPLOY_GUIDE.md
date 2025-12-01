# 🚀 Guia de Deploy - Railway e Vercel

## 📋 Visão Geral do Projeto

Seu projeto é uma aplicação full-stack com:
- **Backend**: Node.js/Express com MySQL
- **Frontend**: HTML/CSS/JavaScript
- **Banco**: MySQL

## 🌐 Deploy no Railway (Backend + Database)

### 1. Preparação do Projeto
```bash
# No seu terminal, dentro da pasta BackEnd
npm install
```

### 2. Configuração no Railway
1. Acesse [railway.app](https://railway.app)
2. Crie uma conta (pode usar GitHub)
3. Clique em "New Project"
4. Escolha "Deploy from GitHub repo"
5. Selecione seu repositório

### 3. Configuração de Variáveis de Ambiente no Railway
No dashboard do Railway, vá em Variables e adicione:

**Obrigatórias:**
- `NODE_ENV=production`
- `JWT_SECRET=chave_super_secreta_aqui_mude_para_uma_aleatoria`
- `JWT_EXPIRES_IN=3h`
- `BCRYPT_SALT_ROUNDS=10`

**Banco de Dados:**
O Railway vai fornecer automaticamente:
- `DATABASE_URL` (formato: mysql://user:pass@host:port/dbname)
- `MYSQLHOST`
- `MYSQLUSER`
- `MYSQLPASSWORD`
- `MYSQLDATABASE`
- `MYSQLPORT`

### 4. Deploy Automático
- O Railway detecta automaticamente que é Node.js
- Executa `npm start` automaticamente
- Seu código já está configurado para usar DATABASE_URL

---

## 🎨 Deploy no Vercel (Frontend)

### 1. Preparação do Frontend
Seu frontend está pronto, mas precisa de alguns ajustes para produção.

### 2. Configuração no Vercel
1. Acesse [vercel.com](https://vercel.com)
2. Crie uma conta
3. Clique em "New Project"
4. Importe seu repositório do GitHub

### 3. Configuração de Build
Crie um arquivo `vercel.json` na raiz do projeto:

```json
{
  "version": 2,
  "builds": [
    {
      "src": "FrontEnd/index.html",
      "use": "@vercel/static"
    }
  ],
  "routes": [
    {
      "src": "/(.*)",
      "dest": "FrontEnd/$1"
    },
    {
      "src": "/",
      "dest": "FrontEnd/index.html"
    }
  ]
}
```

### 4. Ajustes Necessários no Frontend
Edite o arquivo `FrontEnd/js/app.js` para usar a URL do Railway:

```javascript
// Substitua a URL base pela URL do seu backend no Railway
const API_URL = 'https://seu-projeto-railway.up.railway.app';
```

---

## 🔧 Variáveis de Ambiente Necessárias

### Backend (Railway):
```env
NODE_ENV=production
JWT_SECRET=sua_chave_super_secreta_aqui
JWT_EXPIRES_IN=3h
BCRYPT_SALT_ROUNDS=10
```

### Frontend (Vercel):
O frontend não precisa de variáveis de ambiente, mas a API_URL deve ser configurada para apontar para o Railway.

---

## 📝 Passos Completos

### Railway:
1. ✅ Push no GitHub
2. ✅ Conectar repositório no Railway
3. ✅ Railway detecta Node.js automaticamente
4. ✅ Adicionar variáveis de ambiente
5. ✅ Deploy automático

### Vercel:
1. ✅ Push no GitHub
2. ✅ Conectar repositório no Vercel
3. ✅ Criar `vercel.json`
4. ✅ Atualizar `API_URL` no frontend
5. ✅ Deploy

---

## 🌟 Dicas Importantes

### 1. CORS no Railway
Seu código já tem CORS configurado. Se tiver problemas, adicione a URL do Vercel nas configurações de CORS.

### 2. Banco de Dados
O Railway cria automaticamente um banco MySQL. Não é necessário configurar nada além das variáveis de ambiente.

### 3. URLs
- **Railway**: `https://seu-projeto-railway.up.railway.app`
- **Vercel**: `https://seu-projeto.vercel.app`

### 4. HTTPS
Ambos os serviços oferecem HTTPS automático.

---

## 🔄 Atualizações Futuras
- Faça push no GitHub
- Railway e Vercel farão deploy automático
- Não é necessário configurar webhooks

## ⚡ Verificação Final
Após o deploy:
1. ✅ Teste a API: `https://seu-railway.up.railway.app/`
2. ✅ Teste o frontend: `https://seu-vercel.app`
3. ✅ Verifique se as requisições funcionam corretamente

---

**Seu projeto está pronto para produção!** 🎉