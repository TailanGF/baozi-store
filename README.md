# 🥟 Baozi Store – API REST

Trabalho de **Desenvolvimento Web Back-End** (UNINTER).
API REST para controle de **clientes**, **produtos** e **pedidos** da Baozi Store, loja de pãozinho chinês.

**Tecnologias:** Java 17 · Spring Boot 3 · Spring Data JPA · MySQL (ou H2) · Postman

## Estrutura (MVC)

```
src/main/java/com/baozi/store
├── model/        Produto, Cliente, Pedido (entidades JPA)
├── repository/   ProdutoRepository, ClienteRepository, PedidoRepository
└── controller/   ProdutoController, ClienteController, PedidoController
```

## Como executar

Pré-requisitos: JDK 17+ e Maven 3.9+ (ou abra o projeto no IntelliJ / Eclipse / VS Code).

**Opção 1 – MySQL** (padrão)
1. Tenha o MySQL rodando em `localhost:3306`.
2. Ajuste `spring.datasource.username` e `spring.datasource.password` em `src/main/resources/application.properties`.
3. Rode: `mvn spring-boot:run` (o banco `baozi_store` e as tabelas são criados automaticamente).

**Opção 2 – H2 (sem instalar nada)**
`mvn spring-boot:run -Dspring-boot.run.profiles=h2`

A API sobe em `http://localhost:8080`.

## Endpoints

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/clientes` | Criar cliente |
| GET | `/clientes/{id}` | Consultar cliente por ID |
| GET | `/clientes` | Listar clientes |
| DELETE | `/clientes/{id}` | Apagar cliente |
| POST | `/produtos` | Criar produto |
| GET | `/produtos/{id}` | Consultar produto por ID |
| GET | `/produtos` | Listar produtos |
| DELETE | `/produtos/{id}` | Apagar produto |
| POST | `/pedidos` | Criar pedido (valida cliente, produto e quantidade) |
| GET | `/pedidos/{id}` | Consultar pedido por ID |
| GET | `/pedidos` | Listar pedidos |
| DELETE | `/pedidos/{id}` | Apagar pedido |

## Exemplos de JSON

```json
// POST /clientes
{ "nome": "Tailan5191883", "clienteDesde": "2026-11-28" }

// POST /produtos
{ "nome": "Baozi de Carne", "preco": 8.50, "estoque": true }

// POST /pedidos
{ "clienteId": 1, "produtoId": 1, "quantidade": 3 }
```

Importe `postman/BaoziStore.postman_collection.json` no Postman para testar todas as requisições.

## Diagrama de caso de uso

![Caso de uso](docs/caso_de_uso.png)
