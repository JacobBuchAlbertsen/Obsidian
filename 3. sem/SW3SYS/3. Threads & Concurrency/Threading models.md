# Threading Models
## Definition
En user thread er den tråd, din applikation opretter og ser. En kernel thread er OS'ets repræsentation, som scheduleren faktisk kan sætte på en kerne.
![[03.2a-Threads-and-Concurrency.pdf#page=8]]

## Modeller
**Many-to-one:** mange user threads på én kernel thread.
- Trådstyringen sker i user space, så den er billig
- Kun én tråd kan køre ad gangen, så ingen parallelitet
- Ét blokerende systemkald blokerer alle trådene
- Bruges stort set ikke i dag, men minder om asynkron scheduling

**One-to-one:** hver user thread har sin egen kernel thread.
- Tråde kan blokere uafhængigt og køre parallelt
- Hver tråd koster ressourcer i kernen
- Bruges i Linux og Windows, og det er det. Det er det std::thread på din Pi bruger

**Many-to-many:** mange user threads fordeles på et antal kernel threads.
- Antallet kan tilpasses maskinens ressourcer
- Blokerer en tråd, kan en anden blive scheduleret
- Kompliceret at implementere, så den bruges sjældent af operativsystemer

**Two-level:** many-to-many, hvor enkelte tråde desuden kan bindes fast til en kernel thread. Endnu mere fleksibel og endnu mere kompleks, og mindre relevant med mange kerner.

![[03.2a-Threads-and-Concurrency.pdf#page=9]]