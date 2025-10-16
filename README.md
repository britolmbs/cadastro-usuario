# 🧩 Cadastro de Usuário - API REST com Spring Boot

Este projeto é uma **API REST** desenvolvida em **Java** utilizando o **Spring Boot**, com o objetivo de realizar operações básicas de **cadastro de usuários** — incluindo criação, leitura, atualização e exclusão (CRUD).

O projeto foi desenvolvido com foco em boas práticas, camadas bem definidas (Controller, Service, Repository e Entity), e uso de anotações do Spring Boot e do Lombok para reduzir a verbosidade do código.

---

## 🚀 Tecnologias utilizadas

- ☕ **Java 23 (JDK 23)**  
- 🌱 **Spring Boot 3.5.6**  
- 💾 **H2 Database**  
- 🧩 **Spring Data JPA**  
- 🧰 **Lombok**  
- ⚙️ **Maven**

---

## 🏗️ Estrutura do Projeto

```
src/
 └── main/
     └── java/
         └── com.britolmbs.cadastro_usuario/
             ├── business/
             │   └── UsuarioService.java
             ├── controller/
             │   └── UsuarioController.java
             ├── infrastructure/
             │   ├── entitys/
             │   │   └── Usuario.java
             │   └── repository/
             │       └── UsuarioRepository.java
             └── CadastroUsuarioApplication.java
```

---

## ⚙️ Funcionalidades

| Método | Endpoint        | Descrição                               | Parâmetros                   |
|--------|------------------|------------------------------------------|-------------------------------|
| **POST**   | `/usuario`         | Cadastra um novo usuário                | Corpo JSON com `nome` e `email` |
| **GET**    | `/usuario?email=`  | Busca um usuário pelo e-mail            | `email` (query param)          |
| **PUT**    | `/usuario?id=`     | Atualiza dados de um usuário existente  | `id` (query param) + corpo JSON |
| **DELETE** | `/usuario?email=`  | Remove um usuário pelo e-mail           | `email` (query param)          |

---

## 🧠 Exemplo de Requisição (JSON)

### POST `/usuario`
```json
{
  "nome": "Lucas Brito",
  "email": "lucas@email.com"
}
```

### PUT `/usuario?id=1`
```json
{
  "nome": "Lucas M. Brito"
}
```

---

## 💾 Banco de Dados H2

O projeto utiliza o **H2 Database** (em memória) para facilitar os testes e o desenvolvimento.

Para acessar o console do H2:
```
http://localhost:8080/h2-console
```
**Configuração padrão:**
- JDBC URL: `jdbc:h2:mem:testdb`  
- User: `sa`  
- Password: *(vazio)*  

---

## ▶️ Como executar o projeto

### Pré-requisitos
- Java 22+
- Maven instalado

### Passos
1. Clone o repositório:
   ```bash
   git clone https://github.com/britolmbs/cadastro-usuario.git
   ```
2. Entre na pasta do projeto:
   ```bash
   cd cadastro-usuario
   ```
3. Execute o projeto:
   ```bash
   mvn spring-boot:run
   ```
4. Acesse a aplicação:
   ```
   http://localhost:8080
   ```

---

## 🧑‍💻 Autor

**Lucas Messias Brito da Silva**  
Desenvolvedor FullStack Júnior  

📫 [LinkedIn](https://www.linkedin.com/in/britolmbs/)  
💻 [GitHub](https://github.com/britolmbs)

---

## 🏷️ Licença

Este projeto é distribuído sob a licença MIT. Sinta-se à vontade para usar, estudar e modificar.

---

### ⭐ Dica:
Se este projeto te ajudou, deixe uma **estrela** ⭐ no repositório para apoiar!
