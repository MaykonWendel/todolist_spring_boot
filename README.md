# ToDoList Enterprise API

Este é um projeto de API RESTful desenvolvido com **Spring Boot** para o gerenciamento de tarefas (To-Do List). O objetivo foi criar uma estrutura robusta, escalável e organizada, utilizando boas práticas de desenvolvimento backend.

## 🚀 Tecnologias Utilizadas

- **Java 24**
- **Spring Boot 4.1.0**
- **Spring Data JPA** (Persistência de dados)
- **H2 Database** (Banco de dados em memória para demonstração)
- **Gradle** (Gerenciamento de dependências e build)
- **Lombok** (Redução de código boilerplate)

## 🏗️ Arquitetura do Projeto

O projeto segue o padrão de arquitetura em camadas para garantir a separação de responsabilidades:



- **Controller**: Gerencia as requisições HTTP e roteamento.
- **Service**: Contém a regra de negócio da aplicação.
- **Repository**: Interface de comunicação com o banco de dados via JPA.
- **Model**: Entidades que representam o objeto de negócio (Task).

## 📋 Como Executar o Projeto

### Pré-requisitos
- Java JDK 17 ou superior instalado.
- Git instalado.

### Passo a passo
1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/SEU_USUARIO/todolist-spring-boot.git](https://github.com/SEU_USUARIO/todolist-spring-boot.git)
   cd todolist-spring-boot `

2. **Dê permissão de execução ao Gradle (Linux/Mac):**
   ```bash
   chmod +x gradlew

3. **Execute a aplicação**
   ```bash
   ./gradlew bootRun

4. **Acesse a API**
   ```bash
   http://localhost:8080/tasks

5. **Endpoints disponíveis**
   ### 🛠️ Endpoints Disponíveis

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| `GET` | `/tasks` | Lista todas as tarefas cadastradas. |
| `POST` | `/tasks` | Cria uma nova tarefa (enviar JSON no body). |

### 6. Exemplo de requisição (JSON)

```json
  {
  "title": "Aprender Spring Boot",
  "description": "Estudar a documentação e praticar",
  "completed": false
}
```

## 💡 Aprendizados ##

Durante o desenvolvimento deste projeto, pude aprofundar conhecimentos em:

- *Injeção de Dependência com Spring Framework.*
- *Configuração de ambiente e resolução de conflitos de build com Gradle.*
- *Estruturação de pacotes em Java seguindo convenções de mercado.*
- *Persistência de dados utilizando JPA/Hibernate.*

Projeto desenvolvido por [Maykon Wendel].
