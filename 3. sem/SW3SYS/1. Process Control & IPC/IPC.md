# IPC
Hvad er Inter Process Communication?
Normalt har hver proces sit eget virtuelle hukommelsesområde. Det betyder, at **proces A ikke bare kan læse eller ændre variabler i proces B**. Men nogle gange har processer brug for at samarbejde.
![[02.1-Process-Management.pdf#page=12]]
## Shared memory
Ved Shared Memory får to eller flere processer adgang til det samme område i hukommelsen.

**Eksempel**
1. Proces A skriver tallet `25` i Shared Memory.
2. Proces B læser tallet `25` fra Shared Memory.
3. Proces B kan nu bruge værdien.

Begge processer arbejder altså med det samme hukommelsesområde.

**Fordele:**

- Meget hurtig kommunikation.
- Data behøver ikke kopieres mellem processerne for hver overførsel.
- Begge processer kan læse og skrive.

**Ulemper:**

- Man skal selv oprette og administrere den delte hukommelse.
- Processerne skal synkroniseres.

**Synkronisering**

Problemet opstår når proces A og B begge forsøger at ændre den samme variable samtidig. 

Her opstår det der kaldes en **Race Condition** hvor resultatet afhænger af rækkefølgen processerne udfører deres instruktioner i. 

Dette kan løses via **Mutex** f.eks. se 
## Message passing
Se [[7. Message Passing & Queues]] for mere.

![[02.1-Process-Management.pdf#page=13]]