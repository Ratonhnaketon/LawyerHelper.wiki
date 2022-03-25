## History
id: int<br/>
processId: int<br/>
description: string?<br/>

## Info
id: int<br/>
customersId: int?<br/>
processId: int?<br/>
description: string?<br/>

## Customer
id: int<br/>
name: string?<br/>
info: List<Info><br/>
process: List<Process><br/>

# Lawyers
id: int<br/>
name: string?<br/>
expertise: string?<br/>
process: List<Process>?


