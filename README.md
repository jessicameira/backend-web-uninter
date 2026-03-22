# Baozi Store API

API REST desenvolvida para a atividade de Desenvolvimento Web Back-End.

## Tecnologias

- Java 11
- Spring Boot
- Spring Data JPA
- H2 Database
- Postman

## Estrutura MVC minima

- `model`
- `repository`
- `controller`

## Como executar

1. No terminal, dentro da pasta do projeto:
   - `./mvnw spring-boot:run` (se tiver Maven Wrapper)
   - ou `mvn spring-boot:run`
2. API sobe em: `http://localhost:8080`
3. Console H2: `http://localhost:8080/h2-console`
   - JDBC URL: `jdbc:h2:file:./data/baozistoredb`
   - User: `sa`
   - Password: (vazio)

## Entidades

### Cliente
- `id` (Long)
- `nome` (String)
- `clienteDesde` (LocalDate)

### Produto
- `id` (Long)
- `nome` (String)
- `preco` (BigDecimal)
- `estoque` (Boolean)

### Pedido
- `id` (Long)
- `clienteId` (Long)
- `produtoId` (Long)
- `quantidade` (Integer)

## Endpoints

### Cliente
- `POST /clientes`
- `GET /clientes`
- `GET /clientes/{id}`
- `DELETE /clientes/{id}`

### Produto
- `POST /produtos`
- `GET /produtos`
- `GET /produtos/{id}`
- `DELETE /produtos/{id}`

### Pedido
- `POST /pedidos`
- `GET /pedidos`
- `GET /pedidos/{id}`
- `DELETE /pedidos/{id}`

## JSON de exemplo (Postman)

### Criar cliente
`POST /clientes`
```json
{
  "nome": "NOME+RU",
  "clienteDesde": "2026-03-01"
}
```

### Criar produto
`POST /produtos`
```json
{
  "nome": "Baozi Tradicional",
  "preco": 9.90,
  "estoque": true
}
```

### Criar pedido
`POST /pedidos`
```json
{
  "clienteId": 1,
  "produtoId": 1,
  "quantidade": 3
}
```
