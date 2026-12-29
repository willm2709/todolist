# TodoList API

API REST para gerenciamento de tarefas, feita com Java e Spring Boot.

Projeto de estudo desenvolvido durante o minicurso **Java com Spring Boot - Curso Introdutório**, da [Rocketseat](https://www.rocketseat.com.br/).

> 🚧 Em desenvolvimento: o cadastro de usuários está pronto e as tarefas são a próxima etapa.

## Tecnologias

- Java 21
- Spring Boot 4.2.1 (Web MVC, Data JPA e Actuator)
- H2 (banco de dados em memória)
- Lombok
- BCrypt (hash de senha)
- Maven

## Como rodar

Pré-requisito: Java 21 instalado. O Maven não precisa ser instalado, pois o projeto já inclui o Maven Wrapper.

```bash
git clone https://github.com/willm2709/todolist.git
cd todolist
```

Linux ou macOS:

```bash
./mvnw spring-boot:run
```

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

A aplicação sobe em `http://localhost:9090`.

## Endpoints

### Cadastrar usuário

`POST /users/`

> A barra no final do endereço é necessária.

Corpo da requisição:

```json
{
  "name": "Maria Silva",
  "username": "mariasilva",
  "password": "minhasenha"
}
```

| Status | Quando acontece |
| --- | --- |
| `201 Created` | Usuário criado. Retorna os dados do usuário, com a senha em hash. |
| `400 Bad Request` | O `username` já está cadastrado. Retorna `Usuário já existe`. |

## Banco de dados

Com a aplicação rodando, acesse o console do H2 em `http://localhost:9090/h2-console`:

| Campo | Valor |
| --- | --- |
| JDBC URL | `jdbc:h2:mem:todolist` |
| User Name | `admin` |
| Password | `admin` |

Para ver os usuários cadastrados:

```sql
SELECT * FROM TB_USERS;
```

O banco fica em memória, então os dados são apagados quando a aplicação é reiniciada. As credenciais acima servem apenas para o ambiente local de estudo.

## Progresso

- [x] Configuração do projeto
- [x] Conexão com o banco H2
- [x] Cadastro de usuário
- [x] Validação de `username` único
- [x] Hash da senha com BCrypt
- [ ] Tabela de tarefas
- [ ] Cadastro de tarefas
- [ ] Filtro de autenticação

## Autor

Desenvolvido por [willm2709](https://github.com/willm2709).
