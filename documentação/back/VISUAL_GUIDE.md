# 🎯 Guia Visual - EAV API

Referência visual rápida da arquitetura e estrutura do projeto.

## 🏗️ Arquitetura em Camadas

```
┌─────────────────────────────────────────────────────┐
│          CLIENTE HTTP (Navegador/App/Postman)      │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP Request
                       ▼
┌─────────────────────────────────────────────────────┐
│         CONTROLLER LAYER (Endpoints REST)           │
│  UploadDocumentEndpoint, LoginEndpoint, etc        │
│  ├─ Valida entrada                                  │
│  ├─ Extrai usuário do JWT                          │
│  └─ Delega para Service                             │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│         SERVICE LAYER (Lógica de Negócio)          │
│  UploadDocumentService, UserService, etc           │
│  ├─ Valida regras                                   │
│  ├─ Coordena Repositories                           │
│  ├─ Chama APIs externas (Google Drive)             │
│  └─ Registra auditoria                              │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│        REPOSITORY LAYER (Acesso aos Dados)         │
│  DocumentRepository, UserRepository, etc            │
│  └─ Spring Data MongoDB                             │
└──────────────────────┬──────────────────────────────┘
                       │
                       ▼
┌─────────────────────────────────────────────────────┐
│              MONGODB DATABASE                       │
│  ├─ users                                            │
│  ├─ documents                                        │
│  ├─ announcements                                    │
│  ├─ workorders                                       │
│  └─ ...                                              │
└─────────────────────────────────────────────────────┘
```

---

## 📁 Estrutura de Diretórios

```
SRC/MAIN/JAVA/BR/COM/EAV/PROJECT/
│
├── 🎯 ProjectApplication.java (classe main)
│
├── 📋 CONTROLLER/ (Endpoints REST)
│   ├── auth/ (Login, Logout, Register)
│   ├── user/ (CRUD de usuários)
│   ├── document/ (Upload, Download de docs) ← Seu arquivo está aqui!
│   ├── announcement/ (Anúncios)
│   ├── condo/ (Condomínios)
│   ├── workorder/ (Chamados)
│   ├── reurb/ (REURB)
│   ├── servicedesk/ (Tickets)
│   └── dashboard/ (Estatísticas)
│
├── ⚙️ SERVICE/ (Lógica de Negócio)
│   ├── auth/
│   ├── user/
│   ├── document/ ← UploadDocumentService
│   ├── announcement/
│   ├── condo/
│   ├── workorder/
│   ├── reurb/
│   ├── servicedesk/
│   ├── dashboard/
│   └── notification/
│
├── 🗂️ DOMAIN/ (Modelos)
│   ├── model/ (Entidades MongoDB)
│   │   ├── User.java
│   │   ├── Document.java
│   │   ├── Announcement.java
│   │   ├── Condo.java
│   │   ├── WorkOrder.java
│   │   └── ...
│   ├── enums/ (Enumerações)
│   │   ├── UserRole.java
│   │   ├── Visibility.java
│   │   ├── AttachmentType.java
│   │   ├── Priority.java
│   │   └── ...
│   ├── repository/ (Interfaces Repository)
│   │   ├── UserRepository.java
│   │   ├── DocumentRepository.java
│   │   ├── AnnouncementRepository.java
│   │   └── ...
│   └── valueobject/ (Value Objects)
│       ├── Email.java
│       ├── PhoneNumber.java
│       └── ...
│
├── 📨 DTO/ (Data Transfer Objects)
│   ├── request/ (Input)
│   │   ├── CreateDocumentRequest.java
│   │   ├── LoginRequest.java
│   │   ├── CreateUserRequest.java
│   │   └── ...
│   ├── response/ (Output)
│   │   ├── DocumentUploadResponse.java
│   │   ├── LoginResponse.java
│   │   ├── UserResponse.java
│   │   └── ...
│   └── internal/ (Interno)
│       ├── JwtClaims.java
│       └── ...
│
├── ⚠️ EXCEPTION/ (Exceções)
│   ├── ResourceNotFoundException.java
│   ├── UnauthorizedException.java
│   ├── ForbiddenException.java
│   ├── BusinessRuleException.java
│   └── ...
│
├── ⚙️ CONFIG/ (Configurações)
│   ├── SecurityConfig.java (Spring Security + JWT)
│   ├── GoogleDriveConfig.java (Google Drive)
│   ├── GoogleDriveProperties.java
│   ├── MongoConfig.java (MongoDB)
│   └── GlobalExceptionHandlerConfig.java (Tratamento de erros)
│
├── 🔌 CLIENT/ (APIs Externas)
│   ├── GoogleDriveApiClient.java
│   ├── FileStorageClient.java
│   └── Utils.java
│
└── 🔧 SHARED/ (Compartilhado)
    ├── security/ (JWT, UserDetails)
    ├── audit/ (Auditoria)
    ├── id/ (Geração de IDs)
    └── job/ (Jobs agendados)
```

---

## 🔄 Fluxo: Upload de Documento (Seu Arquivo)

