# Estrutura Completa do Projeto EAV API

## 📂 Visão Geral da Estrutura

```
eav-api/
├── 📄 README.md                    ← Você está lendo a documentação
├── 📄 ARCHITECTURE.md              ← Arquitetura da aplicação
├── 📄 ESTRUTURA_PROJETO.md         ← Este arquivo
├── 📄 pom.xml                      ← Dependências Maven
├── 📄 Dockerfile                   ← Configuração Docker
├── 📄 docker-compose.yml           ← Orquestração de serviços
├── 🔑 google-drive.json            ← Credenciais Google Drive
├── 📝 init-mongo.js                ← Script de inicialização MongoDB
├── 🔧 mvnw / mvnw.cmd              ← Maven Wrapper (Linux/Windows)
├── 📦 target/                      ← Arquivos compilados (build)
├── 📁 src/
│   ├── main/
│   │   ├── java/br/com/eav/project/
│   │   │   ├── 🚀 ProjectApplication.java
│   │   │   ├── 📋 controller/              ← Endpoints REST
│   │   │   ├── ⚙️  service/               ← Lógica de negócio
│   │   │   ├── 🗂️  domain/                ← Modelos e dados
│   │   │   ├── 📨 dto/                    ← Data Transfer Objects
│   │   │   ├── ⚠️  exception/             ← Exceções
│   │   │   ├── 🔌 client/                 ← Clientes externos
│   │   │   ├── ⚙️  config/                ← Configurações
│   │   │   └── 🔧 shared/                 ← Utilitários compartilhados
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── application-dev.properties
│   │       ├── application-prod.properties
│   │       ├── google-drive.json
│   │       ├── static/                    ← Arquivos estáticos
│   │       └── templates/                 ← Templates (se usar)
│   └── test/
│       └── java/br/com/eav/project/       ← Testes unitários
├── 📁 tokens/                      ← Cache de autenticação Google Drive
└── 📁 .git/                        ← Versionamento Git
```

## 🚀 Arquivo Principal

### `ProjectApplication.java`
```
src/main/java/br/com/eav/project/ProjectApplication.java
```

Classe responsável por iniciar a aplicação Spring Boot.

```java
@SpringBootApplication       // Habilita auto-configuration
@EnableScheduling            // Habilita jobs agendados
public class ProjectApplication {
    public static void main(String[] args) {
        SpringApplication.run(ProjectApplication.class, args);
    }
}
```

**O que faz**:
- Inicia a aplicação Spring Boot
- Escaneia componentes no pacote e subpacotes
- Aplica auto-configurations
- Habilita suporte a scheduling

---

## 📋 Controller Layer (`controller/`)

Local: `src/main/java/br/com/eav/project/controller/`

Responsável por receber requisições HTTP e retornar respostas.

### Estrutura Base

#### `Base*Endpoint.java`
Classes base para cada domínio que compartilham funcionalidades comuns:

- **`BaseAuthEndpoint`** - Autenticação base
- **`BaseUserEndpoint`** - Gerenciamento de usuários base
- **`BaseDocumentEndpoint`** - Documentos base
- **`BaseAnnouncementEndpoint`** - Anúncios base
- **`BaseCondoEndpoint`** - Condomínios base
- **`BaseWorkOrderEndpoint`** - Chamados base
- **`BaseReurbCenterEndpoint`** - REURB base
- **`BaseServiceDeskEndpoint`** - Service Desk base
- **`BaseDashboardEndpoint`** - Dashboard base

### Subpacotes

#### `auth/`
**Autenticação e Autorização**

Arquivos típicos:
- `LoginEndpoint.java` - POST /api/auth/login
- `LogoutEndpoint.java` - POST /api/auth/logout
- `RegisterEndpoint.java` - POST /api/auth/register
- `RefreshTokenEndpoint.java` - POST /api/auth/refresh

#### `user/`
**Gerenciamento de Usuários**

