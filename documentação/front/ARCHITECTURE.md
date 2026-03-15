# 🏗️ Arquitetura da Aplicação EAV

## Visão Geral da Arquitetura

O EAV App é uma aplicação web modular com separação clara entre Frontend e Backend, seguindo o padrão MVC e princípios de Clean Architecture.

```
┌────────────────────────────────────────────────────────────────────┐
│                          USUÁRIO FINAL                             │
│                                                                    │
│                       Navegador Web (Browser)                      │
└────────────────────────────────────────────────────────────────────┘
                                 ↓
┌────────────────────────────────────────────────────────────────────┐
│                  FRONTEND (React + TypeScript)                     │
│                                                                    │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐        │
│  │   Pages        │  │  Components    │  │   Services     │        │
│  │ (Smart)        │  │ (Presentational)  │ (Logic)        │        │
│  └────────────────┘  └────────────────┘  └────────────────┘        │
│  ┌────────────────────────────────────────────────────────┐        │
│  │               API Client (HTTP Layer)                  │        │
│  │  - Request/Response handling                           │        │
│  │  - Error handling                                      │        │
│  │  - JWT Token management                                │        │
│  └────────────────────────────────────────────────────────┘        │
│  ┌────────────────────────────────────────────────────────┐        │
│  │     React Context (Global State Management)            │        │
│  │  - Auth context                                        │        │
│  │  - User data                                           │        │
│  └────────────────────────────────────────────────────────┘        │
└────────────────────────────────────────────────────────────────────┘
                          ↓ (HTTP/REST)
                    Porta: 8080
                                           Porta: 8081
┌────────────────────────────────────────────────────────────────────┐
│               BACKEND API (Java Spring Boot)                       │      
└────────────────────────────────────────────────────────────────────┘
```

---

## 1️⃣ Camada Frontend (React)

### Diretório: `src/`

#### 1.1 - Pages (`src/pages/`)
**Responsabilidade:** Telas/Rotas principais da aplicação

```
pages/
├── Index.tsx              # Landing page
├── Login.tsx              # Tela de login
├── Register.tsx           # Tela de registro
├── Home.tsx               # Redirecionamento
├── Dashboard.tsx          # Dashboard geral
├── admin/                 # Páginas administrativas
│   ├── AdminHome.tsx
│   ├── AdminTickets.tsx
│   ├── AdminUsers.tsx
│   ├── AdminCondos.tsx
│   ├── AdminCommunications.tsx
│   ├── AdminReurb.tsx
│   ├── AdminWorkOrders.tsx
│   └── AdminDocuments.tsx
├── user/                  # Páginas do morador
│   ├── UserHome.tsx
│   ├── UserTickets.tsx
│   ├── UserCommunications.tsx
│   ├── UserReurb.tsx
│   ├── UserWorkOrders.tsx
│   ├── UserDocuments.tsx
│   └── UserCondos.tsx
└── shared/                # Páginas compartilhadas
    ├── NewTicket.tsx
    ├── TicketDetail.tsx
    ├── AnnouncementDetail.tsx
    ├── WorkOrderDetail.tsx
    ├── ReurbCenterDetail.tsx
    ├── Profile.tsx
    └── NotFound.tsx
```

**Características:**
- Cada página é um componente React
- Importam componentes menores
- Usam Hooks (useEffect, useState)
- Lidam com roteamento via React Router

#### 1.2 - Components (`src/components/`)
**Responsabilidade:** Componentes reutilizáveis

```
components/
├── layout/
│   ├── AppLayout.tsx      # Layout principal com sidebar
│   ├── AppHeader.tsx      # Header/Navbar
│   ├── AppSidebar.tsx     # Menu lateral
│   └── AuthLayout.tsx     # Layout para auth (sem sidebar)
├── ui/                    # Componentes Shadcn/ui
│   ├── button.tsx
│   ├── dialog.tsx
│   ├── table.tsx
│   ├── card.tsx
│   ├── input.tsx
│   └── ... (muitos mais)
├── announcements/
│   ├── AnnouncementsList.tsx
│   └── AnnouncementForm.tsx
├── documents/
│   ├── DocumentsList.tsx
│   └── DocumentUploadForm.tsx
├── workorders/
│   └── (componentes de ordens)
├── home/
│   ├── AdminDashboard.tsx
│   ├── ResidentDashboard.tsx
│   └── RoomHome.tsx
├── ProtectedRoute.tsx     # HOC para rotas protegidas
└── NavLink.tsx            # Link com estado ativo
```

