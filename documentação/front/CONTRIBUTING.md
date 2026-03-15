# 📚 Guia de Desenvolvimento - Boas Práticas

## Bem-vindo ao EAV App! 👋

Este documento contém orientações para desenvolvedores que vão trabalhar no projeto.

---

## 1️⃣ Setup Inicial

### Clonar e Preparar

```bash
# Clonar repositório
git clone <repository-url>
cd eav-app

# Instalar dependências
npm install

# Configurar ambiente
cp .env.example .env
# Editar .env com as variáveis corretas

# Iniciar desenvolvimento
npm run dev
```

### Verificar Setup

```bash
# Verificar se tudo está funcionando
curl http://localhost:8080  # Frontend
curl http://localhost:8081/api/health  # Backend
```

---

## 2️⃣ Estrutura de Pastas e Organização

### Regra de Ouro

**Coloque cada coisa em seu lugar!**

```
❌ Evitar: src/components/pages/admin/AdminUsers.tsx
✅ Preferir: src/pages/admin/AdminUsers.tsx
```

### Organização por Funcionalidade

```
src/
├── api/
│   ├── client.ts           # Cliente HTTP (não modificar)
│   └── [feature].ts        # Um arquivo por feature
├── services/
│   └── [feature].service.ts # Serviço da feature
├── components/
│   ├── [feature]/           # Pasta para componentes da feature
│   │   ├── FeatureList.tsx
│   │   ├── FeatureForm.tsx
│   │   └── FeatureCard.tsx
│   ├── layout/             # Layout compartilhado
│   ├── ui/                 # Shadcn components
│   └── ProtectedRoute.tsx
└── pages/
    ├── [feature]/          # Pasta para páginas da feature
    │   ├── FeaturePage.tsx
    │   └── FeatureDetail.tsx
    ├── shared/             # Páginas compartilhadas
    └── admin/
```

---

## 3️⃣ Padrões de Código

### Componentes React

#### ❌ Evitar

```typescript
// Sem tipos
export function UserList(props) {
  const [users, setUsers] = useState(undefined);
  
  useEffect(() => {
    fetch('/api/users').then(setUsers);
  }, []);
  
  return users?.map(u => <div key={u}>{u.name}</div>);
}

// Lógica misturada
import { apiRequest } from '@/api/client';
```

#### ✅ Preferir

```typescript
import { useEffect, useState } from 'react';
import { getUsers } from '@/services/user.service';
import type { User } from '@/types/user';

interface UserListProps {
  onUserClick?: (user: User) => void;
}

export function UserList({ onUserClick }: UserListProps) {
  const [users, setUsers] = useState<User[]>([]);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const loadUsers = async () => {
      try {
        setIsLoading(true);
        const data = await getUsers();
        setUsers(data);
      } catch (err) {
        setError('Erro ao carregar usuários');
      } finally {
        setIsLoading(false);
      }
    };

    loadUsers();
  }, []);

  if (isLoading) return <div>Carregando...</div>;
  if (error) return <div>{error}</div>;

  return (
    <div>
      {users.map(user => (
        <div key={user.id} onClick={() => onUserClick?.(user)}>
          {user.name}
        </div>
      ))}
    </div>
  );
}
```

### Services

#### ❌ Evitar

```typescript
// Sem tratamento de erro
export function getUsers() {
  return fetch('/users').then(r => r.json());
}

// Sem tipos
export function createUser(data) {
  return apiRequest('/users', { method: 'POST', body: data });
}
```

#### ✅ Preferir

```typescript
import { apiRequest, type ApiError } from '@/api/client';
import type { User, CreateUserRequest } from '@/types/user';

export async function getUsers(): Promise<User[]> {
  try {
    return await apiRequest('/users');
  } catch (error) {
    console.error('Erro ao buscar usuários:', error);
    throw error;
  }
}

export async function createUser(
  data: CreateUserRequest
): Promise<User> {
  try {
    return await apiRequest('/users', {
      method: 'POST',
      body: data
    });
  } catch (error) {
    console.error('Erro ao criar usuário:', error);
    throw error;
  }
}

export async function updateUser(
  id: string,
  data: Partial<User>
): Promise<User> {
  return apiRequest(`/users/${id}`, {
    method: 'PUT',
    body: data
  });
}

export async function deleteUser(id: string): Promise<void> {
  return apiRequest(`/users/${id}`, { method: 'DELETE' });
}
```

### TypeScript - Tipos

#### ❌ Evitar

```typescript
// any é proibido!
function handleData(data: any) {
  return data.value;
}

// Tipos implícitos
const user = { name: 'João', age: 30 };

// Props sem tipos
export function Card(props) {
  return <div>{props.title}</div>;
}
```

#### ✅ Preferir

```typescript
// Tipos explícitos
interface User {
  id: string;
  name: string;
  email: string;
  age: number;
}

interface CardProps {
  title: string;
  subtitle?: string;
}

export function Card({ title, subtitle }: CardProps) {
  return (
    <div>
      <h2>{title}</h2>
      {subtitle && <p>{subtitle}</p>}
    </div>
  );
}

function handleData(data: User): string {
  return data.name;
}
```

