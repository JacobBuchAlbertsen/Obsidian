# IPC
Hvad er Inter Process Communication?
Normalt har hver proces sit eget virtuelle hukommelsesområde. Det betyder, at **proces A ikke bare kan læse eller ændre variabler i proces B**. Men nogle gange har processer brug for at samarbejde.
![[02.1-Process-Management.pdf#page=12]]
## Memory

| Egenskab                   | Shared Memory                         | Message Passing                               |
| -------------------------- | ------------------------------------- | --------------------------------------------- |
| Deler hukommelse           | Ja                                    | Nej                                           |
| Hastighed                  | Typisk meget hurtig                   | Kan have større overhead                      |
| Synkronisering             | Skal håndteres eksplicit              | Delvist håndteret af kommunikationsmekanismen |
| Kommunikation over netværk | Normalt nej                           | Ja                                            |
| Eksempel                   | POSIX Shared Memory                   | Pipes, Sockets                                |
| Dataoverførsel             | Læsning/skrivning i fælles hukommelse | Afsendelse/modtagelse af beskeder             |

**Eksempler på de to UNIX**
![[02.1-Process-Management.pdf#page=14]]
### Shared Memory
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
### Message passing
Se [[7. Message Passing & Queues]] for mere.

Ved Message Passing kommunikerer processerne ved at sende beskeder til hinanden.

De behøver ikke dele hukommelse.

**Eksempel**

1. Proces A sender beskeden `25`.
2. Operativsystemet håndterer overførslen.
3. Proces B modtager beskeden `25`.

**Eksempel fra slide**

På dit første slide står der:

```bash
mkfifo myfifo
cat myfifo &
echo 123 > myfifo
```

**Trin 1: Opret en FIFO**

```bash
mkfifo myfifo
```

Opretter en _Named Pipe_, som processer kan bruge til at kommunikere.

**Trin 2: Start en proces, der læser**

```bash
cat myfifo &
```

- `cat` forsøger at læse data fra pipen.
- `&` betyder, at kommandoen kører i baggrunden.
- `cat` blokerer, indtil en anden proces åbner pipen til skrivning.

**Trin 3: Send en besked**

```bash
echo 123 > myfifo
```

Her skriver `echo` tallet `123` til pipen.

`cat` modtager dataene og udskriver:

```bash
123
```

Det er et eksempel på **Message Passing mellem to processer**.

![[02.1-Process-Management.pdf#page=13]]

