# Schema
id: int<br/>
name: string?<br/>
expertise: string?<br/>
process: List<Process>?

### GET /api/Lawyers
Retorna a lista de todos os advogados<br/>
Parâmetros: Nenhum<br/>
Retorno: List<Lawyers> lawyers

### GET /api/Lawyers/{id}
Retorna as informações do advogado especificado pelo id<br/>
Parâmetros: int id<br/>
Retorno: Lawyer lawyer

### POST /api/Lawyers
Adiciona um novo advogado no banco de dados<br/>
Parâmetros: Lawyer lawyer<br/>
Retorno: Lawyer lawyer

### PUT /api/Lawyers/{id}
Modifica os dados do advogado especificado pelo id<br/>
Parâmetros: int id, Lawyer lawyer<br/>
Retorno: Nenhum

### DELETE /api/Lawyers/{id}
Deleta o registro do advogado especificado pelo id<br/>
Parâmetros: int id<br/>
Retorno: Nenhum