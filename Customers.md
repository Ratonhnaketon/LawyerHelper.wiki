## Schema
id: int<br/>
name: string?<br/>
info: List<Info><br/>
process: List<Process><br/>

### GET /api/Customers
Retorna a lista com todos os clientes<br/>
Parâmetros: Nenhum<br/>
Retorno: Lista<Customer> Customers

### GET /api/Customers/{id}
Retorna os dados do cliente especificado pelo id<br/>
Parâmetros: int id<br/>
Retorno: Customer

### POST /api/Customers
Adiciona um novo usuário ao banco de dados<br/>
Parâmetros: Customer<br/>
Retorno: Customer

### PUT /api/Customers/{id}
Modifica os dados do cliente especificado pelo id<br/>
Parâmetros: id<br/>
Retorno: Nenhum

### DELETE /api/Customers/{id}
Deleta os dados do cliente especificado pelo id<br/>
Parâmetros: id<br/>
Retorno: Nenhum

### POST /api/Customers/{id}/info
Adiciona informação relacionado ao cliente especificado pelo id<br/>
Parâmetros: id, Info<br/>
Retorno: Customer

### DELETE /api/Customers{id}/info/{infoId}
Deleta a informação especificada pelo infoId do cliente especificado pelo id<br/>
Parâmetros: id, infoId<br/>
Retorno: Nenhum
