# 📋 Projeto Lista de Tarefas 06: Full Stack com Spring Boot e Vue.js

Este projeto é uma aplicação Full Stack de Lista de Tarefas (To-Do List) desenvolvida com foco em arquitetura de microsserviços e comunicação cliente-servidor. O objetivo principal é demonstrar a implementação de uma API REST robusta em Java (Spring Boot) e a integração com um frontend moderno em JavaScript (Vue.js), incluindo a configuração correta do **CORS (Cross-Origin Resource Sharing)**.

A arquitetura do Backend segue rigorosamente o padrão **MVC (Model-View-Controller)**, com camadas de Serviço (Service) para regras de negócio e Repositório (Repository) para acesso a dados, priorizando a separação de responsabilidades.

## ✨ Funcionalidades

* **Criação de Tarefas:** Adicionar novas tarefas à lista.
* **Visualização de Tarefas:** Listar todas as tarefas pendentes e concluídas.
* **Deleção de Tarefas:** Remover tarefas da lista.
* **Persistência em Memória:** Utiliza o banco de dados H2 para persistência em desenvolvimento.

## 🚀 Tecnologias Utilizadas

### Backend (API REST)

| Categoria | Tecnologia | Versão | Descrição |
| :--- | :--- | :--- | :--- |
| Framework | **Spring Boot** | 3.x.x | Criação de APIs REST com facilidade. |
| Linguagem | **Java** | 21+ | Linguagem principal do backend. |
| Persistência | **Spring Data JPA** | - | Acesso e manipulação de dados. |
| Banco de Dados | **H2 Database** | - | Banco de dados em memória para desenvolvimento. |
| Build Tool | **Maven** | - | Gerenciamento de dependências. |
| Utilities | **Lombok** | - | Redução de código boilerplate (getters/setters). |

### Frontend (Aplicação Web)

| Categoria | Tecnologia | Versão | Descrição |
| :--- | :--- | :--- | :--- |
| Framework | **Vue.js** | 3.x (Vite) | Framework JavaScript reativo. |
| Gerenciador | **Vite** | - | Ferramenta de build moderna e rápida. |
| HTTP Client | **Axios** | - | Cliente para realizar requisições à API REST. |
| Qualidade | **ESLint & Prettier** | - | Linter e formatador de código para padrões de qualidade. |

## 🏗️ Arquitetura do Backend (MVC e CORS)

O backend foi refatorado para aderir ao padrão MVC com camadas explícitas, garantindo **Alta Coesão** e **Baixo Acoplamento**:

1.  **Model (`Tarefa.java`):** Entidade de dados.
2.  **Repository (`TarefaRepository.java`):** Interface para operações CRUD do banco de dados.
3.  **Service (`TarefaService.java`):** Contém a **Regra de Negócio** (ex: validações) e orquestra o uso do Repository.
4.  **Controller (`TarefaController.java`):** Lida com as requisições HTTP, delegando a lógica ao Service.

### Configuração de CORS

O projeto implementa uma **Configuração Global de CORS** (`WebConfig.java`) que permite que o frontend (ex: `http://localhost:5173`) acesse a API do backend (ex: `http://localhost:8088`), resolvendo o bloqueio de segurança imposto pelos navegadores para requisições *cross-origin*.

## ⚙️ Configuração e Instalação

Para rodar o projeto, você precisará ter o **Java 21+** (ou superior), **Maven** e **Node.js LTS** instalados.

### 1. Estrutura de Diretórios

Crie a estrutura básica do projeto:

```bash
mkdir projeto-listatarefas_spring_vue_cors
cd projeto-listatarefas_spring_vue_cors
mkdir backend
mkdir frontend
```

2. Configuração e Execução do Backend (Spring Boot)Geração: Use o Spring Initializr (Maven, Java 21+, Dependencies: Spring Web, Spring Data JPA, H2, Lombok, Dev Tools). Extraia o .zip para a pasta backend.Porta: (Opcional) Verifique o arquivo src/main/resources/application.properties para garantir que a porta está configurada (ex: server.port=8088).Execução do BackendNo terminal, dentro da pasta backend:Bashmvn spring-boot:run
O backend estará disponível em http://localhost:8088.3. Configuração e Execução do Frontend (Vue.js)Geração: No terminal, dentro da pasta raiz (projeto-listatarefas_spring_vue_cors), crie a aplicação Vue com Vite:Bashnpm create vue@latest
Configurações sugeridas: Selecione Yes apenas para ESLint e Prettier.Instalação de Dependências e Axios:Bashcd frontend
npm install
# Instalação do cliente HTTP para comunicação com o backend
npm install axios
Formatação (Opcional):Bashnpm run format
Execução do FrontendNo terminal, dentro da pasta frontend:Bashnpm run dev
O frontend estará disponível, geralmente em http://localhost:5173.📌 Endpoints da APIA API REST do backend está acessível no prefixo /api e utiliza a porta 8088 (ou a porta configurada).MétodoURLDescriçãoGET/api/tarefasLista todas as tarefas.POST/api/tarefasCria uma nova tarefa. Requer JSON no corpo.DELETE/api/tarefas/{id}Deleta uma tarefa pelo seu ID.