Arquivos típicos:
- `CreateUserEndpoint.java` - POST /api/users
- `GetUserEndpoint.java` - GET /api/users/{id}
- `UpdateUserEndpoint.java` - PUT /api/users/{id}
- `DeleteUserEndpoint.java` - DELETE /api/users/{id}
- `ListUsersEndpoint.java` - GET /api/users
- `GetCurrentUserEndpoint.java` - GET /api/users/me

#### `document/`
**Upload e Gerenciamento de Documentos**

Arquivos típicos:
- **`UploadDocumentEndpoint.java`** ← Seu arquivo!
  ```
  POST /api/documents/upload
  
  Responsabilidades:
  - Recebe arquivo (multipart/form-data)
  - Valida tipo e tamanho
  - Extrai dados do JWT
  - Delega para UploadDocumentService
  - Retorna DocumentUploadResponse (201 Created)
  ```

- `GetDocumentEndpoint.java` - GET /api/documents/{id}
- `ListDocumentsEndpoint.java` - GET /api/documents
- `DeleteDocumentEndpoint.java` - DELETE /api/documents/{id}
- `DownloadDocumentEndpoint.java` - GET /api/documents/{id}/download

#### `announcement/`
**Comunicados e Anúncios**

- `CreateAnnouncementEndpoint.java`
- `UpdateAnnouncementEndpoint.java`
- `ListAnnouncementsEndpoint.java`
- `DeleteAnnouncementEndpoint.java`

#### `condo/`
**Gerenciamento de Condomínios**

- `CreateCondoEndpoint.java`
- `UpdateCondoEndpoint.java`
- `GetCondoEndpoint.java`
- `ListCondosEndpoint.java`
- `DeleteCondoEndpoint.java`

#### `workorder/`
**Chamados de Serviço**

- `CreateWorkOrderEndpoint.java`
- `UpdateWorkOrderEndpoint.java`
- `GetWorkOrderEndpoint.java`
- `ListWorkOrdersEndpoint.java`
- `AssignWorkOrderEndpoint.java`
- `CloseWorkOrderEndpoint.java`

#### `reurb/`
**Centro de Reabilitação Urbana**

- `CreateReurbEndpoint.java`
- `UpdateReurbEndpoint.java`
- `ListReurbEndpoint.java`
- `GetReurbDocumentsEndpoint.java`

#### `servicedesk/`
**Service Desk / Tickets**

- `CreateTicketEndpoint.java`
- `UpdateTicketEndpoint.java`
- `ListTicketsEndpoint.java`
- `CloseTicketEndpoint.java`
- `AddCommentEndpoint.java`

#### `dashboard/`
**Dashboard e Estatísticas**

- `GetDashboardStatsEndpoint.java` - GET /api/dashboard/stats
- `GetMetricsEndpoint.java` - GET /api/dashboard/metrics

---

## ⚙️ Service Layer (`service/`)

Local: `src/main/java/br/com/eav/project/service/`

Implementa toda a lógica de negócio. Segue o mesmo padrão de subpacotes dos controllers.

### Estrutura

```
service/
├── auth/
│   ├── LoginService.java
│   ├── LogoutService.java
│   ├── AuthenticationService.java
│   └── TokenService.java
├── user/
│   ├── UserService.java
│   ├── UserValidationService.java
│   └── UserCreationService.java
├── document/
│   ├── UploadDocumentService.java
│   ├── DocumentService.java
│   ├── DocumentValidationService.java
│   └── DocumentDeletionService.java
├── announcement/
│   └── AnnouncementService.java
├── condo/
│   └── CondoService.java
├── workorder/
│   ├── WorkOrderService.java
│   └── WorkOrderStatusService.java
├── reurb/
│   └── ReurbService.java
├── servicedesk/
│   └── ServiceDeskService.java
├── dashboard/
│   └── DashboardService.java
└── notification/
    └── NotificationService.java
```