**Tipos de Componentes:**
1. **Presentational:** Apenas renderizam UI (botões, cards)
2. **Container:** Lidam com lógica e estado
3. **Layout:** Estrutura das páginas
4. **HOC:** Higher-Order Components (ProtectedRoute)

#### 1.3 - Services (`src/services/`)
**Responsabilidade:** Lógica de negócio reutilizável

```
services/
├── auth.service.ts        # Login, registro, logout
├── user.service.ts        # Gerenciar usuários
├── documents.service.ts   # Upload/download
├── workorder.service.ts   # Ordens de serviço
├── announcement.service.ts
├── condo.service.ts
├── servicedesk.service.ts # Tickets
├── reurb.service.ts
└── home.service.ts        # Dados do dashboard
```

**Padrão de Service:**
```typescript
// Exemplo de estrutura
export async function getUsers() {
  return apiRequest('/users');
}

export async function createUser(data: CreateUserRequest) {
  return apiRequest('/users', {
    method: 'POST',
    body: data
  });
}
```

#### 1.4 - API Client (`src/api/`)
**Responsabilidade:** Requisições HTTP

```
api/
├── client.ts              # HTTP client base
├── auth.ts                # Endpoints de auth
├── users.ts               # Endpoints de usuários
├── documents.ts
├── workorders.ts
├── announcements.ts
├── condos.ts
├── servicedesk.ts
├── reurb.ts
├── home.ts
└── password.ts
```

**Funcionalidades:**
- Centraliza URLs de endpoints
- Gerencia headers (Authorization)
- Trata erros (401, 500, etc)
- Inclui JWT token automaticamente

#### 1.5 - Contexts (`src/contexts/`)
**Responsabilidade:** Estado global (Global State)

```
contexts/
└── AuthContext.tsx        # Autenticação global
```

**Dados armazenados:**
```typescript
{
  user: AuthUser | null     // Dados do usuário
  isAuthenticated: boolean  // Se está logado
  isLoading: boolean        // Se está carregando
  login: (data) => void     // Função login
  logout: () => void        // Função logout
  updateUser: (data) => void
}
```

#### 1.6 - Hooks (`src/hooks/`)
**Responsabilidade:** Lógica reutilizável

```
hooks/
├── use-mobile.tsx         # Detectar dispositivo móvel
└── use-toast.ts           # Notificações
```

#### 1.7 - Utilitários (`src/lib/`)
**Responsabilidade:** Funções auxiliares

```
lib/
├── utils.ts               # Funções gerais
└── whatsapp.ts            # Integração WhatsApp
```

---

## 2️⃣ Fluxos Principais

### Fluxo de Autenticação

```
1. Usuário acessa /login
   ↓
2. Preenche email e senha
   ↓
3. Clica "Entrar"
   ↓
4. LoginPage chama auth.service.performLogin()
   ↓
5. performLogin() chama apiRequest('/auth/login', {email, password})
   ↓
6. API Client envia requisição POST para Backend (8081)
   ↓
7. Backend valida credenciais
   ↓
8. Backend retorna {token, user}
   ↓
9. Frontend armazena token em localStorage
   ↓
10. AuthContext.setUser() atualiza estado global
   ↓
11. Usuário é redirecionado para /dashboard
```

### Fluxo de Requisição Autenticada

```
Component precisa de dados
   ↓
Chama service.getData()
   ↓
Service chama apiRequest('/endpoint')
   ↓
API Client:
   - Pega JWT do localStorage
   - Adiciona no header: Authorization: Bearer {JWT}
   - Envia requisição
   ↓
Backend recebe:
   - Valida JWT
   - Se válido: processa requisição
   - Se inválido (401): retorna erro
   ↓
Se 401 (expirado):
   - Frontend limpa localStorage
   - Redireciona para /login
```

### Fluxo de Upload de Documento

```
Usuário acessa DocumentUploadForm
   ↓
Seleciona arquivo (File)
   ↓
Clica "Enviar"
   ↓
Component chama document.service.uploadDocument(file)
   ↓
Service cria FormData com arquivo
   ↓
Envia via apiRequest('/documents/upload', {method: POST, body: formData})
   ↓
Backend recebe arquivo
   ↓
Backend salva no storage
   ↓
Backend retorna {fileId, fileName, url}
   ↓
Frontend exibe mensagem de sucesso
   ↓
Frontend recarrega lista de documentos
```

