# Critical section problem 
Den kritiske sektion er den del af koden, hvor en tråd tilgår delte data, som andre tråde også kan tilgå. Problemet går ud på at lave en protokol for, hvordan man kommer ind og ud af den. En løsning skal opfylde tre krav:

- **Mutual exclusion:** kun én tråd kan være i den kritiske sektion ad gangen.
- **Progress:** hvis sektionen er fri, er det kun de tråde, der vil ind, som er med til at afgøre, hvem der kommer til, og valget må ikke udskydes i det uendelige.
- **Bounded waiting:** der er en øvre grænse for, hvor mange gange andre kan komme foran en ventende tråd.
![[04.1-Synchronisation-tools-1.pdf#page=5]]

## Eksempel
![[04.1-Synchronisation-tools-1.pdf#page=6]]
![[04.1-Synchronisation-tools-1.pdf#page=7]]