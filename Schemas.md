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

## Process
Id: int<br/>
Description: string<br/>
Deadline: Datetime?<br/>
State: int<br/>
lawyersIds: List<int>?<br/>
customersIds: List<int?><br/>
history: List<History>?<br/>
lawyers: List<Lawyers>?<br/>
customers: List<Customers>?<br/>

