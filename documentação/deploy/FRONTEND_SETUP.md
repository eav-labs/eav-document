# 🚀 Configuração e Deploy do Frontend (EAV)

Guia completo para realizar o build e fazer deploy automático da aplicação frontend na Vercel.

## 📋 Índice

- [Pré-requisitos](#pré-requisitos)
- [Passo 1: Preparação e Push do Código](#passo-1-preparação-e-push-do-código)
- [Passo 2: Build Automático na Vercel](#passo-2-build-automático-na-vercel)
- [Passo 3: Configurações na Vercel](#passo-3-configurações-na-vercel)
- [Passo 4: Verificação e Troubleshooting](#passo-4-verificação-e-troubleshooting)

---

## 📦 Pré-requisitos

Antes de começar, certifique-se de ter:

✅ Node.js instalado (versão 18+)
✅ npm ou yarn instalado
✅ Git instalado e configurado
✅ Conta Vercel ativa
✅ Projeto frontend conectado à Vercel
✅ Personal Access Token do GitHub configurado (veja [GITHUB_PAT_SETUP.md](./GITHUB_PAT_SETUP.md))
✅ Variáveis de ambiente configuradas na Vercel (`.env.production`)

---

## 🔄 Passo 1: Preparação e Push do Código

### 1️⃣ Commit e Push das Alterações

Antes de fazer o deploy, certifique-se de que todas as alterações estão commitadas e enviadas para o repositório:

```bash
# Verificar status dos arquivos
git status

# Adicionar todas as alterações
git add .

# Fazer commit com mensagem descritiva
git commit -m "Descrição das mudanças realizadas"

# Fazer push para o repositório
git push origin main
```

**⚠️ Importante:** O push é necessário para que a Vercel dispare o deploy automático.

---

## 🌐 Passo 2: Build Automático na Vercel

### O que Acontece Automaticamente?

Quando você faz `git push`, a Vercel detecta automaticamente a mudança e:

1. Clona o repositório
2. Instala as dependências (`npm install`)
3. Executa o build (`npm run build`)
4. Faz o deploy do projeto
5. Gera uma URL de preview (para PRs)
6. Atualiza a URL de produção

### Monitorar o Deploy

1. Acesse [vercel.com](https://vercel.com)
2. Faça login com sua conta
3. Acesse seu projeto (EAV)
4. Procure pelo deploy mais recente
5. Verifique se passou todas as etapas

```
vercel.com → Seu Projeto → Deployments → Mais recente
```

**Status esperado:** ✅ Ready (ou Production Ready)

### Estrutura do Build

```bash
npm run build
```

Este comando:
- 📦 Instala as dependências
- 🔨 Compila o TypeScript/JavaScript
- 🎨 Processa CSS e assets
- 🗜️ Minifica o código
- 📤 Prepara arquivos para produção
- 🚀 Deploy automático na Vercel

---

## ⚙️ Passo 3: Configurações na Vercel (Configuração Inicial - Já Realizada ✅)

> **ℹ️ Nota:** A Vercel já está configurada e funcionando! Os passos abaixo são apenas para referência caso você precise reconfigurar do zero ou adicionar novos projetos.

### 3️⃣ Conectar Repositório à Vercel (Se Precisar Configurar do Zero)

Se ainda não está conectado:

1. Acesse [vercel.com/new](https://vercel.com/new)
2. Selecione **Continue with GitHub**
3. Autorize o acesso ao GitHub
4. Selecione seu repositório
5. Clique em **Import**

```
vercel.com/new → Continue with GitHub → Selecionar Repositório
```

### 4️⃣ Configurar Variáveis de Ambiente (Já Configuradas ✅)

> **✅ Status:** Já configuradas na Vercel! Você só precisa acessar essa seção caso precise **atualizar ou adicionar novas variáveis**.

Na página do projeto na Vercel:

1. Vá para **Settings → Environment Variables**
2. Para adicionar/atualizar variáveis, use o padrão:

```
NEXT_PUBLIC_API_URL=https://api.eav.com
NEXT_PUBLIC_APP_NAME=EAV
```

**Importante:** Variáveis com `NEXT_PUBLIC_` são públicas (visíveis no cliente)

### 5️⃣ Configurar Domínio (Opcional)

1. Vá para **Settings → Domains**
2. Adicione seu domínio customizado
3. Atualize os registros DNS conforme instruído
4. Aguarde a verificação (pode levar alguns minutos)

```
Settings → Domains → Add Domain
```

---

## ✅ Passo 4: Verificação e Troubleshooting

### Verificar Status do Deploy

```
vercel.com → Projeto → Deployments
```

**Status esperado:**
```
✅ Ready
Branch: main
Deployment URL: https://eav-xxx.vercel.app
Production: https://seu-dominio.com
```

### Acessar o Deploy em Produção

Após o deploy estar "Ready":

```
https://seu-projeto.vercel.app
```

Ou, se configurou um domínio customizado:

```
https://seu-dominio.com
```

### Testar a Aplicação

Faça uma requisição para verificar se a aplicação está rodando:

```bash
# De dentro da VPS ou de uma máquina externa
curl https://seu-dominio.com/api/health

# Ou abra no navegador
# https://seu-dominio.com
```

### Problemas Comuns

#### ❌ Problema: Build falha com erro de dependências

```
npm ERR! code E404
npm ERR! 404 Not Found
```

**Solução:**
```bash
# Verificar package.json localmente
npm install

# Verificar se há lock files corretos
git add package-lock.json
git push origin main
```

#### ❌ Problema: Variáveis de ambiente não carregam

```
Error: NEXT_PUBLIC_API_URL is undefined
```

**Solução:**
1. Vá para **Settings → Environment Variables**
2. Verifique se as variáveis estão adicionadas
3. Faça um redeploy manual:
   - **Deployments → Mais recente → Redeploy**

#### ❌ Problema: Build falha com erro de TypeScript

```
error TS2307: Cannot find module '@types/react'
```

**Solução:**
```bash
# Instalar types localmente
npm install --save-dev @types/react

# Fazer commit e push
git add package.json package-lock.json
git push origin main
```

#### ❌ Problema: Páginas retornam 404

```
404: Not Found
```

**Solução:**
1. Verifique se o arquivo existe em `pages/` ou `app/`
2. Verifique o roteamento (next.config.js)
3. Redeploy manual: **Deployments → Redeploy**

#### ❌ Problema: Domínio não funciona

```
ERR_NAME_NOT_RESOLVED
```

**Solução:**
1. Vá para **Settings → Domains**
2. Verifique os registros DNS sugeridos
3. Atualize no seu provedor de domínio
4. Aguarde até 48h para propagação

---

## 📊 Fluxo Completo de Deploy Frontend

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. Fazer Alterações no Código                                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. Commit e Push para GitHub                                    │
│    git add .                                                    │
│    git commit -m "message"                                      │
│    git push origin main                                         │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. Vercel Detecta Push e Dispara Automaticamente                │
│                                                                 │
│    3a. Clone do Repositório                                     │
│        Vercel clona a última versão do código                   │
│                                                                 │
│    3b. Instalação de Dependências                               │
│        npm install                                              │
│                                                                 │
│    3c. Build do Projeto                                         │
│        npm run build                                            │
│        - Compilação TypeScript/JavaScript                       │
│        - Processamento CSS                                      │
│        - Minificação                                            │
│                                                                 │
│    3d. Geração de Preview (para PRs)                            │
│        URL de preview para revisão                              │
│                                                                 │
│    3e. Deploy em Produção                                       │
│        Se for push em main, vai direto para produção            │
│                                                                 │
│    ✅ Deploy automático e instantâneo!                          │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. Vercel Atualiza URLs                                         │
│    - https://seu-projeto.vercel.app (sempre latest)             │
│    - https://seu-dominio.com (se configurado)                   │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ ✅ Deploy Completo - Aplicação Rodando em Produção!             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔗 Referências Úteis

- [Vercel Documentation](https://vercel.com/docs)
- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Environment Variables](https://vercel.com/docs/concepts/projects/environment-variables)
- [Vercel Deployment](https://vercel.com/docs/concepts/deployments/overview)
- [GitHub Integration](https://vercel.com/docs/git/github)

---

## 📞 Suporte

Para dúvidas ou problemas, consulte:

1. **Status dos Deployments:** [vercel.com → Projeto → Deployments](https://vercel.com)
2. **Logs de Build:** Clique no deployment e vá para **Build Logs**
3. **Variáveis de Ambiente:** Settings → Environment Variables
4. **Documentação de Arquitetura:** Ver [ARCHITECTURE.md](../front/ARCHITECTURE.md)

---

## 💡 Dicas Úteis

### Preview Deployments
- Cada PR automaticamente gera uma URL de preview
- Compartilhe a URL com o time para revisão
- Depois do merge, a produção é atualizada

### Rollback Rápido
Se precisar voltar para uma versão anterior:

1. Vá para **Deployments**
2. Encontre o deployment anterior
3. Clique em **Promote to Production**

### Cache e Performance
- Vercel faz cache automático de assets estáticos
- Dados são servidos por CDN global
- Sem configuração adicional necessária

---

**Última atualização:** Março de 2026
