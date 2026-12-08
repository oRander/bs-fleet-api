# 🚚 BS Fleet API

![Java](https://img.shields.io/badge/Java_25-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_4.1-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Status](https://img.shields.io/badge/status-em_desenvolvimento-yellow?style=flat-square)

API REST do projeto **BS Fleet**, desenvolvida com Spring Boot.

> 🚧 Projeto em desenvolvimento: a estrutura base está pronta e os recursos da API estão sendo implementados.

## 🔧 Tecnologias

- **Java 25**
- **Spring Boot 4.1** (Web MVC, Data JPA, Validation)
- **PostgreSQL**
- **Lombok**
- **springdoc-openapi** para documentação automática (Swagger UI)
- **Maven** (com Maven Wrapper)

## 🚀 Como rodar

Pré-requisitos: JDK 25 e um PostgreSQL acessível.

1. Configure a conexão com o banco em `src/main/resources/application.properties`:

   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/bs_fleet
   spring.datasource.username=postgres
   spring.datasource.password=sua_senha
   ```

2. Inicie a aplicação:

   ```bash
   ./mvnw spring-boot:run
   ```

3. Acesse a documentação da API em http://localhost:8080/swagger-ui.html

## 🧪 Testes

```bash
./mvnw test
```

---

Feito por [Rander Carneiro](https://github.com/oRander)
