# EAV API - Estância Árvore da Vida

Aplicação REST API desenvolvida com Spring Boot 3.1.5 para gerenciamento da Estância Árvore da Vida. A aplicação utiliza MongoDB como banco de dados e Google Drive para armazenamento de documentos.

## 📋 Visão Geral

A **EAV API** é um backend robusto que gerencia:

- 👥 **Autenticação e Autorização** - Sistema de autenticação com JWT e diferentes papéis de usuário
- 🏢 **Gestão de Condomínios** - Cadastro e gerenciamento de condomínios
- 📄 **Documentos** - Upload e armazenamento de documentos no Google Drive
- 📢 **Comunicados** - Sistema de anúncios e comunicados
- 🔧 **Chamados** - Gerenciamento de requisições e chamados de serviço
- 🛋️ **Centro de Reabilitação Urbana** - Gestão de serviços REURB
- 📊 **Dashboard** - Métricas e relatórios
- 💼 **Gestão de Usuários** - Administração de usuários e permissões

## 🛠 Stack Tecnológico

- **Java 21** - Linguagem principal
- **Spring Boot 3.1.5** - Framework web
- **Spring Data MongoDB** - Acesso a dados
- **Spring Security + JWT** - Autenticação e autorização
- **Google Drive API** - Armazenamento de arquivos
- **MongoDB** - Banco de dados NoSQL
- **Lombok** - Redução de boilerplate
- **Maven** - Gerenciamento de dependências

## 📦 Requisitos

- Java 21 ou superior
- Maven 3.8+
- Docker (para executar MongoDB localmente)
- Variáveis de ambiente configuradas (JWT_SECRET, MONGODB_URI, etc)
- Arquivo de credenciais do Google Drive (`google-drive.json`)

## 🚀 Quick Start

### 1. Configuração do Ambiente

Clone o repositório e entre na pasta:

```bash
cd eav-api
```

### 2. Configure as Variáveis de Ambiente

Adicione as seguintes variáveis de ambiente no seu sistema no application.properties:

```env
MONGODB_URI=mongodb://localhost:27017/eavdb
JWT_SECRET=sua_chave_secreta_muito_segura_aqui_com_minimo_256_bits
JWT_EXPIRATION=3600000
GOOGLE_DRIVE_FOLDER_ID=seu_id_da_pasta_google_drive
```

### 3. Crie o Banco de Dados MongoDB Localmente

Execute o seguinte comando Docker para criar uma instância do MongoDB:

```bash
docker run -d --name mongodb-local -p 27017:27017 -e MONGO_INITDB_DATABASE=eavdb mongo:7
```

Isso criará um container MongoDB na porta 27017. Verifique se está rodando:

```bash
docker ps
```

### 4. Configure o Google Drive

1. Coloque o arquivo `google-drive.json` na raiz do projeto
2. Certifique-se que o arquivo também existe em `src/main/resources/google-drive.json`

### 5. Build do Projeto

```bash
./mvnw clean package
```

### 6. Execute Localmente

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
```

A API estará disponível em: `http://localhost:8081`

## 🐳 Docker

### Build da Imagem

```bash
docker build -t eavlabs/eav:latest .
```

### Executar com Docker Compose

```bash
docker-compose up -d
```

Isso iniciará:
- **API Spring Boot** na porta 8081
- **MongoDB** conforme configurado

## 🔐 Autenticação

### Fluxo de Login

1. **POST** `/api/auth/login`
   ```json
   {
     "email": "user@example.com",
     "password": "senha123"
   }
   ```

2. Receba um token JWT no response

3. Use o token em todas as requisições:
   ```
   Authorization: Bearer seu_token_jwt_aqui
   ```

### Papéis de Usuário

- **ADMIN** - Acesso total à aplicação
- **MORADOR(USER)** - Acesso limitado a funcionalidades específicas

## 📚 Endpoints Principais

### Autenticação
- `POST /api/auth/login` - Login do usuário
- `POST /api/auth/logout` - Logout
- `POST /api/auth/register` - Registro de novo usuário

### Usuários
- `GET /api/users` - Listar usuários (ADMIN only)
- `GET /api/users/{id}` - Detalhes do usuário
- `PUT /api/users/{id}` - Atualizar usuário
- `DELETE /api/users/{id}` - Deletar usuário (ADMIN only)

### Documentos
- `POST /api/documents/upload` - Upload de documento (ADMIN only)
- `GET /api/documents` - Listar documentos
- `GET /api/documents/{id}/download` - Baixar do documento
- `DELETE /api/documents/{id}` - Deletar documento (ADMIN only)

### Condomínios
- `GET /api/condos/by-name/{nome}` - Listar condomínios
- `GET /api/condos` - Listar condomínios (ADMIN only)
- `POST /api/condos` - Criar condomínio (ADMIN only)
- `PUT /api/condos/{id}` - Atualizar condomínio (ADMIN only)
- `DELETE /api/condos/{id}` - Deletar condomínio (ADMIN only)

### Anúncios
- `GET /api/announcements` - Listar anúncios
- `POST /api/announcements` - Criar anúncio (ADMIN only)
- `PUT /api/announcements/{id}` - Atualizar anúncio (ADMIN only)
- `DELETE /api/announcements/{id}` - Deletar anúncio (ADMIN only)