---

## 3️⃣ Padrões e Convenções

### Convenção de Nomes

```
✅ Components:        PascalCase (AdminUsersList.tsx)
✅ Services:          camelCase com sufixo .service (user.service.ts)
✅ Hooks:             camelCase com prefixo use- (useAuth, use-mobile)
✅ Funções:           camelCase (fetchUsers, handleClick)
✅ Variáveis:         camelCase (userName, isLoading)
✅ Constantes:        UPPER_SNAKE_CASE (API_BASE_URL)
✅ Interfaces/Types:  PascalCase (AuthUser, LoginRequest)
```

### Estrutura de um Component

```typescript
// 1. Imports
import { useState, useEffect } from 'react';
import { useAuth } from '@/contexts/AuthContext';
import { Button } from '@/components/ui/button';

// 2. Types/Interfaces
interface ComponentProps {
  title: string;
  onSave?: () => void;
}

// 3. Component
export function MyComponent({ title, onSave }: ComponentProps) {
  // Hooks
  const [state, setState] = useState('');
  const { user } = useAuth();
  
  // Effects
  useEffect(() => {
    // lógica
  }, []);
  
  // Handlers
  const handleClick = () => {
    // ação
  };
  
  // Render
  return (
    <div>
      <h1>{title}</h1>
      <Button onClick={handleClick}>Click</Button>
    </div>
  );
}
```

### Estrutura de um Service

```typescript
// 1. Imports
import { apiRequest } from '@/api/client';
import type { User, CreateUserRequest } from '@/types';

// 2. Funções (sem classe, apenas funções)
export async function getUsers(): Promise<User[]> {
  return apiRequest('/users');
}

export async function getUserById(id: string): Promise<User> {
  return apiRequest(`/users/${id}`);
}

export async function createUser(data: CreateUserRequest): Promise<User> {
  return apiRequest('/users', {
    method: 'POST',
    body: data
  });
}

export async function updateUser(id: string, data: Partial<User>): Promise<User> {
  return apiRequest(`/users/${id}`, {
    method: 'PUT',
    body: data
  });
}

export async function deleteUser(id: string): Promise<void> {
  return apiRequest(`/users/${id}`, { method: 'DELETE' });
}
```

---

## 4️⃣ Fluxo de Dados (Data Flow)

```
User interacts with UI
   ↓
Event handler (onClick, onSubmit, etc)
   ↓
Call Service function
   ↓
Service calls apiRequest
   ↓
API Client adds JWT header
   ↓
Backend processes request
   ↓
Backend returns response
   ↓
Service processes response
   ↓
Component updates UI
   ↓
Display to user
```

### Exemplo Completo: Criar Usuário

**1. Page (admin/AdminUsers.tsx)**
```typescript
const handleCreateUser = async (formData: CreateUserRequest) => {
  await user.service.createUser(formData);
  // Recarregar lista
  setUsers(await user.service.getUsers());
};
```

**2. Component (UserForm.tsx)**
```typescript
<form onSubmit={(e) => {
  e.preventDefault();
  onSave(formData);
}}>
  <input name="email" required />
  <input name="name" required />
  <Button type="submit">Criar</Button>
</form>
```

**3. Service (user.service.ts)**
```typescript
export async function createUser(data: CreateUserRequest) {
  return apiRequest('/users', {
    method: 'POST',
    body: data
  });
}
```

**4. API Endpoint**
```typescript
// src/api/users.ts
export async function createUser(data: CreateUserRequest) {
  return apiRequest('/users', {
    method: 'POST',
    body: data
  });
}
```

