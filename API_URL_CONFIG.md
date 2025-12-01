# 🔧 Configuração da API_URL no Frontend

## Atualização Necessária no arquivo `FrontEnd/js/app.js`

Encontre esta linha no arquivo **linha 2**:
```javascript
const API_BASE = 'http://localhost:3000'; // Adjust if backend port is different
```

## Substitua por:
```javascript
// Para produção, use a URL do Railway
const API_BASE = 'https://seu-projeto-railway.up.railway.app';

// Para desenvolvimento local, descomente a linha abaixo:
// const API_BASE = 'http://localhost:3000';
```

## Como encontrar a URL do seu Railway:
1. Faça login no [railway.app](https://railway.app)
2. Vá para o seu projeto
3. Clique no serviço que contém o seu backend
4. A URL estará na seção "Domains"

**Formato típico**: `https://nome-do-projeto.up.railway.app`

## Exemplo prático:
Se o seu projeto se chama "meu-ecommerce-railway", a URL será:
```javascript
const API_BASE = 'https://meu-ecommerce-railway.up.railway.app';
```

---

## 📋 Checklist Final

Após fazer essa alteração:

- [ ] Commit e push no GitHub
- [ ] Verificar se Railway está rodando
- [ ] Testar a API: `https://seu-railway.up.railway.app/`
- [ ] Fazer deploy no Vercel
- [ ] Testar o frontend completo

---

**⚠️ Importante**: Esta alteração deve ser feita **antes** do deploy no Vercel para que o frontend funcione corretamente com a API do Railway.