# BanhoUP - Backend

API REST do **BanhoUP**, sistema web de gestão para petshop, desenvolvido como Projeto Integrador.
Front-end (Angular): https://github.com/Banho-Up-Guild/banhos-up-frontend

## Tecnologias

Java 21 · Spring Boot 4 · Maven · Spring Data JPA (Hibernate) · PostgreSQL (Neon) · Spring Security · JWT (Nimbus) · BCrypt · Bean Validation · Lombok · Swagger (Springdoc)

## Arquitetura

MVC adaptado para API REST, organizado em camadas, cada uma com uma única responsabilidade:

```
Angular -> Controller -> Service -> Repository -> Banco de dados
```

- **Controller:** recebe a requisição e devolve a resposta
- **Service:** regras de negócio
- **Repository:** acesso ao banco
- **Model:** entidades e enums
- **DTO:** formato do JSON de entrada e saída, sem expor dados sensíveis

```
com.github.banhosup
├── common/exceptions   Erros de regra de negócio e tratamento global
├── config              Segurança, CORS e Swagger
├── security            JWT
├── controller
├── service
├── repository
├── model               entities e enums
└── dto
```

## Segurança

- Login com **JWT**: a API confere e-mail e senha e devolve um token com o perfil do usuário (validade de 1 hora)
- O front envia `Authorization: Bearer <token>` e um filtro valida o token em cada requisição
- API *stateless*: não guarda sessão
- Senhas com **BCrypt**; a API nunca devolve senha nem CPF
- Três perfis: `CUSTOMER` (cadastro público), `EMPLOYEE` e `ADMIN` (criados pelo administrador)

## Rotas de usuário

| Rota | Acesso |
|---|---|
| `POST /users/register` | Todos |
| `POST /auth/login` | Todos |
| `GET /users/me` | Usuário logado |
| `POST /users/staff` | Admin |
| `GET /users` | Admin |
| `PUT /users/{id}` | Admin |
| `PATCH /users/{id}/active` | Admin |

As demais rotas estão no Swagger.

## Como rodar

1. Tenha o Java 21 e um banco PostgreSQL criado
2. Configure o `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://<host>:5432/<banco>?sslmode=require
spring.datasource.username=<usuario>
spring.datasource.password=<senha>
spring.jpa.hibernate.ddl-auto=update
jwt.secret=<segredo-do-token>
jwt.expiration-seconds=3600
```

3. Rode a `BackendApplication` ou use `./mvnw spring-boot:run`
4. Abra o Swagger: http://localhost:8080/swagger-ui.html

## Limitações

- O logout é feito só no front, e uma conta desativada mantém o token válido até ele expirar
- Não há recuperação de senha

## Equipe

- Back-end: Eryka Marçal, Enzo de Oliveira e Gabriel Ramon 
- Front-end: Camila de Barros e Eduardo Leite
