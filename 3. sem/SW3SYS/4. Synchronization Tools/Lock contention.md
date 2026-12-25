# Lock centention
Contention betyder konkurrence om en lås. En lås er uncontended, når en tråd kan få den med det samme, og contended, når tråden må vente.
- High contention: mange tråde prøver at få låsen.
- Low contention: låsen er som regel fri.
- Høj contention giver dårlig performance, fordi trådene reelt kører efter hinanden, og der bruges tid på at flytte dem mellem køerne.

![[04.1-Synchronisation-tools-1.pdf#page=14]]

## Lock Free
Lock-free algoritmer er et alternativ, der bruger atomiske operationer i stedet for låse.
![[04.1-Synchronisation-tools-1.pdf#page=28]]
![[04.1-Synchronisation-tools-1.pdf#page=29]]
