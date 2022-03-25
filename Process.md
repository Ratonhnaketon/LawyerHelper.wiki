### GET /api/Process
Retorna todos os processos<br/>
Parâmetros: Nenhum<br/>
Retorno: List<Process> process

### GET /api/Process/{id}
Retorna o processo especificado pelo id<br/>
Parâmetros: int id<br/>
Retorno: Process process

### POST /api/Process
Adiciona um processo novo ao banco de dados<br/>
Parâmetros: Process process<br/>
Retorno: Process process

### PUT /api/Process/{id}
Modifica o processo com id especificado<br/>
Parâmetros: int id, Process process<br/>
Retorno: Nenhum

### DELETE /api/Process/{id}
Deleta o processo, info, history e relações com Lawyer e Customers se houver<br/>
Parâmetros: int id<br/>
Retorno: Nenhum

### POST /api/Process/{id}/info
Adiciona uma nova info no processo especificado pelo id<br/>
Parâmetros: int id, Info info<br/>
Retorno: Process

### POST /api/Process/{id}/history
Adiciona uma nova história no processo especificado pelo id<br/>
Parâmetros: int id, History history<br/>
Retorno: Process

### DELETE /api/Process/{id}/info/{infoId}
Deleta a info especificada pelo infoId no processo especificado pelo id<br/>
Parâmetros: int id, int infoId<br/>
Retorno: Nenhum

### DELETE /api/Process/{id}/historyId/{historyId}
Deleta a history especificada pelo historyId no processo especificado pelo id<br/>
Parâmetros: int id, int historyId<br/>
Retorno: Nenhum

### DELETE /api/Process/{id}/customer/{customersId}
Deleta a relação entre o Process e o Customer da Process_Relation<br/>
Parâmetros: id, customersId<br/>
Retorno: Nenhum

### DELETE /api/Process/{id}/lawyer/{lawyerId}
Deleta a relação entre o Process e o Lawyer da Process_Relation<br/>
Parâmetros: int id, int lawyerId<br/>
Retorno: Nenhum