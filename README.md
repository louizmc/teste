# SGMAN Paradas — Deploy no Vercel

## Passo a passo (5 minutos)

### 1. Criar conta no GitHub (se não tiver)
Acesse https://github.com e crie uma conta gratuita.

### 2. Criar repositório
1. Clique em **"New repository"**
2. Nome: `sgman-paradas`
3. Deixe **Public** ou **Private**
4. Clique em **"Create repository"**

### 3. Fazer upload dos arquivos
Na página do repositório criado, clique em **"uploading an existing file"** e suba:
```
sgman-paradas/
├── api/
│   ├── tags.js
│   ├── hist-listar.js
│   └── hist-criar.js
├── public/
│   └── index.html
├── package.json
└── vercel.json
```

### 4. Criar conta no Vercel
1. Acesse https://vercel.com
2. Clique em **"Sign Up"** → **"Continue with GitHub"**
3. Autorize o Vercel

### 5. Fazer o deploy
1. No Vercel, clique em **"Add New Project"**
2. Importe o repositório `sgman-paradas`
3. Clique em **"Deploy"** (sem alterar nada)
4. Aguarde ~1 minuto

### 6. Acesse o app
O Vercel vai gerar uma URL do tipo:
```
https://sgman-paradas-xxxx.vercel.app
```
Essa URL é o seu app online, funciona em celular e computador!

---

## Usuários padrão
| Usuário      | Senha       |
|-------------|------------|
| producao    | 1234       |
| manutencao  | manu2024   |
| admin       | admin123   |

Para adicionar ou alterar usuários, edite o objeto `USERS` no arquivo `public/index.html`.

---

## Como funciona
- O app chama `/api/tags`, `/api/hist-listar` e `/api/hist-criar`
- Essas rotas ficam no Vercel e repassam as chamadas para `api.sgman.com.br`
- Isso resolve o problema de CORS (bloqueio do navegador)
- O token do SGMAN já está configurado no código
