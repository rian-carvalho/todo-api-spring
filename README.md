## 👨‍💻 Autor

Feito por **Rian Carvalho**

Este projeto foi desenvolvido durante meus estudos de Java com Spring Boot.
Cada etapa foi compreendida e implementada por mim — configuração do banco de dados,
criação dos pacotes, implementação das camadas e testes de todos os endpoints.
Utilizei o auxílio do Claude (IA da Anthropic) como guia de estudos durante o processo,
da mesma forma que um desenvolvedor usa documentação ou um mentor.

## 🛠️ Tecnologias utilizadas

- Java 17
- Spring Boot 3.5.12
- Spring Data JPA
- PostgreSQL
- Bean Validation
- Lombok
- Maven

## 📁 Estrutura do projeto
```
src/main/java/com/riancarvalho/todoapi/
├── controller/    → Recebe as requisições HTTP
├── dto/           → Objetos de entrada e saída da API
├── entity/        → Entidade mapeada no banco de dados
├── exception/     → Tratamento global de erros
├── repository/    → Comunicação com o banco de dados
└── service/       → Regras de negócio
```

## 🚀 Como executar o projeto

### Pré-requisitos
- Java 17+
- PostgreSQL instalado e rodando
- Maven

### Passos

1. Clone o repositório:
```bash
git clone https://github.com/seuusuario/todo-api.git
```

2. Crie o banco de dados:
```sql
CREATE DATABASE todoapi;
```

3. Configure o `application.properties` com sua senha do PostgreSQL:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/todoapi
spring.datasource.username=postgres
spring.datasource.password=SUA_SENHA
```

4. Execute o projeto:
```bash
./mvnw spring-boot:run
```

A API estará disponível em `http://localhost:8080`

## 📌 Endpoints

| Método | Rota | Descrição |
|--------|------|-----------|
| POST | `/tasks` | Criar tarefa |
| GET | `/tasks` | Listar todas as tarefas |
| GET | `/tasks/{id}` | Buscar tarefa por ID |
| PUT | `/tasks/{id}` | Atualizar tarefa |
| DELETE | `/tasks/{id}` | Deletar tarefa |

## 📋 Exemplos de requisição

### Criar tarefa
```json
POST /tasks
{
  "title": "Estudar Spring Boot",
  "description": "Finalizar o CRUD com API REST",
  "completed": false
}
```

### Resposta
```json
{
  "id": 1,
  "title": "Estudar Spring Boot",
  "description": "Finalizar o CRUD com API REST",
  "completed": false,
  "createdAt": "2024-01-15T10:30:00",
  "updatedAt": "2024-01-15T10:30:00"
}
```

## 👨‍💻 Autor

Feito por **Rian Carvalho**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/riancarvalhogalcez)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rian-carvalho)