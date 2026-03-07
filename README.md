# API de Gerenciamento de Usuários

API REST desenvolvida com **Java + Spring Boot** para gerenciamento de usuários.
O projeto permite criar, listar, atualizar e remover usuários através de requisições HTTP.

Este projeto foi desenvolvido com objetivo de **praticar desenvolvimento backend e arquitetura MVC**.

---

# 🚀 Tecnologias utilizadas

* Java
* Spring Boot
* Spring Data JPA
* PostgreSQL
* Maven
* Git
* Postman

---

# 📁 Estrutura do Projeto

```
src
 ├── controller
 │   └── UserController
 ├── service
 │   └── UserService
 ├── repository
 │   └── UserRepository
 ├── model
 │   └── User
 └── exception
```

O projeto segue o padrão **MVC (Model-View-Controller)**.

* **Controller** → recebe as requisições HTTP
* **Service** → lógica de negócio
* **Repository** → comunicação com o banco de dados
* **Model** → entidade da aplicação

---

# 📌 Endpoints da API

## Criar usuário

POST /usuarios

Exemplo de JSON:

```json
{
  "nome": "Felipe",
  "email": "felipe@email.com",
  "telefone": "11999999999"
}
```

---

## Listar usuários

GET /usuarios

Retorna todos os usuários cadastrados.

---

## Buscar usuário por ID

GET /usuarios/{id}

---

## Atualizar usuário

PUT /usuarios/{id}

---

## Deletar usuário

DELETE /usuarios/{id}

---

# 🗄️ Banco de Dados

O projeto utiliza **PostgreSQL**.

Exemplo de configuração no `application.properties`:

```
spring.datasource.url=jdbc:postgresql://localhost:5432/usuarios
spring.datasource.username=postgres
spring.datasource.password=senha
spring.jpa.hibernate.ddl-auto=update
```

---

# ▶️ Como executar o projeto

1. Clone o repositório

```
git clone https://github.com/fidsgg/api-pacientes.git
```

2. Entre na pasta do projeto

```
cd api-pacientes
```

3. Execute a aplicação

```
mvn spring-boot:run
```

A API estará disponível em:

```
http://localhost:8080
```

---

# 🧪 Testes da API

As requisições podem ser testadas utilizando:

* Postman
* Insomnia
* Thunder Client (VS Code)

---

# 👨‍💻 Autor

Felipe Izidio

Projeto desenvolvido para prática de **desenvolvimento backend com Java e Spring Boot**.
