# 📚 Guia: Como Subir o Projeto para o GitHub

## Pré-requisitos
- Ter o Git instalado
- Ter uma conta no GitHub

## Passo 1: Criar repositório no GitHub

1. Acesse [github.com](https://github.com)
2. Clique no botão "+" no canto superior direito
3. Selecione "New repository"
4. Nome do repositório: `up-joias-website`
5. Descrição: "Landing page para UP Joias com integração WhatsApp"
6. Deixe como **Public** (ou Private se preferir)
7. **NÃO** marque "Add a README file"
8. Clique em "Create repository"

## Passo 2: Comandos no Terminal

Abra o terminal/prompt na pasta do projeto e execute:

```bash
# Inicializar repositório Git
git init

# Adicionar todos os arquivos
git add .

# Fazer o primeiro commit
git commit -m "Initial commit: UP Joias landing page"

# Adicionar o repositório remoto (substitua SEU-USUARIO pelo seu username do GitHub)
git remote add origin https://github.com/SEU-USUARIO/up-joias-website.git

# Enviar para o GitHub
git branch -M main
git push -u origin main
```

## Passo 3: Ativar GitHub Pages

1. No seu repositório no GitHub, clique em **Settings**
2. No menu lateral esquerdo, clique em **Pages**
3. Em "Source", selecione **main** branch
4. Clique em **Save**
5. Aguarde alguns minutos

Seu site estará disponível em:
```
https://SEU-USUARIO.github.io/up-joias-website/
```

## Comandos úteis para futuras atualizações

```bash
# Ver status das alterações
git status

# Adicionar alterações
git add .

# Fazer commit
git commit -m "Descrição da alteração"

# Enviar para o GitHub
git push
```

## Troubleshooting

### Erro de autenticação
Se pedir usuário e senha, use um **Personal Access Token**:
1. GitHub > Settings > Developer settings > Personal access tokens > Tokens (classic)
2. Generate new token
3. Marque "repo"
4. Use o token como senha

### Repositório já existe
Se já criou o repositório antes:
```bash
git remote set-url origin https://github.com/SEU-USUARIO/up-joias-website.git
```

## 🎉 Pronto!

Agora seu projeto está no GitHub e online via GitHub Pages!