### Exemplo: `UploadDocumentService`

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class UploadDocumentService {
    
    private final DocumentRepository documentRepository;
    private final GoogleDriveApiClient googleDriveClient;
    private final AuditService auditService;
    
    public DocumentUploadResponse uploadDocument(
            CreateDocumentRequest request, 
            String userId) {
        
        // 1. Validar arquivo
        // 2. Fazer upload no Google Drive
        // 3. Salvar metadados no MongoDB
        // 4. Registrar na auditoria
        // 5. Retornar resposta
        
        log.info("Documento {} enviado por {}", request.getFileName(), userId);
        return response;
    }
}
```

**Responsabilidades de um Service**:
- ✅ Validar regras de negócio
- ✅ Coordenar repositórios
- ✅ Gerenciar transações
- ✅ Chamar APIs externas
- ✅ Registrar eventos e auditoria
- ✅ Lançar exceções apropriadas

---

## 🗂️ Domain Layer (`domain/`)

Local: `src/main/java/br/com/eav/project/domain/`

Define os modelos de dados e entidades da aplicação.

### `model/`
Entidades MongoDB:

```
model/
├── User.java
│   - email: String
│   - passwordHash: String
│   - name: String
│   - role: UserRole
│   - createdAt: LocalDateTime
│   - lastLogin: LocalDateTime
│   - active: boolean
│
├── Document.java
│   - id: String
│   - title: String
│   - fileName: String
│   - fileSize: long
│   - attachmentType: AttachmentType
│   - googleDriveUrl: String
│   - visibility: Visibility
│   - userId: String (proprietário)
│   - condoId: String (opcional)
│   - uploadedAt: LocalDateTime
│   - metadata: Map<String, Object>
│
├── Announcement.java
│   - id: String
│   - title: String
│   - content: String
│   - author: String
│   - condoId: String
│   - visibility: Visibility
│   - publishedAt: LocalDateTime
│   - expiresAt: LocalDateTime
│   - active: boolean
│
├── Condo.java
│   - id: String
│   - name: String
│   - address: String
│   - cnpj: String
│   - contact: ContactInfo
│   - createdAt: LocalDateTime
│
├── WorkOrder.java
│   - id: String
│   - title: String
│   - description: String
│   - status: WorkOrderStatus
│   - priority: Priority
│   - assignedTo: String (userId)
│   - createdBy: String (userId)
│   - createdAt: LocalDateTime
│   - completedAt: LocalDateTime
│
├── Reurb.java
│   - id: String
│   - propertyInfo: PropertyInfo
│   - legalStatus: LegalStatus
│   - documents: List<Document>
│   - status: ReurbStatus
│
├── ServiceDesk.java (ou Ticket)
│   - id: String
│   - title: String
│   - description: String
│   - status: TicketStatus
│   - priority: Priority
│   - createdBy: String
│   - assignedTo: String
│   - comments: List<Comment>
│
├── Dashboard.java (não persistido, apenas DTO)
│   - totalUsers: int
│   - activeAnnouncements: int
│   - pendingWorkOrders: int
│
└── Audit.java
    - id: String
    - userId: String
    - action: AuditAction
    - entity: String
    - entityId: String
    - timestamp: LocalDateTime
    - changes: Map<String, Object>
```

### `enums/`
Enumerações usadas no domínio:

```
enums/
├── AttachmentType.java
│   - PDF
│   - WORD
│   - EXCEL
│   - IMAGE
│   - VIDEO
│   - OTHER
│
├── Visibility.java
│   - PRIVATE (apenas proprietário)
│   - CONDO (acesso de condomínio)
│   - PUBLIC (acesso público)
│
├── UserRole.java
│   - ADMIN (acesso total)
│   - USER (acesso limitado)
│   - GUEST (apenas leitura)
│
├── WorkOrderStatus.java
│   - OPEN
│   - IN_PROGRESS
│   - WAITING_APPROVAL
│   - COMPLETED
│   - CANCELLED
│
├── Priority.java
│   - LOW
│   - MEDIUM
│   - HIGH
│   - CRITICAL
│
├── AuditAction.java
│   - CREATE
│   - UPDATE
│   - DELETE
│   - LOGIN
│   - LOGOUT
│
├── TicketStatus.java
│   - OPEN
│   - IN_PROGRESS
│   - RESOLVED
│   - CLOSED
│   - REOPENED
│
├── ReurbStatus.java
│   - DRAFT
│   - SUBMITTED
│   - APPROVED
│   - REJECTED
│   - COMPLETED
│
└── LegalStatus.java
    - TITLED
    - UNTITLED
    - IN_PROCESS
