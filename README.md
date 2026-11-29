# Baozi Store – API REST

Projeto acadêmico de API REST para cadastro de clientes, produtos e pedidos.

## Tecnologias
- Java 17
- Spring Boot 3.4.5
- Spring Web
- Spring Data JPA
- H2 Database (em memória)
- Maven

## Executar
1. Abra a pasta no IntelliJ IDEA como projeto Maven.
2. Aguarde o Maven baixar as dependências.
3. Execute `BaoziStoreApplication.java`.
4. A API ficará disponível em `http://localhost:8080`.

> O banco H2 é em memória: os dados são apagados quando a aplicação é encerrada.

Console H2: `http://localhost:8080/h2-console`  
JDBC URL: `jdbc:h2:mem:baozidb` | usuário: `sa` | senha vazia.

## Endpoints
| Método | Caminho | Ação |
|---|---|---|
| POST | /api/clientes | Cadastrar cliente |
| GET | /api/clientes | Listar clientes |
| GET | /api/clientes/{id} | Consultar cliente |
| PUT | /api/clientes/{id} | Atualizar cliente |
| DELETE | /api/clientes/{id} | Excluir cliente |
| POST | /api/produtos | Cadastrar produto |
| GET | /api/produtos | Listar produtos |
| GET | /api/produtos/{id} | Consultar produto |
| PUT | /api/produtos/{id} | Atualizar produto |
| DELETE | /api/produtos/{id} | Excluir produto |
| POST | /api/pedidos | Registrar pedido |
| GET | /api/pedidos | Listar pedidos |
| GET | /api/pedidos/{id} | Consultar pedido |
| PUT | /api/pedidos/{id} | Atualizar pedido |
| DELETE | /api/pedidos/{id} | Excluir pedido |

## Exemplos JSON
Cliente:
```json
{"nome":"NOME COMPLETO + RU","clienteDesde":"2026-11-28"}
```
Produto:
```json
{"nome":"Baozi tradicional","preco":8.00,"estoque":true}
```
Pedido (use os IDs retornados pelos POSTs):
```json
{"clienteId":1,"produtoId":1,"quantidade":3}
```

## Observações
Os IDs são gerados automaticamente. Para criar um pedido, cadastre antes o cliente e o produto e utilize os IDs retornados. O projeto valida a existência dessas referências e a quantidade mínima de 1.
