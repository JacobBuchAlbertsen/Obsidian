# Process state
En proces skifter mellem forskellige stadier, i slidet og tabellen under kan vi se fem af dem.

| State          | Forklaring                                            |
| -------------- | ----------------------------------------------------- |
| **New**        | Processen er ved at blive oprettet.                   |
| **Ready**      | Processen er klar til at køre, men venter på CPU-tid. |
| **Running**    | Processen udføres på CPU'en.                          |
| **Waiting**    | Processen venter på en hændelse, eksempelvis I/O.     |
| **Terminated** | Processen er afsluttet.                               |
![[03.2a-Threads-and-Concurrency.pdf#page=4]]

![[02.1-Process-Management.pdf#page=11]]

## Bound task
### CPU Bound
En CPU bound task, bruger størstedelen af sin tid på beregninger.
Den er vist med den grønne cyklus. 
Typisk skal denne form for task ikke vente på noget og derfor bevæger den sig imellem **Ready** og **Running**.

### I/O Bound
En I/O bound task venter ofte på inputs eller outputs, dette kunne være data fra en harddisk, modtagelse af data fra netværket eller kommunikationer mellem andre enheder.
I den går i **Waiting** når der skal vente på data gør at andre processor kan få CPU tid. 

I/O bound task er market med rød.