### Chamados
- `GET /api/workorders` - Listar chamados
- `POST /api/workorders` - Criar chamado
- `PUT /api/workorders/{id}` - Atualizar chamado (ADMIN only)
- `GET /api/workorders/{id}` - Detalhes do chamado 
- `DELETE /api/workorders/{id}` - Deletar chamado (ADMIN only)

### Dashboard
- `GET /api/dashboard/resident` - Estatísticas gerais
- `GET /api/dashboard/admin` - Métricas do sistema (ADMIN only)

## 📁 Estrutura do Projeto

```
eav-api/
├── src/main/
│   ├── java/br/com/eav/project/
│   │   ├── controller/          # Endpoints REST
│   │   ├── service/            # Lógica de negócio
│   │   ├── domain/             # Modelos de dados e enums
│   │   ├── dto/                # Data Transfer Objects
│   │   ├── config/             # Configurações (Security, Google Drive, etc)
│   │   ├── exception/          # Exceções customizadas
│   │   ├── client/             # Clientes para APIs externas
│   │   └── shared/             # Utilitários compartilhados
│   └── resources/
│       ├── application.properties     # Configurações padrão
│       ├── application-dev.properties # Configurações de desenvolvimento
│       ├── application-prod.properties# Configurações de produção
│       └── google-drive.json    # Credenciais Google Drive
├── Dockerfile                   # Configuração do container
├── docker-compose.yml          # Orquestração de serviços
├── pom.xml                     # Dependências Maven
└── mvnw                        # Maven Wrapper
```

Para detalhes completos sobre a estrutura, veja [ESTRUTURA_PROJETO.md](./ESTRUTURA_PROJETO.md)

## 🏗️ Arquitetura

A aplicação segue uma arquitetura em camadas:

1. **Controller Layer** - Endpoints REST e validação de requisições
2. **Service Layer** - Lógica de negócio e coordenação
3. **Repository Layer** - Acesso aos dados (MongoDB)
4. **Domain Layer** - Modelos e entidades
5. **Config Layer** - Configurações da aplicação

Para detalhes sobre a arquitetura, veja [ARCHITECTURE.md](./ARCHITECTURE.md)

## 🔧 Configuração por Perfil

### Desenvolvimento (dev)
```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=dev"
```
- Logs em DEBUG
- MongoDB local ou remoto em dev
- Validações mais flexíveis

### Produção (prod)
```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments="--spring.profiles.active=prod"
```
- Logs em INFO
- MongoDB em produção
- Validações rigorosas
- Token JWT com validade curta

## 🧪 Testes

Execute os testes com:

```bash
./mvnw test
```

Testes estão localizados em `src/test/java/br/com/eav/project/`

## 📝 Logs

Os logs estão configurados com:
- **Root Logger** - INFO
- **Application Logger** (br.com.eav.project) - DEBUG

Ajuste em `application.properties`:
```properties
logging.level.br.com.eav.project=DEBUG
```

## 🔒 Segurança

- **JWT (JSON Web Tokens)** para autenticação stateless
- **Spring Security** para autorização baseada em roles
- **Validação de entrada** em todos os endpoints
- **CORS** configurado para frontend
- **HTTPS** recomendado em produção

## ⚙️ Variáveis de Ambiente

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `MONGODB_URI` | URL de conexão MongoDB | `mongodb+srv://user:pass@cluster.mongodb.net/db` |
| `JWT_SECRET` | Chave secreta para assinar tokens | `sua_chave_muito_secreta` |
| `JWT_EXPIRATION` | Tempo de expiração do token em ms | `3600000` (1 hora) |
| `GOOGLE_DRIVE_FOLDER_ID` | ID da pasta no Google Drive | `1aB2cD3eF4gH5iJ6kL7mN8oP9qR0sT` |
| `SPRING_PROFILES_ACTIVE` | Perfil ativo | `dev` ou `prod` |

## 📊 Monitoramento

A aplicação expõe métricas via:
- **Logs estruturados** em todas as operações críticas
- **Endpoints de debug** (apenas para ADMIN)
- **Health check** em `/actuator/health`

## 🐛 Troubleshooting

### MongoDB não consegue conectar
- Verifique o `MONGODB_URI`
- Certifique-se que o IP está whitelisted no MongoDB Atlas
- Teste a conexão: `mongosh "mongodb+srv://..."`

### Erro ao fazer upload de arquivo
- Verifique as credenciais do Google Drive (`google-drive.json`)
- Certifique-se que o `GOOGLE_DRIVE_FOLDER_ID` está correto
- Verifique permissões na pasta do Google Drive

### Token JWT inválido
- Verifique se o `JWT_SECRET` é consistente
- Certifique-se que o token não expirou
- Use `JWT_EXPIRATION=86400000` para debug (24 horas)

## 📞 Suporte e Contribuição

Para reportar bugs ou sugestões, abra uma issue no repositório.

## 📄 Licença

Propriedade da Estância Árvore da Vida. Todos os direitos reservados.

---

**Última atualização**: Março 2026