---

## 4️⃣ Fluxo de Trabalho

### Antes de Começar

1. **Crie uma branch**
   ```bash
   git checkout -b feature/nome-da-feature
   ```

2. **Instale as dependências**
   ```bash
   npm install
   ```

3. **Inicie o dev server**
   ```bash
   npm run dev
   ```

### Durante o Desenvolvimento

1. **Escreva componentes/services**
2. **Teste localmente** (navegador + console)
3. **Verifique tipos TypeScript**
   ```bash
   npm run lint
   ```

4. **Commit regularmente**
   ```bash
   git add .
   git commit -m "feat: descrição clara"
   ```

### Antes de Push

```bash
# Verificar erros de lint
npm run lint

# Executar testes (se houver)
npm run test

# Build para produção (verificar erros)
npm run build

# Tudo ok? Push!
git push origin feature/nome-da-feature
```

---

## 5️⃣ Convenções de Commit

### Formato

```
<tipo>(<escopo>): <assunto>

<corpo>

<footer>
```

### Tipos

- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Mudanças em documentação
- `style:` Formatação, sem mudanças lógicas
- `refactor:` Reorganização de código
- `perf:` Melhorias de performance
- `test:` Adicionar/modificar testes
- `chore:` Dependências, configuração

### Exemplos

```bash
# Boa ✅
git commit -m "feat(users): adicionar filtro por email"
git commit -m "fix(login): corrigir validação de senha"
git commit -m "docs(readme): atualizar instruções de setup"

# Ruim ❌
git commit -m "arrumei"
git commit -m "WIP: mudanças"
git commit -m "fix bug"
```

---

## 6️⃣ Como Adicionar uma Nova Funcionalidade

### Exemplo: Adicionar "Filtro de Usuários"

#### 1. Criar Type (se necessário)

```typescript
// src/types/user.ts
export interface UserFilters {
  search?: string;
  role?: string;
  status?: 'active' | 'inactive';
}
```

#### 2. Criar Service

```typescript
// src/services/user.service.ts
import { apiRequest } from '@/api/client';
import type { User, UserFilters } from '@/types/user';

export async function getUsers(filters?: UserFilters): Promise<User[]> {
  const params = new URLSearchParams();
  if (filters?.search) params.append('search', filters.search);
  if (filters?.role) params.append('role', filters.role);
  if (filters?.status) params.append('status', filters.status);

  const query = params.toString();
  return apiRequest(`/users${query ? `?${query}` : ''}`);
}
```

#### 3. Criar Componente de Filtro

```typescript
// src/components/users/UserFilter.tsx
import { Input } from '@/components/ui/input';
import { Select } from '@/components/ui/select';
import { Button } from '@/components/ui/button';
import type { UserFilters } from '@/types/user';

interface UserFilterProps {
  onFilter: (filters: UserFilters) => void;
}

export function UserFilter({ onFilter }: UserFilterProps) {
  const [filters, setFilters] = useState<UserFilters>({});

  const handleApply = () => {
    onFilter(filters);
  };

  return (
    <div className="flex gap-4">
      <Input
        placeholder="Buscar..."
        onChange={(e) => setFilters({ ...filters, search: e.target.value })}
      />
      <Select
        onValueChange={(role) => setFilters({ ...filters, role })}
      >
        <option value="">Todos os papéis</option>
        <option value="ADMIN">Admin</option>
        <option value="RESIDENT">Residente</option>
      </Select>
      <Button onClick={handleApply}>Filtrar</Button>
    </div>
  );
}
```

#### 4. Usar na Página

```typescript
// src/pages/admin/AdminUsers.tsx
import { useState, useEffect } from 'react';
import { getUsers } from '@/services/user.service';
import { UserFilter } from '@/components/users/UserFilter';
import { UserList } from '@/components/users/UserList';
import type { User, UserFilters } from '@/types/user';

export function AdminUsers() {
  const [users, setUsers] = useState<User[]>([]);
  const [filters, setFilters] = useState<UserFilters>({});

  const loadUsers = async (newFilters: UserFilters) => {
    const data = await getUsers(newFilters);
    setUsers(data);
  };

  useEffect(() => {
    loadUsers(filters);
  }, [filters]);

  return (
    <div>
      <UserFilter onFilter={setFilters} />
      <UserList users={users} />
    </div>
  );
}
```

---

## 7️⃣ Tratamento de Erros

### Na API

```typescript
// ❌ Evitar
try {
  return await apiRequest('/users');
} catch (error) {
  // ignorar erro
}

// ✅ Preferir
try {
  return await apiRequest('/users');
} catch (error) {
  console.error('Erro ao buscar usuários:', error);
  
  // Tratar diferentes tipos de erro
  if (error instanceof ApiError) {
    if (error.status === 401) {
      // Token expirado, logout
      performLogout();
    }
  }
  
  throw error; // Propagar para o component
}
```

