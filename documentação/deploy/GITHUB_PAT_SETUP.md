# 🔐 Configuração de Personal Access Token (PAT) do GitHub

Guia completo para criar e configurar Personal Access Tokens para fazer push em repositórios no GitHub.

## 📋 Índice

- [O que é um Personal Access Token?](#o-que-é-um-personal-access-token)
- [Pré-requisitos](#pré-requisitos)
- [Passo a Passo para Criar o Token](#passo-a-passo-para-criar-o-token)
- [Configuração no Git Local](#configuração-no-git-local)
- [Usando o Token com Git Push](#usando-o-token-com-git-push)
- [Salvando o Token de Forma Segura](#salvando-o-token-de-forma-segura)
- [Troubleshooting](#troubleshooting)

---

## 🔑 O que é um Personal Access Token?

Um **Personal Access Token (PAT)** é uma alternativa segura ao uso de senha para autenticar-se ao GitHub via HTTPS. É usado para:

✅ Fazer push e pull em repositórios privados
✅ Acessar APIs do GitHub
✅ Automatizar tarefas com CI/CD
✅ Clonar repositórios sem inserir senha

---

## 📦 Pré-requisitos

- Conta GitHub ativa
- Git instalado na máquina
- Acesso ao repositório (como colaborador ou proprietário)

---

## 🚀 Passo a Passo para Criar o Token

### 1️⃣ Acessar as Configurações do GitHub

1. Acesse **https://github.com**
2. No canto superior direito, clique na sua foto de perfil (avatar)
3. Selecione **Settings** (Configurações)

```
Seu Perfil (avatar) → Settings
```

### 2️⃣ Navegar para Developer Settings

Na página de Settings, desça até o final da barra lateral esquerda:

1. Clique em **Developer settings** (Configurações de Desenvolvedor)

```
Settings → Developer settings (no final da página)
```

### 3️⃣ Acessar Personal Access Tokens

Na página de Developer settings:

1. Na barra esquerda, clique em **Personal access tokens**
2. Selecione a opção **Tokens (classic)**

```
Developer settings → Personal access tokens → Tokens (classic)
```

### 4️⃣ Gerar Novo Token

1. Clique no botão **Generate new token**
2. Selecione **Generate new token (classic)**

```
Generate new token → Generate new token (classic)
```

### 5️⃣ Configurar Permissões do Token

Na tela de criação do novo token, configure:

#### **Nome do Token (Token name)**
```
Exemplo: eav
```

#### **Expiração (Expiration)**
Escolha um período apropriado:
- ⏰ 7 days (7 dias)
- ⏰ 30 days (30 dias)
- ⏰ 60 days (60 dias)
- ⏰ 90 days (90 dias)
- ⏰ No expiration (Sem expiração) ⚠️ *Menos seguro*

**Recomendado:** 30 ou 90 dias

#### **Permissões Necessárias (Scopes)**

Selecione os seguintes escopos conforme necessário:

```
✅ repo
   └─ Acesso completo a repositórios públicos e privados

✅ write:packages
   └─ Se você usa GitHub Packages

✅ read:user
   └─ Informações públicas do perfil

✅ user:email
   └─ Acesso ao email (opcional)

✅ admin:repo_hook
   └─ Se precisar de webhooks (opcional)
```

**Para a maioria dos casos (Push/Pull):**
- ✅ **repo** (obrigatório)
- ✅ **workflow** (se usar GitHub Actions)

### 6️⃣ Gerar o Token

1. Clique em **Generate token** na parte inferior
2. **IMPORTANTE:** Copie o token imediatamente

```
ghp_1234567890abcdefghijklmnopqrstuvwxyz
```

⚠️ **AVISO CRÍTICO:** Após sair da página, você não poderá ver o token novamente!

---

## 💾 Salvando o Token de Forma Segura

### Opção 1: Git Credential Manager (RECOMENDADO)

O Git Credential Manager armazena credenciais de forma segura:

```bash
# Ao fazer o primeiro push, Git pedirá credenciais
git push

# Será aberto um navegador para autenticação
# Selecione "Device" ou "Web"
# Siga as instruções
```

### Opção 2: Arquivo .gitconfig Local

Armazene o token no arquivo `.gitconfig`:

```bash
# Editar configuração global
git config --global credential.helper store

# Ou para apenas este repositório
git config --local credential.helper store
```

**Criando um arquivo `.git-credentials`:**

```bash
# Linux/Mac
nano ~/.git-credentials

# Windows (PowerShell)
notepad $env:USERPROFILE\.git-credentials
```

Adicione a seguinte linha:

```
https://USERNAME:ghp_seu_token_aqui@github.com
```

Exemplo:
```
https://seu_usuario:ghp_1234567890abcdefghijk@github.com
```

### Opção 3: Variáveis de Ambiente (Para CI/CD)

Para uso em pipelines (GitHub Actions, Jenkins, etc):

```bash
# Linux/Mac
export GIT_TOKEN="ghp_seu_token_aqui"
git push https://seu_usuario:$GIT_TOKEN@github.com/usuario/repositorio.git

# Windows (PowerShell)
$env:GIT_TOKEN = "ghp_seu_token_aqui"
git push https://seu_usuario:$env:GIT_TOKEN@github.com/usuario/repositorio.git
```

### Opção 4: Keychain (Mac) / Credential Manager (Windows)

**Mac (Keychain):**
```bash
git config --global credential.helper osxkeychain
```

**Windows (Credential Manager):**
```bash
git config --global credential.helper manager-core
```

---

## 🔧 Usando o Token com Git Push

### Método 1: Autenticação via HTTPS (Recomendado)

```bash
# Ao fazer push, git pedirá username e password
git push origin main

# Username: seu_usuario_github
# Password: ghp_seu_token_aqui
```

### Método 2: URL com Token Embedded

```bash
# Clone com token
git clone https://SEU_USUARIO:ghp_seu_token_aqui@github.com/usuario/repositorio.git

# Push com token
git push https://SEU_USUARIO:ghp_seu_token_aqui@github.com/usuario/repositorio.git
```

### Método 3: Git Credential Store

Após configurar `credential.helper store`:

```bash
# Primeira vez: Git pedirá credenciais e as salvará
git push origin main

# Próximas vezes: Credenciais são usadas automaticamente
git push origin main
```

---

## 📝 Informações para Anotar

Após criar seu token, **ANOTE ESTE ARQUIVO DE FORMA SEGURA:**

```
====================================
🔐 GITHUB PERSONAL ACCESS TOKEN
====================================

Nome do Token: eav
Token: ghp_1234567890abcdefghijklmnopqrstuvwxyz

Repositório Back-End:
  - URL: https://github.com/seu_usuario/eav-app-backend
  - Username: seu_usuario
  - Password: ghp_1234567890abcdefghijklmnopqrstuvwxyz

Repositório Front-End:
  - URL: https://github.com/seu_usuario/eav-app-frontend
  - Username: seu_usuario
  - Password: ghp_1234567890abcdefghijklmnopqrstuvwxyz

Data de Criação: 15/03/2026
Data de Expiração: 15/04/2026 (30 dias)

⚠️ AVISO: MANTENHA ESTE TOKEN SEGURO!
   Não compartilhe com ninguém.
   Não faça commit deste arquivo no Git.

====================================
```

---

## 🔄 Exemplo Prático: Primeiro Push

### Passo 1: Clonar Repositório

```bash
cd ~/projetos
git clone https://github.com/seu_usuario/eav-app-frontend.git
cd eav-app-frontend
```

### Passo 2: Fazer Alterações

```bash
# Editar arquivos
echo "# Minha alteração" >> README.md

# Ver status
git status
```

### Passo 3: Commit

```bash
git add .
git commit -m "Minha primeira alteração"
```

### Passo 4: Push

```bash
git push origin main

# Git pedirá credenciais:
# Username: seu_usuario_github
# Password: ghp_seu_token_aqui
```

---

## 🔄 Atualizando para Both Repositories (Back-End e Front-End)

### Back-End Repository

```bash
cd ~/projetos/eav-app-backend
git add .
git commit -m "Descrição das alterações"
git push origin main

# Username: seu_usuario
# Password: ghp_seu_token_aqui
```

### Front-End Repository

```bash
cd ~/projetos/eav-app-frontend
git add .
git commit -m "Descrição das alterações"
git push origin main

# Username: seu_usuario
# Password: ghp_seu_token_aqui
```

---

## 🔐 Segurança e Boas Práticas

### ✅ Recomendações

1. **Use Git Credential Manager** em vez de armazenar em texto plano
2. **Defina expiração** para o token (30 ou 90 dias)
3. **Revogue tokens antigos** regularmente
4. **Use permissões mínimas** (apenas `repo` se possível)
5. **Não compartilhe** o token com ninguém
6. **Não faça commit** do token no repositório

### ❌ Evite

1. ❌ Não coloque o token em arquivos `.env` que são commitados
2. ❌ Não compartilhe via chat/email
3. ❌ Não use o mesmo token para múltiplos serviços
4. ❌ Não deixe o token sem expiração
5. ❌ Não armazene em texto plano sem proteção

### 🔄 Rotação de Tokens

A cada 3-6 meses:

1. Crie um novo token
2. Atualize as credenciais do Git
3. Delete o token antigo no GitHub
4. Teste o novo token com um push

---

## 🐛 Troubleshooting

### ❌ "fatal: Authentication failed"

**Causa:** Token expirado ou incorreto

**Solução:**
```bash
# Limpar credenciais armazenadas
git credential-manager-core erase

# Tentar novamente (git pedirá credenciais)
git push
```

### ❌ "fatal: could not read Username"

**Causa:** Git não consegue acessar as credenciais

**Solução:**
```bash
# Configurar credential helper
git config --global credential.helper store

# Tentar novamente
git push
```

### ❌ "You do not have permission to push to this repository"

**Causa:** Token não tem permissão `repo` ou você não é colaborador

**Solução:**
1. Verifique se você tem acesso ao repositório
2. Crie um novo token com permissão `repo` habilitada
3. Atualize as credenciais do Git

### ❌ "fatal: repository not found"

**Causa:** URL incorreta ou repositório privado

**Solução:**
```bash
# Verificar URL remota
git remote -v

# Se incorreta, atualizar
git remote set-url origin https://github.com/usuario/repositorio.git

# Tentar push novamente
git push origin main
```

### ❌ Token desapareceu após sair da página

**Solução:**
1. Gere um novo token (não é possível recuperar o antigo)
2. Revogue o token antigo nas configurações do GitHub

---

## 📚 Recursos Adicionais

- [Documentação Oficial GitHub - Personal Access Token](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)
- [Git Credential Manager](https://github.com/git-ecosystem/git-credential-manager)
- [GitHub Security Best Practices](https://docs.github.com/en/code-security/getting-started)

---

## ✅ Checklist de Configuração

- [ ] Acessei https://github.com/settings/tokens
- [ ] Criei um novo Personal Access Token
- [ ] Nomeei o token como "eav"
- [ ] Selecionei a expiração (30 ou 90 dias)
- [ ] Habilitei a permissão `repo`
- [ ] Copiei e anotei o token de forma segura
- [ ] Configurei o Git Credential Manager
- [ ] Testei o primeiro push com sucesso
- [ ] Anotei as informações de acesso

---

**Última atualização:** 15 de Março de 2026
**Versão:** 1.0

Documentação criada para auxiliar na configuração segura de Personal Access Tokens do GitHub.
