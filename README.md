# 🍽️ API Restaurant

API REST para gerenciamento de pedidos de restaurante: controle de mesas, sessões de atendimento, produtos do cardápio e pedidos, com cálculo automático da conta por mesa.

> Projeto desenvolvido durante o curso da [Rocketseat](https://www.rocketseat.com.br/) com o objetivo de praticar criação de APIs REST com Node.js, TypeScript e banco de dados relacional.

## 🚀 Tecnologias

- **Node.js**
- **TypeScript**
- **Express** — framework para as rotas e middlewares
- **Knex** — query builder para acesso ao banco
- **Zod** — validação de dados das requisições
- **SQLite** — banco de dados

## 📁 Estrutura do projeto

```
src/
├── controllers/      # Lógica das rotas (orders, products, tables, tables-sessions)
├── database/
│   ├── migrations/   # Criação das tabelas (products, tables, tables-sessions, orders)
│   ├── seeds/        # Dados iniciais (insert-products, insert-tables)
│   ├── types/        # Tipagens dos repositórios
│   └── knex.ts       # Configuração da conexão
├── middlewares/      # Tratamento de erros
├── routes/           # Definição das rotas da API
├── utils/            # Classe AppError para erros tratados
└── server.ts         # Ponto de entrada da aplicação
```

## ⚙️ Como rodar o projeto

Clone o repositório:

```bash
git clone https://github.com/SEU-USUARIO/api-restaurant.git
cd api-restaurant
```

Instale as dependências:

```bash
npm install
```

Rode as migrations e seeds para criar e popular o banco:

```bash
npm run knex -- migrate:latest
npm run knex -- seed:run
```

Inicie o servidor em modo de desenvolvimento:

```bash
npm run dev
```

A API estará disponível em `http://localhost:3333` (ajuste a porta conforme o seu `server.ts`).

## 📌 Endpoints

> Os endpoints abaixo seguem a estrutura de rotas do projeto. Confira no seu código os caminhos e métodos exatos.

### Produtos

| Método | Rota             | Descrição                  |
|--------|------------------|----------------------------|
| GET    | `/products`      | Lista os produtos          |
| POST   | `/products`      | Cria um novo produto       |
| PUT    | `/products/:id`  | Atualiza um produto        |
| DELETE | `/products/:id`  | Remove um produto          |

### Mesas

| Método | Rota       | Descrição          |
|--------|------------|--------------------|
| GET    | `/tables`  | Lista as mesas     |

### Sessões de mesa

| Método | Rota                    | Descrição                      |
|--------|-------------------------|--------------------------------|
| GET    | `/tables-sessions`      | Lista as sessões               |
| POST   | `/tables-sessions`      | Abre uma sessão em uma mesa    |
| PATCH  | `/tables-sessions/:id`  | Encerra uma sessão             |

### Pedidos

| Método | Rota                                   | Descrição                                   |
|--------|----------------------------------------|---------------------------------------------|
| POST   | `/orders`                              | Cria um pedido                              |
| GET    | `/orders/table-session/:table_session_id` | Lista os pedidos de uma sessão          |
| GET    | `/orders/table-session/:table_session_id/total` | Retorna o total e a quantidade da conta |

## 🧠 O que pratiquei neste projeto

- Estruturação de uma API REST com **controllers**, **routes** e **middlewares**
- Migrations e seeds com **Knex**
- Validação de entrada com **Zod**
- Tratamento centralizado de erros com uma classe `AppError` customizada
- Consultas com agregação (`SUM`, `COALESCE`) para calcular o total da conta de cada mesa

---

Feito durante os estudos na Rocketseat 🚀
