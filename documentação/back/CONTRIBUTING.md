# 🤝 CONTRIBUTING.md - Guia de Contribuição

## Bem-vindo! 👋

Obrigado por querer contribuir para a EAV API! Este guia vai ajudar você a começar.

## 📋 Como Começar

1. Leia [README.md](./README.md) para entender o projeto
2. Leia [ARCHITECTURE.md](./ARCHITECTURE.md) para entender a arquitetura
3. Leia [ESTRUTURA_PROJETO.md](./ESTRUTURA_PROJETO.md) para saber onde está tudo
4. Configure seu ambiente local seguindo [QUICK_START.md](./QUICK_START.md)

## 🎯 Processo de Contribuição

### 1. Crie uma Branch

```bash
git checkout -b feature/minha-feature
# ou para bug fix
git checkout -b fix/meu-bug
```

### 2. Faça suas Alterações

Siga o padrão da aplicação:

- **Models** → `domain/model/`
- **Repositories** → `domain/repository/`
- **DTOs** → `dto/request/` ou `dto/response/`
- **Services** → `service/`
- **Controllers** → `controller/`
- **Testes** → `src/test/`

### 3. Teste suas Alterações

```bash
# Executar todos os testes
./mvnw test

# Executar um teste específico
./mvnw test -Dtest=MinhaClasseTest

# Build completo
./mvnw clean package
```

### 4. Formate o Código

```bash
./mvnw spotless:apply
```

### 5. Commit e Push

```bash
git add .
git commit -m "feat: descrição clara da mudança"
git push origin feature/minha-feature
```

### 6. Abra um Pull Request

- Descreva claramente o que foi alterado
- Referencie issues relacionadas
- Certifique-se que todos os testes passam

## ✅ Checklist antes de fazer PR

- [ ] Código funciona localmente
- [ ] Testes passam (`./mvnw test`)
- [ ] Código foi formatado (`./mvnw spotless:apply`)
- [ ] Sem conflitos com main/develop
- [ ] Documentação foi atualizada (se necessário)
- [ ] Logs foram adicionados para operações críticas
- [ ] Não há console.log ou print statements
- [ ] Nenhuma senha ou token foi commitado

## 📝 Padrões de Código

### Nomenclatura

- Classes: `PascalCase` (ex: `UserService`)
- Métodos: `camelCase` (ex: `getUserById`)
- Constantes: `UPPER_SNAKE_CASE` (ex: `MAX_FILE_SIZE`)
- Pacotes: `lowercase` (ex: `com.eav.project.service`)

### Imports e Organização

```java
// 1. Imports Java
import java.time.LocalDateTime;

// 2. Imports javax/jakarta
import jakarta.validation.constraints.NotNull;

// 3. Imports Spring
import org.springframework.stereotype.Service;

// 4. Imports da aplicação
import br.com.eav.project.domain.model.User;

// 5. Imports de lombok (último)
import lombok.RequiredArgsConstructor;
```

### Logging

Use `@Slf4j` do Lombok:

```java
@Slf4j
@Service
public class MinhaService {
    public void minhaOperacao() {
        log.info("Iniciando operação");
        try {
            // código
            log.debug("Detalhes da operação");
        } catch (Exception e) {
            log.error("Erro ao processar", e);
        }
    }
}
```

### Exceções

Crie exceções específicas para seu domínio:

```java
if (usuario == null) {
    throw new ResourceNotFoundException(
        "Usuário com ID " + id + " não encontrado"
    );
}
```

### DTOs

Sempre use DTOs para requisições e respostas:

```java
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
public class CreateUserRequest {
    @Email
    @NotBlank
    private String email;
    
    @NotBlank
    private String password;
}
```

## 🏗️ Estrutura de Features

Ao adicionar uma nova feature, siga este padrão:

```
1. Domain Model      (domain/model/Minha.java)
   ↓
2. Repository        (domain/repository/MinhaRepository.java)
   ↓
3. DTOs              (dto/request/CreateMinhaRequest.java)
   ↓
4. Service           (service/minha/MinhaService.java)
   ↓
5. Controller        (controller/minha/CreateMinhaEndpoint.java)
   ↓
6. Tests             (test/java/.../MinhaServiceTest.java)
   ↓
7. Documentation    (Atualizar README/ARCHITECTURE se necessário)
```

## 🧪 Escrevendo Testes

Teste as camadas importantes:

```java
@ExtendWith(MockitoExtension.class)
class MinhaServiceTest {
    
    @Mock
    private MinhaRepository minhaRepository;
    
    @InjectMocks
    private MinhaService service;
    
    @Test
    void testCasoDeFeliz() {
        // Given
        Minha minha = Minha.builder().build();
        when(minhaRepository.save(any())).thenReturn(minha);
        
        // When
        Minha resultado = service.criar(minha);
        
        // Then
        assertNotNull(resultado);
        verify(minhaRepository).save(any());
    }
    
    @Test
    void testCasoDeErro() {
        // Testar exceções
        assertThrows(ResourceNotFoundException.class, () -> {
            service.obter("id-inexistente");
        });
    }
}
```

## 📚 Comentários de Código

Use comentários apenas para **por quê**, não para **o quê**:

```java
// ❌ Ruim
i++; // incrementar i

// ✅ Bom
// Pular índices já processados para evitar loop infinito
i++;
```

## 🚀 Performance

Considere:

- Índices em MongoDB para queries frequentes
- Cache para dados que mudam pouco
- Paginação para listas grandes
- Lazy loading quando apropriado

## 🔒 Segurança

- Nunca commite senhas ou tokens
- Valide todas as entradas
- Use roles/permissions apropriadas (@PreAuthorize)
- Sanitize strings que vão para MongoDB
- Criptografe dados sensíveis

## 📖 Documentação

Atualize:

- README.md (se adiciona feature importante)
- ARCHITECTURE.md (se muda arquitetura)
- ESTRUTURA_PROJETO.md (se adiciona novos pacotes)
- Javadoc em classes públicas importantes

## 🐛 Reportando Bugs

Ao reportar um bug, inclua:

1. **Descrição clara** do problema
2. **Passos para reproduzir**
3. **Comportamento esperado** vs **atual**
4. **Screenshots** (se visual)
5. **Logs** da aplicação
6. **Ambiente** (dev/prod, Java version, etc)

## 💡 Sugestões de Features

Abra uma issue descrevendo:

1. **Problema** que a feature resolve
2. **Solução proposta**
3. **Benefícios**
4. **Alternativas consideradas**

## 📞 Precisa de Ajuda?

- Dúvidas sobre arquitetura → Veja [ARCHITECTURE.md](./ARCHITECTURE.md)
- Não sabe onde colocar código → Veja [ESTRUTURA_PROJETO.md](./ESTRUTURA_PROJETO.md)
- Erro ao rodar → Veja seção Troubleshooting em [README.md](./README.md)

## 🎉 Agradecimentos

Muito obrigado por contribuir! Sua contribuição ajuda a fazer este projeto melhor.

---

**Última atualização**: Março 2026
