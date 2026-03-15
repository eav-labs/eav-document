# 🚀 Configuração e Deploy do Backend (EAV API)

Guia completo para realizar o build, publicar a imagem Docker e fazer deploy da aplicação backend em produção.

## 📋 Índice

- [Pré-requisitos](#pré-requisitos)
- [Passo 1: Preparação e Push do Código](#passo-1-preparação-e-push-do-código)
- [Passo 2: Build Automático da Imagem Docker](#passo-2-build-automático-da-imagem-docker)
- [Passo 3: Login no Docker Hub](#passo-3-login-no-docker-hub)
- [Passo 4: Deploy na VPS Hostinger](#passo-4-deploy-na-vps-hostinger)
- [Passo 5: Verificação e Troubleshooting](#passo-5-verificação-e-troubleshooting)

---

## 📦 Pré-requisitos

Antes de começar, certifique-se de ter:

✅ Java instalado (versão compatível com o projeto)
✅ Maven instalado (`mvn` disponível no PATH)
✅ Docker instalado e rodando
✅ Conta Docker Hub ativa
✅ Acesso à VPS Hostinger com credenciais
✅ Git instalado e configurado
✅ Personal Access Token do GitHub configurado (veja [GITHUB_PAT_SETUP.md](./GITHUB_PAT_SETUP.md))

---

## 🔄 Passo 1: Preparação e Push do Código

### 1️⃣ Commit e Push das Alterações

Antes de fazer o build, certifique-se de que todas as alterações estão commitadas e enviadas para o repositório:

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

**⚠️ Importante:** O push é necessário para que o GitHub Actions (ou pipeline de CI/CD) seja acionado automaticamente.

---

## 🐳 Passo 2: Build Automático da Imagem Docker

### O que Acontece Automaticamente?

Quando você faz `git push`, o GitHub Actions dispara automaticamente um workflow que:

1. Executa `mvn clean package`
2. Gera a imagem Docker da aplicação
3. Faz push da imagem para Docker Hub

### Monitorar o Build

1. Acesse o repositório no GitHub
2. Clique na aba **Actions**
3. Procure pelo workflow mais recente
4. Verifique se passou todas as etapas

```
GitHub → Repositório → Actions → Workflow mais recente
```

**Status esperado:** ✅ All checks have passed

### Estrutura do Build

```bash
mvn clean package
```

Este comando:
- 🧹 Limpa compilações anteriores
- 🔨 Compila o código
- 🧪 Executa testes
- 📦 Cria o JAR/WAR
- 🐳 Constrói a imagem Docker
- 📤 Faz push para Docker Hub com tag `latest`

---

## 🔐 Passo 3: Login no Docker Hub (IMPORTANTE!)

### ⚠️ Login é Necessário Antes do Push

O GitHub Actions precisa fazer login no Docker Hub **ANTES** de fazer push da imagem. Sem isso, o build falhará.

### 3️⃣ Configurar Credenciais no GitHub (Para GitHub Actions)

Para o workflow automático fazer login no Docker Hub:

1. Acesse seu repositório no GitHub
2. Vá para **Settings → Secrets and variables → Actions**
3. Clique em **New repository secret**
4. Adicione as seguintes credenciais:

#### **Primeira Credencial:**
- **Name:** `DOCKER_USERNAME`
- **Secret:** seu_usuario_docker

#### **Segunda Credencial:**
- **Name:** `DOCKER_PASSWORD`
- **Secret:** seu_token_docker_hub

```
GitHub → Settings → Secrets and variables → Actions → New repository secret
```

**Como obter o Docker Hub Token:**
1. Acesse [hub.docker.com](https://hub.docker.com)
2. Clique no seu avatar → Account Settings → Security
3. Clique em **New Access Token**
4. Copie o token gerado

### 4️⃣ Verificar o Workflow (GitHub Actions)

O seu arquivo `.github/workflows/build.yml` (ou similar) deve incluir:

```yaml
# ...
- name: Login to Docker Hub
  uses: docker/login-action@v2
  with:
    username: ${{ secrets.DOCKER_USERNAME }}
    password: ${{ secrets.DOCKER_PASSWORD }}

- name: Build and Push
  run: mvn clean package
# ...
```

**Importante:** O step de login **DEVE VIR ANTES** do build/push!

### 5️⃣ Login Local (Sua Máquina - Opcional)

Se você quiser fazer builds localmente:

```bash
# Fazer login no Docker Hub
docker login

# Será solicitado:
# Username: seu_usuario_docker
# Password: seu_token_docker_hub (ou senha)
```

**Salvar credenciais:**
- No Linux/Mac: As credenciais são salvas em `~/.docker/config.json`
- No Windows: Salvas no credential manager

### 6️⃣ Verificar Login Local

Para verificar se está logado:

```bash
# Ver informações do usuário logado
cat ~/.docker/config.json | grep -A 5 "auths"
```

---

## 🌐 Passo 4: Deploy na VPS Hostinger

### 4️⃣ Conectar à VPS via SSH

```bash
# Conectar à VPS
ssh usuario@seu_ip_vps

# Exemplo:
ssh root@192.168.1.100
```

### 5️⃣ Login no Docker Hub na VPS

```bash
# Fazer login no Docker Hub na VPS
docker login

# Username: seu_usuario_docker
# Password: sua_senha_docker
```

### 6️⃣ Navegar para a Pasta do Projeto

```bash
# Ir para a pasta do projeto
cd /opt/eav
```

### 7️⃣ Parar a Aplicação

```bash
# Parar todos os containers
docker compose down
```

**O que acontece:**
- Todos os containers são parados
- Redes e volumes nomeados são removidos
- A aplicação fica indisponível por alguns segundos

### 8️⃣ Atualizar a Imagem Docker

```bash
# Fazer pull da imagem mais recente do Docker Hub
docker pull eavlabs/eav:latest
```

**Saída esperada:**
```
latest: Pulling from eavlabs/eav
a1d0c7532...
Status: Downloaded newer image for eavlabs/eav:latest
```

### 9️⃣ Iniciar a Aplicação

```bash
# Iniciar os containers em background
docker compose up -d
```

**O que acontece:**
- Containers são criados a partir da imagem mais recente
- Aplicação inicia em background
- Serviços são expostos nas portas configuradas

### 🔟 Verificar Logs

```bash
# Ver logs em tempo real
docker logs -f eav-8081

# Saída esperada (primeiros logs):
# ...
# Started EavApplication in X.XXX seconds
# Tomcat started on port(s): 8081
```

**Sair dos logs:** Pressione `CTRL + C`

---

## ✅ Passo 5: Verificação e Troubleshooting

### Verificar Status dos Containers

```bash
# Listar containers em execução
docker ps
```

**Deve aparecer:**
```
CONTAINER ID   IMAGE                    STATUS              PORTS
abc123def456   eavlabs/eav:latest       Up 2 minutes        0.0.0.0:8081->8081/tcp
```

### Testar a Aplicação

```bash
# Fazer uma requisição de teste (dentro da VPS)
curl http://localhost:8081/api/health

# Ou de uma máquina externa:
curl http://seu_ip_vps:8081/api/health
```

### Problemas Comuns

#### ❌ Problema: Imagem não encontrada

```
Error response from daemon: pull access denied
```

**Solução:**
```bash
# Verificar se está logado no Docker
docker login

# Verificar username correto
docker login --username seu_usuario_docker
```

#### ❌ Problema: Porta já está em uso

```
Error starting userland proxy: listen tcp 0.0.0.0:8081: bind: address already in use
```

**Solução:**
```bash
# Encontrar o processo usando a porta
lsof -i :8081

# Ou forçar a remoção
docker compose down --remove-orphans
```

#### ❌ Problema: Aplicação não inicia

```
# Verificar logs detalhados
docker logs eav-8081

# Se houver erro de banco de dados, verificar conexão
docker logs eav-mongodb
```

#### ❌ Problema: Docker daemon não está rodando

```bash
# Iniciar o Docker
sudo systemctl start docker

# Verificar status
sudo systemctl status docker
```

---

## 📊 Fluxo Completo de Deploy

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
│ 3. GitHub Actions Dispara Automaticamente                       │
│                                                                 │
│    3a. Login no Docker Hub ⭐ ANTES DO BUILD                    │
│        docker login (usando secrets do GitHub)                  │
│                                                                 │
│    3b. Build e Push da Imagem                                   │
│        - mvn clean package                                      │
│        - Build da Imagem Docker                                 │
│        - Push para Docker Hub (eavlabs/eav:latest)              │
│                                                                 │
│    ⚠️ Sem login em 3a, o push em 3b falhará!                    │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. Na VPS Hostinger                                             │
│    - ssh usuario@vps                                            │
│    - docker login (usar credenciais pessoais)                   │
│    - cd /opt/eav                                                │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. Atualizar Aplicação                                          │
│    - docker compose down                                        │
│    - docker pull eavlabs/eav:latest                             │
│    - docker compose up -d                                       │
│    - docker logs -f eav-8081                                    │
└────────────────────────┬────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│ ✅ Deploy Completo - Aplicação Rodando!                         │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔗 Referências Úteis

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Maven Documentation](https://maven.apache.org/guides/)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Hostinger VPS Documentation](https://www.hostinger.com/help)

---

## 📞 Suporte

Para dúvidas ou problemas, consulte:

1. **Logs da Aplicação:** `docker logs -f eav-8081`
2. **Logs do Docker:** `docker events`
3. **Status dos Containers:** `docker ps -a`
4. **Documentação de Arquitetura:** Ver [ARCHITECTURE.md](../back/ARCHITECTURE.md)

---

**Última atualização:** Março de 2026
