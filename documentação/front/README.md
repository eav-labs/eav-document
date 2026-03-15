# 🌳 EAV App - Árvore da Vida

Aplicação web moderna para gerenciamento de condomínios e comunicação com moradores. Sistema completo com funcionalidades administrativas e portais de usuário.

## 📋 Índice

- [Visão Geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Tecnologias](#tecnologias)
- [Pré-requisitos](#pré-requisitos)
- [Instalação e Configuração](#instalação-e-configuração)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [Funcionalidades](#funcionalidades)
- [Como Usar](#como-usar)
- [API e Integração](#api-e-integração)
- [Autenticação](#autenticação)
- [Scripts Disponíveis](#scripts-disponíveis)
- [Troubleshooting](#troubleshooting)

---

## 🎯 Visão Geral

O **EAV App** é uma plataforma web robusta desenvolvida em **React + TypeScript** que oferece:

✅ **Sistema de Autenticação** com JWT
✅ **Portal Administrativo** para gerenciamento completo
✅ **Portal do Residente** com acesso personalizado
✅ **Gestão de Documentos** com upload e download
✅ **Sistema de Tickets** (Service Desk)
✅ **Ordens de Serviço** com rastreamento
✅ **Comunicados e Anúncios** para moradores
✅ **Gerenciamento de Condominios** (REURB)
✅ **Integração com WhatsApp** para notificações

---

## 🏗️ Arquitetura

```
┌─────────────────────────────────────────────────────────────┐
│                    FRONTEND (React + TS)                    │
│                    (Porta: 8080)                            │
├─────────────────────────────────────────────────────────────┤
│  🖥️  User Interface (Vite + React SWC)                      │
│     - Components reusáveis (Shadcn/ui)                      │
│     - Routing com React Router                              │
│     - State Management (React Query + Context API)          │
└─────────────────────────────────────────────────────────────┘
           ↓ (HTTP REST API)
┌─────────────────────────────────────────────────────────────┐
│                   BACKEND API (Java Spring)                 │
│                   (Porta: 8081)                             │
├─────────────────────────────────────────────────────────────┤
│  🔐 Autenticação (JWT)                                      │
│  💾 Banco de Dados (Database)                               │                               │
└─────────────────────────────────────────────────────────────┘
```

### Fluxo de Autenticação

```
Login/Register (Frontend)
        ↓
API Request (POST /auth/login ou /auth/register)
        ↓
Backend valida credenciais
        ↓
Backend retorna JWT Token + User Data
        ↓
Frontend armazena token em localStorage
        ↓
Token incluído em cada request (Authorization Header)
        ↓
Backend valida JWT
        ↓
Se token expirado (401) → Frontend redireciona para Login
```

### Estrutura em Camadas

```
┌─────────────────────────────────────┐
│        Pages (Telas)                │
│  (Dashboard, Home, Admin, etc)      │
└─────────────────────┬───────────────┘
                      ↓
┌─────────────────────────────────────┐
│      Services (Lógica Negócio)      │
│   (auth, user, documents, etc)      │
└─────────────────────┬───────────────┘
                      ↓
┌─────────────────────────────────────┐
│    API Client (Requisições HTTP)    │
│   (Interceptors, Error Handling)    │
└─────────────────────┬───────────────┘
                      ↓
┌─────────────────────────────────────┐
│      Backend API (Java Spring)      │
│      (Rodando na porta 8081)        │
└─────────────────────────────────────┘
```

---

## 🔧 Tecnologias

### Frontend
- **React 18** - Framework UI
- **TypeScript** - Type safety
- **Vite** - Build tool e dev server
- **TailwindCSS** - Styling
- **Shadcn/ui** - Component library
- **React Router** - Roteamento
- **React Query (TanStack Query)** - Data fetching e caching
- **React Hook Form** - Form validation
- **Zod** - Schema validation
- **Sonner** - Notifications/Toast
- **Vitest** - Testing framework

### Desenvolvimento
- **ESLint** - Code linting
- **PostCSS** - CSS processing
- **Bun** - Package manager (alternativa a npm)

---

## 📦 Pré-requisitos

Antes de começar, você precisa ter instalado:

### Obrigatório
- **Node.js** >= 18.x (ou **Bun** >= 1.0)
- **npm** ou **bun** (gerenciador de pacotes)

### Para Backend (Separado)
- **Java** >= 11
- **Maven** ou **Gradle**
- **Banco de Dados** (MySQL/PostgreSQL)

---

## 🚀 Instalação e Configuração

### 1️⃣ Clonar o Repositório

```bash
git clone https://github.com/eav-labs/eav-app.git
cd eav-app
```

### 2️⃣ Instalar Dependências

**Usando npm:**
```bash
npm install
```

**Ou usando Bun (mais rápido):**
```bash
bun install
```

### 3️⃣ Configurar Variáveis de Ambiente

Crie um arquivo `.env` na raiz do projeto:

```bash
cp .env.example .env
```

**Edite o arquivo `.env` e configure:**

```env
# ===== API CONFIGURATION =====
VITE_API_BASE_URL=http://localhost:8081/api

# ===== APPLICATION SETTINGS =====
VITE_APP_NAME=EAV App
VITE_APP_VERSION=0.0.1
```

⚠️ **IMPORTANTE**: O backend deve estar rodando em `http://localhost:8081` para o frontend funcionar corretamente!

### 4️⃣ Iniciar o Servidor de Desenvolvimento

```bash
npm run dev
```

A aplicação estará disponível em: **http://localhost:8080**

---

## 📁 Estrutura do Projeto

```
eav-app/
├── public/                      # Arquivos estáticos
│   ├── eav-logo1.png
│   ├── favicon.ico
│   └── robots.txt
│
├── src/
│   ├── main.tsx                 # Ponto de entrada
│   ├── App.tsx                  # Componente raiz + Rotas
│   ├── index.css                # Estilos globais
│   ├── App.css
│   │
│   ├── api/                     # Requisições HTTP (Integração Backend)
│   │   ├── client.ts            # HTTP client com interceptors
│   │   ├── auth.ts              # Endpoints de autenticação
│   │   ├── users.ts             # Endpoints de usuários
│   │   ├── documents.ts         # Endpoints de documentos
│   │   ├── workorders.ts        # Endpoints de ordens de serviço
│   │   ├── announcements.ts     # Endpoints de comunicados
│   │   ├── condos.ts            # Endpoints de condominios
│   │   ├── servicedesk.ts       # Endpoints de tickets
│   │   ├── reurb.ts             # Endpoints REURB
│   │   ├── home.ts              # Endpoints de dashboard
│   │   └── password.ts          # Endpoints de senha
│   │
│   ├── services/                # Lógica de negócio
│   │   ├── auth.service.ts      # Serviço de autenticação
│   │   ├── user.service.ts      # Serviço de usuários
│   │   ├── documents.service.ts # Serviço de documentos
│   │   ├── workorder.service.ts # Serviço de ordens
│   │   ├── announcement.service.ts
│   │   ├── condo.service.ts
│   │   ├── servicedesk.service.ts
│   │   ├── reurb.service.ts
│   │   └── home.service.ts
│   │
│   ├── contexts/                # React Context (Estado Global)
│   │   └── AuthContext.tsx      # Contexto de autenticação
│   │
│   ├── hooks/                   # Custom React Hooks
│   │   ├── use-mobile.tsx       # Detectar device móvel
│   │   └── use-toast.ts         # Toast notifications
│   │
│   ├── components/              # Componentes React
│   │   ├── layout/              # Componentes de layout
│   │   │   ├── AppLayout.tsx
│   │   │   ├── AppHeader.tsx
│   │   │   ├── AppSidebar.tsx
│   │   │   └── AuthLayout.tsx
│   │   ├── ui/                  # Componentes da UI (Shadcn)
│   │   │   ├── button.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── table.tsx
│   │   │   ├── card.tsx
│   │   │   └── ... (muitos mais)
│   │   ├── announcements/       # Componentes de comunicados
│   │   │   ├── AnnouncementsList.tsx
│   │   │   └── AnnouncementForm.tsx
│   │   ├── documents/           # Componentes de documentos
│   │   │   ├── DocumentsList.tsx
│   │   │   └── DocumentUploadForm.tsx
│   │   ├── workorders/          # Componentes de ordens
│   │   ├── home/                # Componentes de dashboard
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── ResidentDashboard.tsx
│   │   │   └── RoomHome.tsx
│   │   ├── ProtectedRoute.tsx   # Rota protegida por autenticação
│   │   └── NavLink.tsx          # Link de navegação ativo
│   │
│   ├── pages/                   # Páginas (Telas)
│   │   ├── Index.tsx            # Página inicial
│   │   ├── Home.tsx             # Home redirect
│   │   ├── Login.tsx            # Login
│   │   ├── Register.tsx         # Registro
│   │   ├── Dashboard.tsx        # Dashboard geral
│   │   ├── NotFound.tsx         # 404
│   │   ├── admin/               # Páginas administrativas
│   │   │   ├── AdminHome.tsx
│   │   │   ├── AdminTickets.tsx
│   │   │   ├── AdminUsers.tsx
│   │   │   ├── AdminCondos.tsx
│   │   │   ├── AdminCommunications.tsx
│   │   │   ├── AdminReurb.tsx
│   │   │   ├── AdminWorkOrders.tsx
│   │   │   └── AdminDocuments.tsx
│   │   ├── user/                # Páginas do residente
│   │   │   ├── UserHome.tsx
│   │   │   ├── UserTickets.tsx
│   │   │   ├── UserCommunications.tsx
│   │   │   ├── UserReurb.tsx
│   │   │   ├── UserWorkOrders.tsx
│   │   │   └── UserDocuments.tsx
│   │   └── shared/              # Páginas compartilhadas
│   │       ├── NewTicket.tsx
│   │       ├── TicketDetail.tsx
│   │       ├── AnnouncementDetail.tsx
│   │       ├── WorkOrderDetail.tsx
│   │       ├── ReurbCenterDetail.tsx
│   │       └── Profile.tsx
│   │
│   ├── lib/                     # Utilitários
│   │   ├── utils.ts             # Funções auxiliares
│   │   └── whatsapp.ts          # Integração WhatsApp
│   │
│   ├── test/                    # Testes
│   │   ├── example.test.ts
│   │   └── setup.ts
│   │
│   └── vite-env.d.ts            # Tipos do Vite
│
├── .env                         # Variáveis de ambiente (⚠️ NÃO commitar)
├── .env.example                 # Template de variáveis
├── .eslintrc.js                 # Configuração ESLint
├── vite.config.ts               # Configuração Vite
├── vitest.config.ts             # Configuração Vitest
├── tsconfig.json                # Configuração TypeScript
├── tailwind.config.ts           # Configuração TailwindCSS
├── postcss.config.js            # Configuração PostCSS
├── components.json              # Configuração Shadcn/ui
├── vercel.json                  # Configuração Vercel (Deploy)
├── package.json                 # Dependências do projeto
├── bun.lockb                    # Lock file Bun
├── bun.lock                     # Lock file Bun
└── README.md                    # Este arquivo
```

---

## ✨ Funcionalidades

### 🔐 Autenticação e Usuários
- **Registro de novos usuários**
- **Login com JWT**
- **Recuperação de senha**
- **Perfil do usuário** (visualizar e editar)
- **Suporte a roles**: Admin, Residente, Gerenciador

### 📢 Comunicados e Anúncios
- **Criar e publicar comunicados** (Admin)
- **Visualizar comunicados** (Todos)
- **Filtrar por data e categoria**
- **Detalhes do comunicado** com edição

### 📄 Gestão de Documentos
- **Upload de documentos** (Admins)
- **Download seguro** de arquivos
- **Listagem com filtros**
- **Controle de permissões**

### 🎫 Sistema de Tickets (Service Desk)
- **Abrir novo ticket** (Residents)
- **Atender tickets** (Admins)
- **Rastreamento de status**
- **Histórico de conversas**
- **Prioridades e categorias**

### 🔧 Ordens de Serviço
- **Criar ordens de serviço** (Admins)
- **Atribuir a prestadores**
- **Rastreamento em tempo real**
- **Captura de assinatura/comprovante**

### 🏢 Gestão de Condominios
- **Cadastro de condominios**
- **Gerenciar blocos e unidades**
- **Residentes por unidade**
- **Informações de contato**

### 🏘️ REURB (Regularização Fundiária)
- **Listar centros REURB**
- **Detalhes de cada centro**
- **Integração com sistema de documentos**

### 📊 Dashboard
- **Dashboard Administrativo**: Resumo completo (tickets, users, etc)
- **Dashboard do Residente**: Seus tickets, comunicados e documentos

---

## 💻 Como Usar

### 🔑 Login

1. Acesse `http://localhost:8080`
2. Clique em "Login"
3. Use suas credenciais
4. Será redirecionado para o dashboard apropriado

### 📝 Fluxo Admin

1. **Dashboard Admin** → Visualizar estatísticas
2. **Gerenciar Usuários** → CRUD de moradores
3. **Gerenciar Tickets** → Atender chamados
4. **Gerenciar Ordens** → Criar e acompanhar serviços
5. **Publicar Comunicados** → Enviar mensagens aos moradores
6. **Documentos** → Fazer upload de arquivos

### 👤 Fluxo Residente

1. **Meu Dashboard** → Ver resumo
2. **Abrir Ticket** → Solicitar suporte
3. **Meus Tickets** → Acompanhar solicitações
4. **Comunicados** → Ver anúncios do condominio
5. **Ordens de Serviço** → Acompanhar serviços
6. **Documentos** → Download de arquivos disponíveis
7. **Perfil** → Editar dados pessoais

---

## 🔌 API e Integração

### Base URL
```
http://localhost:8081/api
```

### Endpoints Principais

#### Autenticação
```
POST   /auth/login              - Fazer login
POST   /auth/register           - Registrar novo usuário
POST   /auth/refresh-token      - Renovar JWT
POST   /auth/logout             - Fazer logout
```

#### Usuários
```
GET    /users                   - Listar usuários (Admin)
GET    /users/{id}              - Obter detalhes do usuário
PUT    /users/{id}              - Atualizar usuário
DELETE /users/{id}              - Deletar usuário
POST   /users/change-password   - Alterar senha
```

#### Documentos
```
GET    /documents               - Listar documentos
POST   /documents/upload        - Upload de arquivo
DELETE /documents/{id}          - Deletar documento
GET    /documents/{id}/download - Download de arquivo
```

#### Tickets (Service Desk)
```
GET    /servicedesk/tickets     - Listar tickets
POST   /servicedesk/tickets     - Criar novo ticket
GET    /servicedesk/tickets/{id} - Detalhes do ticket
PUT    /servicedesk/tickets/{id} - Atualizar ticket
```

#### Ordens de Serviço
```
GET    /workorders              - Listar ordens
POST   /workorders              - Criar ordem
GET    /workorders/{id}         - Detalhes da ordem
PUT    /workorders/{id}         - Atualizar ordem
```

#### Comunicados
```
GET    /announcements           - Listar comunicados
POST   /announcements           - Criar comunicado (Admin)
GET    /announcements/{id}      - Detalhes
PUT    /announcements/{id}      - Atualizar (Admin)
DELETE /announcements/{id}      - Deletar (Admin)
```

#### Condominios
```
GET    /condos                  - Listar condominios
GET    /condos/{id}             - Detalhes do condominio
POST   /condos                  - Criar condominio (Admin)
```

#### REURB
```
GET    /reurb                   - Listar centros REURB
GET    /reurb/{id}              - Detalhes do centro
```

#### Home (Dashboard)
```
GET    /home/admin-dashboard    - Dados dashboard admin
GET    /home/resident-dashboard - Dados dashboard residente
```

### Headers Obrigatórios

```
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json
```

### Exemplo de Requisição

```javascript
// GET /users
fetch('http://localhost:8081/api/users', {
  method: 'GET',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json'
  }
})
.then(res => res.json())
.then(data => console.log(data))
```

### Cliente HTTP Interno

Use o cliente HTTP da aplicação em `src/api/client.ts`:

```typescript
import { apiRequest } from '@/api/client';

// GET
const users = await apiRequest('/users');

// POST
const newUser = await apiRequest('/users', {
  method: 'POST',
  body: { name: 'João', email: 'joao@email.com' }
});

// PUT
await apiRequest('/users/123', {
  method: 'PUT',
  body: { name: 'João Silva' }
});

// DELETE
await apiRequest('/users/123', { method: 'DELETE' });
```

---

## 🔐 Autenticação

### Fluxo JWT

1. **Login**: User envia credenciais → Backend valida → Retorna JWT
2. **Armazenamento**: JWT é salvo em `localStorage`
3. **Uso**: JWT é incluído em cada requisição no header `Authorization`
4. **Validação**: Backend valida JWT em cada request
5. **Expiração**: Se expirar (401) → Frontend redireciona para login

### Contexto de Autenticação

```typescript
import { useAuth } from '@/contexts/AuthContext';

function MyComponent() {
  const { user, isAuthenticated, login, logout } = useAuth();
  
  if (!isAuthenticated) {
    return <p>Não autenticado</p>;
  }
  
  return <p>Olá, {user?.name}!</p>;
}
```

### Rota Protegida

```typescript
<ProtectedRoute allowedRoles={['ADMIN']}>
  <AdminPage />
</ProtectedRoute>
```

---

## 📜 Scripts Disponíveis

### Desenvolvimento
```bash
# Iniciar servidor de desenvolvimento
npm run dev

# Compilar para produção
npm run build

# Preview da build de produção
npm run preview
```

### Testes e Qualidade
```bash
# Executar testes uma vez
npm run test

# Executar testes em modo watch
npm run test:watch

# Linting do código
npm run lint
```

### Build Alternativo
```bash
# Build em modo desenvolvimento
npm run build:dev
```

---

## ⚙️ Configuração Avançada

### Variáveis de Ambiente Disponíveis

```env
# Base URL da API Backend
VITE_API_BASE_URL=http://localhost:8081/api

# Informações da aplicação
VITE_APP_NAME=EAV App
VITE_APP_VERSION=0.0.1
```

### Configuração do Vite (vite.config.ts)

```typescript
// Servidor de desenvolvimento
server: {
  host: "::",           // Aceita conexões de qualquer interface
  port: 8080,          // Porta frontend
  hmr: {
    overlay: false,    // Desabilita error overlay
  },
}

// Alias de path
resolve: {
  alias: {
    "@": path.resolve(__dirname, "./src"),
  },
}
```

### Configuração TailwindCSS

- Arquivo principal: `tailwind.config.ts`
- Estilos globais: `src/index.css`
- Componentes Shadcn/ui usam Tailwind

### Configuração TypeScript

- `tsconfig.json` - Configuração geral
- `tsconfig.app.json` - Config para aplicação
- `tsconfig.node.json` - Config para ferramentas Node

---

## 🐛 Troubleshooting

### ❌ "Cannot connect to http://localhost:8081"

**Solução:**
- Verifique se o backend está rodando
- Confirme que está na porta 8081
- Verifique a variável `VITE_API_BASE_URL` no `.env`

### ❌ "Erro 401 - Token inválido"

**Solução:**
- Faça logout e login novamente
- Verifique se o token não expirou
- Limpe localStorage: `localStorage.clear()`

### ❌ "CORS Error"

**Solução:**
- Backend deve ter CORS configurado para `http://localhost:8080`
- Verifique as headers de resposta do backend

### ❌ Módulo não encontrado "@/"

**Solução:**
- Reinicie o servidor: `npm run dev`
- Limpe cache: `rm -rf node_modules && npm install`

### ❌ TailwindCSS não funciona

**Solução:**
- Execute: `npm install -D tailwindcss postcss autoprefixer`
- Verifique `tailwind.config.ts`
- Reinicie o servidor

### ❌ "Bun: command not found"

**Solução:**
```bash
# Instale Bun globalmente (opcional)
curl https://bun.sh | bash

# Ou use npm
npm install
```

---

## 📞 Suporte e Contato

Para dúvidas ou problemas, entre em contato com a equipe de desenvolvimento.

---

## 📝 Notas Adicionais

### Boas Práticas
1. ✅ Sempre use `.env.example` como template
2. ✅ Nunca commit `.env` (contém dados sensíveis)
3. ✅ Mantenha os tipos TypeScript updated
4. ✅ Use componentes Shadcn/ui para consistência
5. ✅ Coloque lógica em services, não em components

### Performance
- React Query cacheia requisições automaticamente
- Lazy loading de rotas com React Router
- Code splitting automático com Vite
- CSS otimizado com TailwindCSS

### Segurança
- JWT para autenticação
- HTTPS em produção (verificar Vercel)
- Sanitização de inputs com React Hook Form
- CORS configurado no backend

---

## 📄 Licença

Este projeto faz parte do sistema **Árvore da Vida**.

---

**Última atualização:** 15 de Março de 2026  
**Versão:** 0.0.1
