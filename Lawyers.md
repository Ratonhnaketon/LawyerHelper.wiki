# Schema
id: int<br/>
name: string?<br/>
expertise: string?<br/>
process: List<Process>?

### GET /api/Lawyers
Parâmetros: Nenhum<br/>
Retorno: List<Lawyers> lawyers

### GET /api/Lawyers/{id}
Parâmetros: int id<br/>
Retorno: List<Lawyers>

### POST /api/Lawyers
Parâmetros: Lawyer lawyer<br/>
Retorno: Lawyer lawyer

### PUT /api/Lawyers/{id}
Parâmetros: int id, Lawyer lawyer<br/>
Retorno: Nenhum

### DELETE /api/Lawyers/{id}
Parâmetros: int id<br/>
Retorno: Nenhum