```

### `repository/`
Interfaces de acesso aos dados:

```
repository/
├── UserRepository.java
│   - findByEmail(email): Optional<User>
│   - findByIdAndActive(id, active): Optional<User>
│
├── DocumentRepository.java
│   - findByUserId(userId): List<Document>
│   - findByVisibility(visibility): List<Document>
│   - findByIdAndUserId(id, userId): Optional<Document>
│
├── AnnouncementRepository.java
│   - findByCondoId(condoId): List<Announcement>
│   - findActiveAnnouncements(): List<Announcement>
│
├── CondoRepository.java
│   - findByName(name): Optional<Condo>
│   - findByCnpj(cnpj): Optional<Condo>
│
├── WorkOrderRepository.java
│   - findByStatus(status): List<WorkOrder>
│   - findByAssignedTo(userId): List<WorkOrder>
│   - findByCreatedBy(userId): List<WorkOrder>
│
├── ReurbRepository.java
│   - findByStatus(status): List<Reurb>
│
├── ServiceDeskRepository.java
│   - findByStatus(status): List<ServiceDesk>
│   - findByCreatedBy(userId): List<ServiceDesk>
│
└── AuditRepository.java
    - findByUserId(userId): List<Audit>
    - findByAction(action): List<Audit>
```

### `valueobject/`
Objetos de Valor (conceitos importantes):

```
valueobject/
├── Email.java (email validado)
├── PhoneNumber.java (telefone formatado)
├── Address.java (endereço completo)
├── ContactInfo.java (informações de contato)
└── PropertyInfo.java (informações do imóvel)
```

---

## 📨 DTO Layer (`dto/`)

Local: `src/main/java/br/com/eav/project/dto/`

Data Transfer Objects para comunicação entre camadas.

### `request/`
Dados de entrada das requisições:

```
request/
├── CreateDocumentRequest.java
│   @Valid
│   @NotNull private MultipartFile file;
│   @NotNull private AttachmentType attachmentType;
│   @NotBlank private String fileName;
│   @NotNull private Visibility visibility;
│
├── CreateUserRequest.java
│   @Email private String email;
│   @NotBlank private String password;
│   @NotBlank private String name;
│
├── CreateAnnouncementRequest.java
│   @NotBlank private String title;
│   @NotBlank private String content;
│   @NotNull private Visibility visibility;
│
├── CreateWorkOrderRequest.java
│   @NotBlank private String title;
│   @NotBlank private String description;
│   @NotNull private Priority priority;
│
├── LoginRequest.java
│   @Email private String email;
│   @NotBlank private String password;
│
└── ... (outros requests)
```

### `response/`
Dados de saída das respostas:

```
response/
├── DocumentUploadResponse.java
│   - id: String
│   - fileName: String
│   - googleDriveUrl: String
│   - visibility: Visibility
│   - uploadedAt: LocalDateTime
│   - message: String
│
├── UserResponse.java
│   - id: String
│   - email: String
│   - name: String
│   - role: UserRole
│   - createdAt: LocalDateTime
│
├── AnnouncementResponse.java
│   - id: String
│   - title: String
│   - content: String
│   - author: String
│   - publishedAt: LocalDateTime
│
├── WorkOrderResponse.java
│   - id: String
│   - title: String
│   - status: WorkOrderStatus
│   - priority: Priority
│   - assignedTo: String
│
├── LoginResponse.java
│   - token: String
│   - userId: String
│   - email: String
│   - role: UserRole
│   - expiresIn: long
│
├── ErrorResponse.java
│   - code: String
│   - message: String
│   - timestamp: LocalDateTime
│   - details: Map<String, Object>
│
└── ... (outros responses)
```

### `internal/`
DTOs internos (não expostos na API):

```
internal/
├── JwtClaims.java (claims do token)
├── AuthenticationResult.java
└── ...
```

---

## ⚠️ Exception Layer (`exception/`)

Local: `src/main/java/br/com/eav/project/exception/`

Exceções customizadas da aplicação:

```java
public abstract class ApplicationException extends RuntimeException {
    private String code;
    private Map<String, Object> details;
}

