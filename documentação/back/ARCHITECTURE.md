# Arquitetura da EAV API

## 📐 Visão Geral da Arquitetura

A EAV API segue uma **arquitetura em camadas (Layered Architecture)** com separação clara de responsabilidades. Cada camada tem funções bem definidas e se comunica através de interfaces claras.

```
┌─────────────────────────────────────────┐
│         API REST (HTTP Requests)        │
├─────────────────────────────────────────┤
│       Controller Layer (Endpoints)      │
│  - Validação de requisições             │
│  - Roteamento                           │
│  - Conversão de formatos                │
├─────────────────────────────────────────┤
│       Service Layer (Lógica)            │
│  - Regras de negócio                    │
│  - Orquestração                         │
│  - Transações                           │
├─────────────────────────────────────────┤
│    Repository Layer (Persistência)      │
│  - Acesso aos dados                     │
│  - Spring Data MongoDB                  │
├─────────────────────────────────────────┤
│      Domain Layer (Modelos)             │
│  - Entidades                            │
│  - Value Objects                        │
│  - Enums                                │
├─────────────────────────────────────────┤
│        External Services                │
│  - Google Drive API                     │
│  - OpenAI API                           │
│  - Banco de Dados (MongoDB)             │
└─────────────────────────────────────────┘
```

## 🏗️ Componentes Principais

### 1. Controller Layer (`controller/`)

**Responsabilidade**: Receber requisições HTTP, validar entrada e retornar respostas.

Estrutura:
```
controller/
├── Base*Endpoint.java          # Classes base com funcionalidades comuns
├── auth/
│   ├── LoginEndpoint
│   ├── LogoutEndpoint
│   └── RegisterEndpoint
├── user/
│   ├── GetUserEndpoint
│   ├── UpdateUserEndpoint
│   └── ListUsersEndpoint
├── document/
│   ├── UploadDocumentEndpoint
│   ├── GetDocumentEndpoint
│   └── ListDocumentsEndpoint
├── announcement/
│   ├── CreateAnnouncementEndpoint
│   ├── UpdateAnnouncementEndpoint
│   └── ListAnnouncementsEndpoint
├── condo/
│   ├── CreateCondoEndpoint
│   ├── UpdateCondoEndpoint
│   └── ListCondosEndpoint
├── workorder/
│   ├── CreateWorkOrderEndpoint
│   ├── UpdateWorkOrderEndpoint
│   └── ListWorkOrdersEndpoint
├── reurb/
│   ├── CreateReurbEndpoint
│   └── ListReurbEndpoint
├── servicedesk/
│   ├── CreateTicketEndpoint
│   └── ListTicketsEndpoint
└── dashboard/
    └── GetDashboardStatsEndpoint
```

**Padrão**: Cada endpoint é uma classe separada que estende uma classe base, responsável por apenas um recurso ou operação.

**Exemplo** (`UploadDocumentEndpoint.java`):
```java
@RestController
@RequestMapping("/api/documents")
@RequiredArgsConstructor
public class UploadDocumentEndpoint extends BaseDocumentEndpoint {
    // Responsável apenas por receber e validar requisição
    // Delega a lógica para o service
}
```

### 2. Service Layer (`service/`)

**Responsabilidade**: Implementar toda a lógica de negócio da aplicação.

Estrutura:
```
service/
├── auth/
│   ├── LoginService
│   ├── LogoutService
│   └── AuthenticationService
├── user/
│   ├── UserService
│   └── UserValidationService
├── document/
│   ├── UploadDocumentService
│   ├── DocumentService
│   └── DocumentValidationService
├── announcement/
│   └── AnnouncementService
├── condo/
│   └── CondoService
├── workorder/
│   └── WorkOrderService
├── reurb/
│   └── ReurbService
├── servicedesk/
│   └── ServiceDeskService
├── dashboard/
│   └── DashboardService
└── notification/
    └── NotificationService
```

**Responsabilidades típicas de um Service**:
- Validação de regras de negócio
- Coordenação entre repositórios
- Transações de dados
- Chamadas a APIs externas
- Manipulação de erros

**Exemplo**:
```java
@Service
@RequiredArgsConstructor
public class UploadDocumentService {
    private final DocumentRepository documentRepository;
    private final GoogleDriveApiClient googleDriveClient;
    
    public DocumentUploadResponse uploadDocument(CreateDocumentRequest request, String userId) {
        // 1. Validar arquivo
        // 2. Fazer upload no Google Drive
        // 3. Salvar metadados no MongoDB
        // 4. Retornar resposta
    }
}
```

### 3. Repository Layer (`domain/repository/`)

**Responsabilidade**: Abstração para acesso aos dados. Implementa operações CRUD.

```java
@Repository
public interface DocumentRepository extends MongoRepository<Document, String> {
    List<Document> findByUserId(String userId);
    List<Document> findByVisibility(Visibility visibility);
    Document findByIdAndUserId(String id, String userId);
}
```

**Spring Data MongoDB** fornece:
- Operações CRUD automáticas
- Queries customizadas
- Paginação e sorting