### No Component

```typescript
const [error, setError] = useState<string | null>(null);

const handleSubmit = async (data: CreateUserRequest) => {
  try {
    setError(null);
    await createUser(data);
    // Sucesso
  } catch (error) {
    setError(
      error instanceof Error ? error.message : 'Erro ao criar usuário'
    );
  }
};

return (
  <>
    {error && <Alert variant="destructive">{error}</Alert>}
    {/* form */}
  </>
);
```

---

## 8️⃣ Performance

### React

```typescript
// ❌ Evitar - Re-renders desnecessários
const users = fetchUsers(); // A cada render!

export function UserList() {
  return users.map(u => <UserCard user={u} />);
}

// ✅ Preferir - Memoização
export const UserCard = memo(function UserCard({ user }) {
  return <div>{user.name}</div>;
});

export function UserList() {
  const [users, setUsers] = useState<User[]>([]);
  
  useEffect(() => {
    fetchUsers().then(setUsers);
  }, []);

  return users.map(u => <UserCard key={u.id} user={u} />);
}
```

### CSS

```typescript
// ✅ Usar TailwindCSS classes
<button className="px-4 py-2 bg-blue-500 rounded hover:bg-blue-600">
  Clique aqui
</button>

// ❌ Evitar CSS-in-JS inline
<button style={{ padding: '8px 16px', backgroundColor: 'blue' }}>
  Clique aqui
</button>
```

---

## 9️⃣ Testes

### Estrutura

```bash
npm run test          # Executar testes
npm run test:watch   # Modo watch
```

### Exemplo

```typescript
// src/test/user.service.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { getUsers, createUser } from '@/services/user.service';

describe('user.service', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('deve buscar lista de usuários', async () => {
    const users = await getUsers();
    expect(users).toHaveLength(2);
  });

  it('deve criar novo usuário', async () => {
    const newUser = await createUser({
      email: 'novo@email.com',
      name: 'Novo Usuário'
    });
    expect(newUser.id).toBeDefined();
  });
});
```

---

## 🔟 Debugging

### Console

```typescript
// Usar para debug (remover depois)
console.log('Dados:', data);
console.error('Erro:', error);

// ✅ Melhor: usar condicional
if (process.env.NODE_ENV === 'development') {
  console.log('Debug:', data);
}
```

### DevTools do Browser

1. **Elementos**: Inspecionar HTML
2. **Console**: Ver logs e erros
3. **Network**: Verificar requisições HTTP
4. **Application**: Ver localStorage, cookies

### React DevTools

1. Instalar extensão no navegador
2. Inspecionar componentes
3. Ver props e estado

---

## 1️⃣1️⃣ Checklist antes de Commit

- [ ] Código segue os padrões do projeto
- [ ] TypeScript sem erros (`npm run lint`)
- [ ] Sem `console.log` ou `debugger`
- [ ] Sem `any` types
- [ ] Componentes têm tipos Props
- [ ] Services têm return types
- [ ] Tratamento de erro implementado
- [ ] Testado localmente no navegador
- [ ] Build funciona (`npm run build`)

---

## 1️⃣2️⃣ Recursos Úteis

### Documentação

- [React Docs](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)
- [TailwindCSS](https://tailwindcss.com)
- [Shadcn/ui](https://ui.shadcn.com)
- [Vite Guide](https://vitejs.dev)
- [React Router](https://reactrouter.com)

### Ferramentas

- VS Code Extensions: ESLint, Prettier, TailwindCSS IntelliSense
- Browser: Chrome DevTools, React DevTools
- Terminal: Git, npm, npx

### Comunidade

- Issues do GitHub
- Discussões do time
- Documentação do projeto (README.md, ARCHITECTURE.md)

---

## 1️⃣3️⃣ Troubleshooting Comum

### "Módulo não encontrado"

```bash
# Solução
npm install
# ou
rm -rf node_modules && npm install
```

### "Erro de tipo TypeScript"

```bash
# Verificar erros
npm run lint

# Adicionar tipos corretos
interface Props {
  name: string;
  age: number;
}
```

### "Requisição retorna 404"

```
1. Verificar se backend está rodando (porta 8081)
2. Verificar URL da API em .env
3. Verificar se endpoint existe no backend
4. Verificar Network tab do DevTools
```

### "Erro de CORS"

```
Backend deve ter CORS configurado para:
http://localhost:8080 (desenvolvimento)

Adicionar headers no backend:
Access-Control-Allow-Origin: http://localhost:8080
```

---

## 1️⃣4️⃣ Próximos Passos

1. Leia [ARCHITECTURE.md](./ARCHITECTURE.md) para entender a estrutura
2. Explore o código existente
3. Faça uma pequena mudança (ex: alterar cor de um botão)
4. Abra um Pull Request (PR)
5. Aguarde review do time

---

**Bem-vindo ao time! Boa sorte! 🚀**