public class ResourceNotFoundException extends ApplicationException { }
public class UnauthorizedException extends ApplicationException { }
public class ForbiddenException extends ApplicationException { }
public class BadRequestException extends ApplicationException { }
public class BusinessRuleException extends ApplicationException { }
public class FileUploadException extends ApplicationException { }
public class GoogleDriveException extends ApplicationException { }
public class DuplicateResourceException extends ApplicationException { }
```

---

## ⚙️ Config Layer (`config/`)

Local: `src/main/java/br/com/eav/project/config/`

Configurações e beans da aplicação:

### `SecurityConfig.java`
```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity(prePostEnabled = true)
public class SecurityConfig {
    // Configurar Spring Security
    // JWT authentication filter
    // Authorization rules
    // CORS e headers
}
```

**O que configura**:
- ✅ Autenticação com JWT
- ✅ Autorização baseada em roles
- ✅ CORS (Cross-Origin)
- ✅ HTTPS
- ✅ Endpoints públicos vs protegidos

### `GoogleDriveConfig.java`
```java
@Configuration
public class GoogleDriveConfig {
    @Bean
    public Drive googleDriveService() {
        // Configurar cliente Google Drive
        // Autenticação com service account
        // Retornar instância Drive
    }
}
```

### `GoogleDriveProperties.java`
```java
@ConfigurationProperties(prefix = "google.drive")
public class GoogleDriveProperties {
    private String credentialsPath;
    private String folderId;
}
```

### `MongoConfig.java`
```java
@Configuration
public class MongoConfig {
    // Configurações adicionais do MongoDB
    // Conversores customizados
    // Índices
}
```

### `GlobalExceptionHandlerConfig.java`
```java
@RestControllerAdvice
public class GlobalExceptionHandlerConfig {
    
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(
        ResourceNotFoundException ex) {
        // Retornar 404 com mensagem
    }
    
    @ExceptionHandler(UnauthorizedException.class)
    public ResponseEntity<ErrorResponse> handleUnauthorized(
        UnauthorizedException ex) {
        // Retornar 401 com mensagem
    }
    
    // ... outros handlers
}
```

---

## 🔌 Client Layer (`client/`)

Local: `src/main/java/br/com/eav/project/client/`

Integração com serviços externos:

### `GoogleDriveApiClient.java`
```java
@Component
@RequiredArgsConstructor
public class GoogleDriveApiClient {
    
    private final Drive driveService;
    
    public String uploadFile(MultipartFile file, String parentId) {
        // 1. Converter MultipartFile para FileContent
        // 2. Fazer upload via Google Drive API
        // 3. Retornar fileId ou URL
    }
    
    public void deleteFile(String fileId) {
        // Deletar arquivo do Google Drive
    }
    
    public InputStream downloadFile(String fileId) {
        // Download do arquivo
    }
}
```

### `Utils.java`
```java
public class Utils {
    public static String extractFileName(MultipartFile file) { }
    public static String getMimeType(String fileName) { }
    public static boolean isValidFileType(String fileName) { }
}
```

### `FileStorageClient.java`
```java
public interface FileStorageClient {
    String uploadFile(MultipartFile file, String parentId);
    void deleteFile(String fileId);
    InputStream downloadFile(String fileId);
}
```

---

## 🔧 Shared Layer (`shared/`)

Local: `src/main/java/br/com/eav/project/shared/`

Funcionalidades compartilhadas entre módulos:

### `security/`
```
security/
├── UserDetailsAdapter.java
│   - Adapta objeto User para UserDetails do Spring
│
├── JwtTokenProvider.java
│   - Gera tokens JWT
│   - Valida tokens
│   - Extrai claims
│
├── JwtAuthenticationFilter.java
│   - Filtro para validar JWT em requisições
│
└── SecurityUtils.java
    - Utilidades de segurança
    - Obter usuário logado
    - Verificar permissões