### 4. Domain Layer (`domain/`)

**Responsabilidade**: Modelos de dados, entidades e conceitos de negócio.

Estrutura:
```
domain/
├── model/
│   ├── User.java
│   ├── Document.java
│   ├── Announcement.java
│   ├── Condo.java
│   ├── WorkOrder.java
│   ├── Reurb.java
│   ├── ServiceDesk.java
│   ├── Dashboard.java
│   └── Audit.java
├── enums/
│   ├── AttachmentType.java
│   ├── Visibility.java
│   ├── UserRole.java
│   ├── WorkOrderStatus.java
│   ├── AuditAction.java
│   └── ...
├── repository/
│   ├── UserRepository.java
│   ├── DocumentRepository.java
│   └── ...
└── valueobject/
    ├── Email.java
    ├── PhoneNumber.java
    └── ...
```

**Entidades principais**:

#### User
- Email
- Senha (hash)
- Nome
- Papel (Role)
- Data de criação
- Último login

#### Document
- Título
- Tipo (enum AttachmentType)
- URL Google Drive
- Visibilidade (PRIVATE, PUBLIC, CONDO)
- Proprietário
- Data de upload
- Auditoria

#### Announcement
- Título
- Conteúdo
- Autor
- Data de publicação
- Status
- Condomínio associado

#### WorkOrder
- Título
- Descrição
- Status
- Prioridade
- Responsável
- Data de criação
- Data de conclusão

#### Condo
- Nome
- Endereço
- CNPJ
- Informações de contato
- Documentos

#### Reurb (Centro de Reabilitação Urbana)
- Informações do imóvel
- Situação legal
- Documentação
- Status do processo

### 5. Configuration Layer (`config/`)

Configurações da aplicação:

```
config/
├── SecurityConfig.java          # Spring Security
├── GoogleDriveConfig.java       # Google Drive API
├── GoogleDriveProperties.java   # Propriedades do Drive
├── MongoConfig.java             # MongoDB
└── GlobalExceptionHandlerConfig.java  # Tratamento de exceções
```

#### SecurityConfig
```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
    // JWT authentication
    // Authorization rules
    // CORS configuration
}
```

#### GlobalExceptionHandlerConfig
```java
@RestControllerAdvice
public class GlobalExceptionHandlerConfig {
    // Tratamento centralizado de exceções
    // Converte erros em respostas HTTP padrão
}
```

### 6. DTO Layer (`dto/`)

**Data Transfer Objects** para transferência de dados entre camadas.

```
dto/
├── request/
│   ├── CreateDocumentRequest
│   ├── CreateUserRequest
│   ├── CreateAnnouncementRequest
│   ├── CreateWorkOrderRequest
│   └── ...
└── response/
    ├── DocumentUploadResponse
    ├── UserResponse
    ├── AnnouncementResponse
    ├── WorkOrderResponse
    └── ...
```

**Benefícios**:
- Desacoplamento entre camadas
- Validação clara de entrada
- Documentação implícita de contrato API
- Segurança (não expõe todos os campos da entidade)

### 7. Exception Layer (`exception/`)

Exceções customizadas para a aplicação:

```java
public class ResourceNotFoundException extends RuntimeException { }
public class UnauthorizedException extends RuntimeException { }
public class BusinessRuleException extends RuntimeException { }
public class FileUploadException extends RuntimeException { }
```

### 8. Client Layer (`client/`)

Integrações com serviços externos:

```
client/
├── GoogleDriveApiClient.java    # Google Drive API
├── Utils.java                    # Utilitários
└── FileStorageClient.java       # Armazenamento genérico
```

### 9. Shared Layer (`shared/`)

Funcionalidades compartilhadas:

```
shared/
├── audit/                       # Auditoria (quem fez quê e quando)
├── id/                          # Geração de IDs
├── job/                         # Jobs agendados
└── security/                    # Segurança e autenticação
```

## 🔄 Fluxo de Requisição

Exemplo: Upload de documento

```
1. HTTP Request
   ↓
2. UploadDocumentEndpoint
   - Recebe MultipartFile
   - Valida entrada (@Valid)
   - Extrai dados do usuário (JWT)
   ↓
3. UploadDocumentService
   - Valida arquivo (tipo, tamanho)
   - Chama GoogleDriveApiClient
   - Salva metadados via DocumentRepository
   - Registra auditoria
   ↓
4. GoogleDriveApiClient
   - Faz upload do arquivo
   - Retorna URL do arquivo
   ↓
5. DocumentRepository
   - Salva entidade Document no MongoDB
   ↓
6. Retorna DocumentUploadResponse
   ↓
7. HTTP Response (201 Created)
```

## 🔐 Segurança

### Fluxo de Autenticação (JWT)

```
1. Login (POST /api/auth/login)
   - Email + Senha → LoginService
   - Valida credenciais
   - Gera JWT Token
   ↓
2. Cliente recebe Token e armazena
   ↓
3. Requisições subsequentes
   - Authorization: Bearer {token}
   ↓
4. SecurityConfig valida Token
   - Extrai claims (userId, roles)
   - Popula SecurityContext
   ↓
5. @PreAuthorize verifica roles
   - Se autorizado → executa endpoint
   - Se não autorizado → 403 Forbidden
```

