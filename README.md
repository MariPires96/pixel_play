# 🚀 Loja de Games Pixel Play - API RESTful (NestJS & TypeORM)

Este projeto implementa uma **API RESTful** para um catálogo de jogos, focada em construir um backend robusto e gerenciável. Utilizamos o framework **NestJS** para a arquitetura de backend e o **TypeORM** para o mapeamento Objeto-Relacional (ORM) com o banco de dados.

O projeto estabelece o relacionamento fundamental **Um-Para-Muitos (1:N)** entre `Categoria` e `Produto`, garantindo a **Integridade Referencial** dos dados.

---

## 🛠️ Tecnologias Utilizadas

* **Backend Framework:** NestJS (Node.js)
* **Linguagem:** TypeScript
* **ORM:** TypeORM
* **Banco de Dados:** MySQL / PostgreSQL (Configurável)
* **Testes de API:** Insomnia / Postman

---

## 🏗️ Estrutura do Projeto e Relacionamento 1:N

O projeto é baseado em dois módulos principais que definem a relação Um-Para-Muitos, seguindo o padrão de modelagem de dados:

### 1. Módulo Categoria (Lado 'Um' - 1)

A Categoria (ex: RPG, FPS) é a entidade **independente**.

* **Entidade:** `Categoria`
* **Relacionamento:** Contém o `@OneToMany` (a lista de produtos), pois **Uma Categoria** pode ter **Muitos Produtos**.

### 2. Módulo Produto (Lado 'Muitos' - N)

O Produto (o jogo) é a entidade **dependente**.

* **Entidade:** `Produto`
* **Relacionamento:** Contém o `@ManyToOne` e a **Chave Estrangeira** (`categoriaId`). Um Produto **pertence** a apenas Uma Categoria.
* **Lógica do Serviço:** O `ProdutoService` é o **guardião da integridade**. Nos métodos `create` e `update`, ele verifica a existência da Categoria antes de permitir que o produto seja salvo no banco de dados.

---

## ⚙️ Configuração e Instalação

### Pré-requisitos

* Node.js (versão LTS recomendada)
* Gerenciador de pacotes (npm ou yarn)
* Banco de dados relacional (MySQL ou PostgreSQL)

### Passos de Instalação

1.  **Clone o Repositório:**
    ```bash
    git clone https://github.com/MariPires96/pixel_play.git
    cd pixel-play-api
    ```

2.  **Instale as Dependências:**
    ```bash
    npm install
    ```

3.  **Configure o Banco de Dados:**
    * Crie seu banco de dados e configure o arquivo de ambiente (`.env` ou `ormconfig.json`) com as credenciais.

4.  **Execute a API:**
    ```bash
    npm run start:dev
    ```
    A API estará acessível em `http://localhost:4000`.

---

## 🗺️ Endpoints da API

### Categoria

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| **GET** | `/categorias` | Lista todas as categorias e seus produtos aninhados. |
| **GET** | `/categorias/titulo/:titulo` | Busca categorias por título (busca parcial). |
| **POST** | `/categorias` | Cria uma nova categoria. |
| **PUT** | `/categorias` | Atualiza uma categoria. |

### Produto

| Método | Endpoint | Descrição |
| :--- | :--- | :--- |
| **GET** | `/produtos` | Lista todos os produtos com a categoria relacionada. |
| **GET** | `/produtos/nome/:nome` | Busca produtos por nome (busca parcial). |
| **POST** | `/produtos` | Cria um novo produto, exigindo o `id` da Categoria. |
| **PUT** | `/produtos` | Atualiza um produto. |
| **DELETE** | `/produtos/:id` | Deleta um produto. |

### Exemplo de Requisição POST (Cadastrar Produto)

Para criar um produto e relacioná-lo à Categoria com `id: 1`:

```json
POST http://localhost:4000/produtos
Content-Type: application/json

{
  "nome": "Baldur's Gate 3",
  "preco": 299.99,
  "categoria": {
    "id": 1 
  }
}