```

### `audit/`
```
audit/
├── AuditService.java
│   - Registra ações do usuário
│
├── AuditLog.java
│   - Estrutura de log de auditoria
│
└── AuditAspect.java (opcional)
    - Captura ações automaticamente via AOP
```

### `id/`
```
id/
├── IdGenerator.java
│   - Gera IDs únicos
│   - MongoDB usa ObjectId automaticamente
│
└── UuidGenerator.java (opcional)
```

### `job/`
```
job/
├── ScheduledJobs.java
│   - Define jobs que rodam periodicamente
│
└── Jobs podem incluir:
    - Limpeza de documentos expirados
    - Sincronização de dados
    - Notificações pendentes
    - Backup de dados
```

---

## 📦 Resources (`src/main/resources/`)

Configurações e recursos da aplicação:

### `application.properties`
Configurações padrão:
```properties
# Servidor
spring.application.name=project
server.port=8081

# MongoDB
spring.data.mongodb.uri=${MONGODB_URI}
spring.data.mongodb.database=eavdb

# JWT
app.jwt.secret=${JWT_SECRET}
app.jwt.expiration=${JWT_EXPIRATION}

# Google Drive
google.drive.credentials-path=classpath:google-drive.json
google.drive.folder-id=${GOOGLE_DRIVE_FOLDER_ID}

# Logging
logging.level.root=INFO
logging.level.br.com.eav.project=DEBUG
```

### `application-dev.properties`
Configurações para desenvolvimento:
```properties
spring.profiles.active=dev
# MongoDB de desenvolvimento
# Logs mais detalhados
# Validações relaxadas
```

### `application-prod.properties`
Configurações para produção:
```properties
spring.profiles.active=prod
# MongoDB de produção
# Logs apenas INFO
# Validações rigorosas
# HTTPS obrigatório
```

### `google-drive.json`
Credenciais da Service Account do Google Drive:
```json
{
  "type": "service_account",
  "project_id": "seu-projeto",
  "private_key_id": "...",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...",
  "client_email": "service-account@projeto.iam.gserviceaccount.com",
  ...
}
```

### `static/`
Arquivos estáticos (CSS, JS, imagens)

### `templates/`
Templates HTML (se usar Thymeleaf)

---

## 🧪 Test Layer (`src/test/`)

Testes da aplicação:

```
test/java/br/com/eav/project/
├── ProjectApplicationTests.java
│   - Testes de inicialização
│
└── service/
    ├── DocumentServiceTest.java
    ├── UserServiceTest.java
    ├── AnnouncementServiceTest.java
    └── ...
```

Exemplo de teste:
```java
@ExtendWith(MockitoExtension.class)
class UploadDocumentServiceTest {
    
    @Mock
    private DocumentRepository documentRepository;
    
    @Mock
    private GoogleDriveApiClient googleDriveClient;
    
    @InjectMocks
    private UploadDocumentService service;
    
    @Test
    void testUploadDocument() {
        // Given
        CreateDocumentRequest request = ...;
        
        // When
        when(googleDriveClient.uploadFile(...))
            .thenReturn("fileId123");
        
        DocumentUploadResponse response = 
            service.uploadDocument(request, "userId");
        
        // Then
        assertNotNull(response);
        assertEquals("fileId123", response.getFileId());
        verify(documentRepository).save(any(Document.class));
    }
}
```

---

## 📦 Build Artifacts (`target/`)

Pasta criada após `mvn package`:

```
target/
├── eav-api-1.0.0.jar              ← JAR executável
├── eav-api-1.0.0-docker-info.jar ← JAR com informações Docker
├── classes/
│   ├── application.properties
│   ├── br/com/eav/project/
│   │   ├── ProjectApplication.class
│   │   ├── controller/
│   │   ├── service/
│   │   ├── domain/
│   │   └── ...
│   └── META-INF/
├── docker/
│   ├── image-id
│   ├── image-name
│   ├── repository
│   └── tag
├── generated-sources/
├── maven-archiver/
├── maven-status/
└── test-classes/
```

---

## 🐳 Docker Files

### `Dockerfile`
```dockerfile
FROM eclipse-temurin:21-alpine
WORKDIR /app
COPY target/eav-api-1.0.0.jar app.jar
RUN mkdir -p /opt/app/secrets
COPY google-drive.json /opt/app/secrets/google-drive.json
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### `docker-compose.yml`
```yaml
version: "3.8"
services:
  marombex:
    image: eavlabs/eav:latest
    container_name: eav-8081
    restart: unless-stopped
    ports:
      - "8081:8081"
    env_file:
      - .env
    environment:
      - SERVER_PORT=8081
    command: ["--server.port=8081"]
```