### JWT Claims

```json
{
  "sub": "user@example.com",
  "userId": "507f1f77bcf86cd799439011",
  "roles": ["ROLE_ADMIN"],
  "iat": 1678891200,
  "exp": 1678894800
}
```

## 📊 Fluxo de Dados

### Padrão Request-Response

```
Request:
{
  "email": "user@example.com",
  "password": "senha123"
}
    ↓
Controller → Service → Repository → MongoDB
    ↓
Response:
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "userId": "507f1f77bcf86cd799439011",
  "email": "user@example.com",
  "role": "ADMIN"
}
```

## 🗄️ Banco de Dados (MongoDB)

### Estrutura do MongoDB

Coleções principais:
- `users` - Usuários da aplicação
- `documents` - Documentos e anexos
- `announcements` - Comunicados
- `condos` - Condomínios
- `workorders` - Chamados de serviço
- `reurbs` - Dados REURB
- `servicedesk` - Tickets
- `audit` - Log de auditoria

### Exemplo de Documento (User)

```json
{
  "_id": ObjectId("507f1f77bcf86cd799439011"),
  "email": "admin@example.com",
  "passwordHash": "$2a$10$...",
  "name": "Admin User",
  "role": "ADMIN",
  "createdAt": ISODate("2026-03-15T10:30:00Z"),
  "lastLogin": ISODate("2026-03-15T14:45:00Z"),
  "active": true
}
```

## 🔌 Integrações Externas

### Google Drive API

- **Autenticação**: Arquivo `google-drive.json` com Service Account
- **Operações**:
  - Upload de arquivos
  - Download de arquivos
  - Listagem de arquivos
  - Deleção de arquivos
- **Pasta**: Configurada via `GOOGLE_DRIVE_FOLDER_ID`

### OpenAI API (Potencial)

- Cliente já configurado no pom.xml
- Pronto para integrações de IA
- Uso: Análise de documentos, sugestões, etc

## ⚙️ Configurações

### Application Properties

#### `application.properties`
Configurações padrão compartilhadas:
- Porta do servidor (8081)
- Timezone (São Paulo)
- Logging

#### `application-dev.properties`
Desenvolvimento:
- MongoDB local ou remoto em dev
- Logs em DEBUG
- Relaxamento de validações

#### `application-prod.properties`
Produção:
- MongoDB em produção
- Logs em INFO
- Validações rigorosas
- HTTPS obrigatório

## 🎯 Padrões de Design

### 1. Dependency Injection (Spring)
```java
@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository;  // Injetado via construtor
    private final PasswordEncoder passwordEncoder; // Injetado via construtor
}
```

### 2. Builder Pattern (Lombok)
```java
CreateDocumentRequest request = CreateDocumentRequest.builder()
    .file(file)
    .attachmentType(AttachmentType.PDF)
    .fileName("documento.pdf")
    .build();
```

### 3. Repository Pattern
```java
public interface DocumentRepository extends MongoRepository<Document, String> {
    List<Document> findByUserId(String userId);
}
```

### 4. Service Locator (Spring Beans)
```java
@Service
public class MyService {
    // Spring localiza e injeta automaticamente
}
```

## 📈 Performance

### Indexação no MongoDB

Indexes criados automaticamente por Spring Data:
- `users._id` (primária)
- `documents.userId`
- `documents.visibility`
- `announcements.condoId`
- etc

### Cache (Considerações)

Pode ser implementado com:
- Spring Cache abstraction
- Redis
- Ehcache

Ideal para:
- Dados de condomínios (muitas leituras)
- Configurações
- Papéis de usuário

## 🧪 Testabilidade

Arquitetura favorece testes unitários:

```java
@ExtendWith(MockitoExtension.class)
class UploadDocumentServiceTest {
    @Mock
    private DocumentRepository documentRepository;
    
    @Mock
    private GoogleDriveApiClient googleDriveClient;
    
    @InjectMocks
    private UploadDocumentService service;
    
    // Testes podem mockar dependências facilmente
}
```

## 🚀 Escalabilidade

### Melhorias Futuras

1. **Cache Distribution**
   - Implementar Redis para cache distribuído
   - Melhorar performance em leitura

2. **Database Replication**
   - MongoDB Replica Set
   - Alta disponibilidade

3. **Load Balancing**
   - Múltiplas instâncias da API
   - Nginx/HAProxy na frente

4. **Async Processing**
   - RabbitMQ para jobs assíncronos
   - Processamento de documentos em background

5. **Microservices** (longo prazo)
   - Separar serviços por domínio
   - API Gateway central

## 📚 Referências

- [Spring Boot Documentation](https://spring.io/projects/spring-boot)
- [Spring Data MongoDB](https://spring.io/projects/spring-data-mongodb)
- [Spring Security](https://spring.io/projects/spring-security)
- [JWT Best Practices](https://tools.ietf.org/html/rfc7519)

---

**Última atualização**: Março 2026