```
1. HTTP Request
   POST /api/documents/upload
   Authorization: Bearer {token}
   Content-Type: multipart/form-data
   ↓
2. UploadDocumentEndpoint (controller)
   - Recebe MultipartFile
   - Valida @Valid
   - Extrai usuário do JWT
   ↓
3. UploadDocumentService (service)
   - Valida arquivo (tipo, tamanho)
   - Valida businessRules
   ↓
4. GoogleDriveApiClient (client)
   - Faz upload do arquivo
   - Retorna fileId
   ↓
5. DocumentRepository (repository)
   - Salva Document no MongoDB
   ↓
6. Response (HTTP 201 Created)
   {
     "id": "...",
     "fileName": "documento.pdf",
     "googleDriveUrl": "https://...",
     "visibility": "PRIVATE"
   }
```

---

## 🔐 Fluxo: Autenticação JWT

```
1. Usuario faz login
   POST /api/auth/login
   {"email":"user@example.com","password":"senha123"}
   ↓
2. LoginService valida credenciais
   - Email + Password do banco
   - Compara com hash
   ↓
3. TokenService gera JWT
   Header: {alg: HS256}
   Payload: {userId, email, roles, exp}
   Signature: HMAC-SHA256(secret)
   ↓
4. Cliente recebe token
   "eyJhbGciOiJIUzI1NiIs..."
   ↓
5. Cliente envia em requisições
   Authorization: Bearer {token}
   ↓
6. SecurityConfig valida
   - Extrai claims
   - Popula SecurityContext
   ↓
7. @PreAuthorize verifica roles
   ✓ Autorizado → Executa
   ✗ Negado → 403 Forbidden
```

---

## 📊 Modelos Principais (MongoDB)

### User
```json
{
  "_id": ObjectId,
  "email": "user@example.com",
  "passwordHash": "$2a$10$...",
  "name": "Nome Usuário",
  "role": "ADMIN|USER|GUEST",
  "createdAt": ISODate,
  "lastLogin": ISODate
}
```

### Document
```json
{
  "_id": ObjectId,
  "title": "Documento",
  "fileName": "documento.pdf",
  "attachmentType": "PDF|WORD|EXCEL|IMAGE|VIDEO",
  "googleDriveUrl": "https://...",
  "visibility": "PRIVATE|CONDO|PUBLIC",
  "userId": ObjectId,
  "uploadedAt": ISODate
}
```

### Announcement
```json
{
  "_id": ObjectId,
  "title": "Anúncio",
  "content": "Conteúdo",
  "author": "user@example.com",
  "visibility": "PRIVATE|CONDO|PUBLIC",
  "publishedAt": ISODate
}
```

---

## 🔑 Enum: UserRole

```java
enum UserRole {
  ADMIN      // Acesso total
  USER       // Acesso limitado
  GUEST      // Apenas leitura
}
```

Usado em: `@PreAuthorize("hasRole('ADMIN')")`

---

## 📝 Enum: Visibility

```java
enum Visibility {
  PRIVATE    // Apenas proprietário
  CONDO      // Todos do condomínio
  PUBLIC     // Público (logado)
}
```

---

## ⭐ Padrões de Design

### 1️⃣ Dependency Injection
```java
@Service
@RequiredArgsConstructor
public class MyService {
    private final MyRepository repo;  // Injetado
}
```

### 2️⃣ Repository Pattern
```java
@Repository
public interface UserRepository 
    extends MongoRepository<User, String> {
    Optional<User> findByEmail(String email);
}
```

### 3️⃣ Service Layer
```java
@Service
public class UserService {
    public UserResponse createUser(CreateUserRequest req) {
        // Validação
        // Salvar
        // Retornar response
    }
}
```

### 4️⃣ DTO Pattern
```java
// Request (entrada)
@Data
public class CreateUserRequest {
    @Email String email;
    @NotBlank String password;
}

// Response (saída)
@Data
public class UserResponse {
    String id;
    String email;
    String name;
}
```

---

## 🛠️ Tecnologias

```
┌──────────────────────────┐
│   Spring Boot 3.1.5      │  Framework web
├──────────────────────────┤
│   Java 21                │  Linguagem
├──────────────────────────┤
│   MongoDB                │  Banco de dados NoSQL
├──────────────────────────┤
│   Spring Security + JWT  │  Autenticação/Autorização
├──────────────────────────┤
│   Spring Data MongoDB    │  ORM
├──────────────────────────┤
│   Google Drive API       │  Armazenamento de arquivos
├──────────────────────────┤
│   Lombok                 │  Redução de boilerplate
├──────────────────────────┤
│   Maven                  │  Gerenciador de dependências
└──────────────────────────┘
```

---

## 📚 Links Úteis

- [README.md](./README.md) - Overview
- [ARCHITECTURE.md](./ARCHITECTURE.md) - Detalhes de arquitetura
- [ESTRUTURA_PROJETO.md](./ESTRUTURA_PROJETO.md) - Estrutura completa
- [CONTRIBUTING.md](./CONTRIBUTING.md) - Como contribuir

---

**Última atualização**: Março 2026