---

## 📝 Arquivos de Configuração

### `pom.xml`
Dependências e configuração Maven:
```xml
<project>
    <groupId>br.com.eav</groupId>
    <artifactId>eav-api</artifactId>
    <version>1.0.0</version>
    <name>EAV API</name>
    <description>Estância Árvore da Vida</description>
    
    <dependencies>
        <!-- Spring Boot -->
        <!-- MongoDB -->
        <!-- JWT -->
        <!-- Google Drive Client -->
        <!-- Lombok -->
        <!-- etc -->
    </dependencies>
</project>
```

### `init-mongo.js`
Script para inicializar MongoDB:
```javascript
// Criar banco de dados
use eavdb;

// Criar coleções
db.createCollection("users");
db.createCollection("documents");
// ... outras coleções

// Criar índices
db.users.createIndex({ "email": 1 }, { unique: true });
db.documents.createIndex({ "userId": 1 });
// ... outros índices
```

---

## 🔑 Variáveis de Ambiente

Arquivo `.env` (na raiz do projeto):

```env
# MongoDB
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/eavdb

# JWT
JWT_SECRET=sua_chave_secreta_muito_segura_com_minimo_256_bits
JWT_EXPIRATION=3600000

# Google Drive
GOOGLE_DRIVE_FOLDER_ID=1aB2cD3eF4gH5iJ6kL7mN8oP9qR0sT

# Spring
SPRING_PROFILES_ACTIVE=dev
```

---

## 📊 Mapa de Relacionamentos

```
User (1) ─────→ (N) Document
      ├─→ criador de documentos
      └─→ pode ser admin

User (1) ─────→ (N) Announcement
      ├─→ cria anúncios
      └─→ pode ser admin

User (1) ─────→ (N) WorkOrder
      ├─→ cria chamados
      └─→ é atribuído a chamados

Condo (1) ──→ (N) Announcement
        └─→ anúncios específicos de um condomínio

Condo (1) ──→ (N) WorkOrder
        └─→ chamados do condomínio

User (1) ──→ (N) ServiceDesk (Tickets)
        └─→ cria e é atribuído a tickets
```

---

## 🚀 Fluxo Típico de Adição de Feature

Para adicionar uma nova feature (ex: "Eventos"):

1. **Domain** - Criar `Event.java` em `domain/model/`
2. **Repository** - Criar `EventRepository.java` em `domain/repository/`
3. **DTOs** - Criar `CreateEventRequest.java` e `EventResponse.java` em `dto/`
4. **Service** - Criar `EventService.java` em `service/events/`
5. **Controller** - Criar endpoints em `controller/event/`
6. **Tests** - Criar testes em `test/`
7. **Documentation** - Atualizar README e ARCHITECTURE

---

## 💡 Boas Práticas

- ✅ Um arquivo = Uma responsabilidade
- ✅ Nomenclatura clara e consistente
- ✅ DTOs para requests/responses
- ✅ Services para lógica de negócio
- ✅ Repositories para dados
- ✅ Exceções customizadas
- ✅ Testes unitários
- ✅ Logs estruturados
- ✅ Versionamento de API (`/api/v1/...`)
- ✅ Documentação atualizada

---

**Última atualização**: Março 2026

Para dúvidas, consulte [ARCHITECTURE.md](./ARCHITECTURE.md) e [README.md](./README.md)
