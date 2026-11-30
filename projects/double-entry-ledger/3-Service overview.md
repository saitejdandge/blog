# Service Overview  
  
How the service is put together.  
  
## Inside the service  
  
```mermaid
flowchart TD
  Client["Client"] -->|"HTTP"| Routes["Routes: take the request and send the response"]
  Routes --> Service["Service: check the rules"]
  Service --> Repository["Repository: read and write the data"]
  Repository -->|"SQL"| Database["Database"]
```
  
## How a transfer works  
  
```mermaid
flowchart TD
  checkRules["1. Check the rules"] --> readBalances["2. Read both balances"]
  readBalances --> checkFunds{"3. Enough money?"}
  checkFunds -->|"No: stop with no change"| stopped["Transfer rejected"]
  checkFunds -->|"Yes"| writeEntries["4. Write the transaction and two entries"]
  writeEntries --> commit["5. Commit: all or nothing"]
```
  
## In production  
  
The same service, with more around it.  
  
```mermaid
flowchart TD
  Clients["Clients"] --> LoadBalancer["Load Balancer"]
  LoadBalancer --> LedgerService["Ledger Service: several copies"]
  LedgerService --> Primary["Postgres Primary"]
  Primary --> Standby["Standby"]
  Primary --> Backups["Backups"]
  Primary --> ReadReplica["Read Replica"]
  Primary --> Outbox["Outbox"]
  Outbox --> Kafka["Kafka"]
  Kafka --> OtherSystems["Other systems"]
```
  
| Part             | Why                                                       |  
|------------------|-----------------------------------------------------------|  
| Load Balancer    | shares requests across the service copies                 |  
| Postgres Primary | source of truth. A transfer is done once it commits here  |  
| Standby          | takes over if the primary fails                           |  
| Backups          | restore the data after a disaster or a mistake            |  
| Read Replica     | serves reports. It can lag, so balances are not read here |  
| Outbox, Kafka    | tell other systems what happened. They never hold balances |