**5. Backend (http://localhost:8081/api/users)**
```
POST /api/users
Authorization: Bearer {JWT_TOKEN}
Content-Type: application/json

{
  "email": "novo@email.com",
  "name": "Novo Usuário"
}
```

---

## 5️⃣ Gestão de Estado

### Tipos de Estado

1. **Local State** (useState)
   - Dados de um component
   - Exemplo: form inputs, modal open/close

2. **Global State** (Context API)
   - Dados compartilhados
   - Exemplo: usuário logado (AuthContext)

3. **Server State** (React Query)
   - Dados do servidor (opcional neste projeto)
   - Exemplo: lista de usuários, tickets

4. **URL State** (React Router)
   - Parâmetros na URL
   - Exemplo: `/users/{id}`, `/tickets?page=1`

### Padrão de Estado

```typescript
// ❌ Evitar
const [userData, setUserData] = useState(null);
useEffect(() => {
  fetch('/users').then(setUserData);
}, []);

// ✅ Preferir
const { user } = useAuth(); // Vem do Context
const [isLoading, setIsLoading] = useState(false);
```

---

## 6️⃣ Roteamento

### React Router Configuration

```typescript
// App.tsx
<Routes>
  <Route path="/" element={<Index />} />
  <Route path="/login" element={<LoginPage />} />
  <Route path="/register" element={<RegisterPage />} />
  
  <Route element={<ProtectedRoute><AppLayout /></ProtectedRoute>}>
    <Route path="/dashboard" element={<Dashboard />} />
    
    <Route element={<ProtectedRoute allowedRoles={['ADMIN']}>
      <Route path="/admin/*" element={<AdminHome />} />
    </ProtectedRoute>}
    
    <Route element={<ProtectedRoute allowedRoles={['RESIDENT']}>
      <Route path="/user/*" element={<UserHome />} />
    </ProtectedRoute>}
  </Route>
  
  <Route path="*" element={<NotFound />} />
</Routes>
```

### Rotas Protegidas

```typescript
// ProtectedRoute.tsx
export function ProtectedRoute({ 
  children, 
  allowedRoles 
}: Props) {
  const { isAuthenticated, user } = useAuth();
  
  if (!isAuthenticated) {
    return <Navigate to="/login" />;
  }
  
  if (allowedRoles && !allowedRoles.includes(user?.role)) {
    return <Navigate to="/unauthorized" />;
  }
  
  return children;
}
```

---

## 7️⃣ Segurança

### Token JWT

```
Armazenamento: localStorage.eav_token
Envio: Authorization header em cada request
Expiração: Definida no backend
```

### CORS

```
Backend deve aceitar requisições de:
http://localhost:8080 (desenvolvimento)
https://seudominio.com (produção)
```

### Proteção de Dados

```typescript
// Senha
❌ Nunca enviar senha em localStorage
✅ Apenas JWT token em localStorage

// Dados sensíveis
❌ Nunca expor API keys
✅ Manter em variáveis de ambiente (backend)
```

---

## 8️⃣ Performance

### Otimizações

```typescript
// 1. Lazy loading de componentes
const AdminPage = lazy(() => import('./AdminPage'));

// 2. Memoização
export const UserCard = memo(function UserCard({ user }) {
  return <div>{user.name}</div>;
});

// 3. Code splitting automático com Vite
// Cada página é um chunk separado

// 4. React Query caching (se implementado)
const { data: users } = useQuery(['users'], getUsers, {
  staleTime: 5 * 60 * 1000, // 5 minutos
});
```

---

## 9️⃣ Tratamento de Erros

### Estrutura

```typescript
// Services capturam e tratam erros
export async function getUsers() {
  try {
    return await apiRequest('/users');
  } catch (error) {
    console.error('Erro ao buscar usuários:', error);
    throw error; // Propagar para o component
  }
}

// Components tratam erros da UI
const [error, setError] = useState(null);

useEffect(() => {
  getUsers()
    .catch(err => setError(err.message));
}, []);
```

### Tipos de Erro

```typescript
// 401 - Não autenticado
// → Redirecionar para login

// 403 - Sem permissão
// → Mostrar "Sem acesso"

// 404 - Não encontrado
// → Mostrar página 404

// 500 - Erro servidor
// → Mostrar "Erro ao processar"
```

---

## 🔟 Testes

### Estrutura

```typescript
// Vitest + Testing Library

describe('LoginPage', () => {
  test('deve fazer login com credenciais válidas', () => {
    // Arrange
    render(<LoginPage />);
    
    // Act
    fireEvent.change(screen.getByLabelText(/email/i), {
      target: { value: 'test@email.com' }
    });
    
    // Assert
    expect(screen.getByDisplayValue('test@email.com')).toBeInTheDocument();
  });
});
```

---

## Resumo da Arquitetura

| Camada | Tecnologia | Responsabilidade |
|--------|-----------|------------------|
| **UI** | React Components | Renderizar interface |
| **Logic** | Services | Lógica de negócio |
| **HTTP** | API Client | Comunicação com backend |
| **State** | Context API | Estado global |
| **Routing** | React Router | Navegação |
| **Backend** | Java Spring Boot | Processamento de dados |
| **Database** | MySQL/PostgreSQL | Persistência |

---

**Desenvolvido com ❤️ para a Árvore da Vida**
