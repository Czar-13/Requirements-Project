

```mermaid
classDiagram
    direction LR

    Farmer --o Field : owns
    Field --o Crops : grows
    Farmer --o Laborer : employs
    Farmer --o Contract : signs
    Farmer --o Field Visit : receives
    Farmer --o Training Visit : attends
    Farmer --o Audit Log : recorded in    

    Field Technician --o Field Visit : conducts
    Field Visit --o Field : occurs at 
    Field Visit --o Photo : captures
    Field Visit --o Incident : logs
    Field Technician -- Supervisor : reports to
    Field Technician --o Product Order : submits

    Contract --o Product : includes
    Contract --o Payment : generates
    Contract -- Customer: fullfilled for

    Crops --o Product: Harvested into 

    ProductOrder --o Product: requests
    Product --o Quality Rating : assigned
    