# ALL WIN v2 - Sistema com Banco de Dados

## Arquitetura
```
React (Frontend) → Netlify Functions (API) → Netlify DB (Postgres)
```

Todos os usuarios acessam o MESMO banco de dados.
Dados compartilhados entre toda a equipe.

## Arquivos do Projeto
```
allwin/
  index.html              # HTML entry
  package.json            # React + Vite + @netlify/neon
  vite.config.js          # Vite + Netlify plugin
  netlify.toml            # Build config
  .gitignore
  src/
    main.jsx              # React entry
    App.jsx               # Frontend completo (295 linhas)
  netlify/
    functions/
      auth.mts            # API: login, signup, usuarios, permissoes
      data.mts            # API: dados compartilhados, log de atividades
```

## Deploy (escolha uma opcao)

### OPCAO A: Via GitHub (RECOMENDADO)

1. Crie um repositorio no GitHub
2. Suba todos os arquivos:
   ```bash
   tar -xzf allwin-gestao-v2.tar.gz -C allwin-gestao
   cd allwin-gestao
   git init
   git add .
   git commit -m "All Win Gestao v2"
   git remote add origin https://github.com/SEU_USUARIO/allwin-gestao.git
   git push -u origin main
   ```
3. Abra app.netlify.com
4. "Add new site" → "Import an existing project"
5. Conecte o repositorio
6. Build command: `npm run build`
7. Publish directory: `dist`
8. Clique "Deploy"
9. O Netlify DB e criado AUTOMATICAMENTE na primeira execucao

### OPCAO B: Via CLI

```bash
tar -xzf allwin-gestao-v2.tar.gz -C allwin-gestao
cd allwin-gestao
npm install

# Login no Netlify
npx netlify-cli login

# Criar site e linkar
npx netlify-cli sites:create --name allwin-gestao
npx netlify-cli link

# Deploy
npx netlify-cli deploy --prod --build
```

## Primeiro Acesso

1. Abra a URL do Netlify
2. Clique "Criar Conta"
3. Primeiro usuario cadastrado = ADMIN
4. Os demais recebem cargo "Social Media" (admin pode mudar)

## Como Funciona

### Banco de Dados
- Netlify DB (Postgres) criado automaticamente
- Tabelas criadas na primeira chamada de API:
  - `users` - autenticacao e cargos
  - `app_data` - dados compartilhados (JSON)
  - `activity_log` - historico de acoes
  - `role_perms` - permissoes customizadas

### API Endpoints
- POST /api/auth - login, signup, gerenciamento de usuarios
- GET /api/data - carrega dados compartilhados
- PUT /api/data - salva dados (auto-save com debounce 800ms)
- POST /api/data - adiciona log de atividades

### Seguranca
- Senhas hasheadas com SHA-256 + salt
- Token de sessao aleatorio (64 chars hex)
- Token armazenado em sessionStorage (limpa ao fechar aba)
- Cada request da API valida o token
- Usuarios "inativo" nao conseguem logar
