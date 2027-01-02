# Handling deadlocks
![[05.1-deadlocks-3.pdf#page=11]]

Ignorering kan være rimelig, hvis deadlocks er sjældne, og en genstart er billig. Det er i praksis, hvad Linux og Windows gør for programmer.

# The tree

## Prevention
Prevention går ud på at sikre, at mindst en af de fire betingelser aldrig kan opfyldes.
- Mutual exclusion: brug delbare ressourcer, fx read-only filer og immutable data. Det kan ikke altid lade sig gøre, for noget data skal beskyttes.
- Hold and wait: tag alle ressourcer på en gang, eller slip dem du har, før du beder om en ny. Ulempen er dårlig udnyttelse og mulig starvation.
- No preemption: kan man ikke få den næste ressource, slipper man den, man har, og prøver igen. I C++ kan det gøres med `try_lock()`.
- Circular wait: giv alle ressourcer en fast rækkefølge, og lås altid i den rækkefølge. Det er den mest praktiske løsning.
![[05.1-deadlocks-3.pdf#page=12]]
![[05.1-deadlocks-3.pdf#page=13]]
Her låser begge tråde mut_a før mut_b. Den tråd, der får mut_a, kan altid få mut_b, og derfor kan der ikke opstå en cirkel.
![[05.1-deadlocks-3.pdf#page=14]]

## Avoidance
Avoidance sker under kørslen. Systemet får på forhånd oplyst, hvor mange ressourcer hver tråd højst kan få brug for, og giver kun en ressource, hvis systemet bagefter er i en safe state. Safe state betyder, at der findes en rækkefølge, hvor alle tråde kan blive færdige. Det er idéen i [[Bankers algorithm]].
![[05.1-deadlocks-3.pdf#page=15]]

## Detection & Recovery
Deadlocks får lov at opstå, og systemet tjekker med jævne mellemrum
- Med én instans pr. ressource kan RAG'en forenkles til en wait-for graph, hvor ressourceknuderne fjernes, så der kun står, hvilken tråd der venter på hvilken.
- En cirkel i wait-for grafen er en deadlock. Søgningen koster O(n²), hvor n er antal tråde.
- Recovery sker ved at afbryde en eller flere tråde eller ved at tage en ressource fra en tråd (preemption).
- Det koster noget: arbejde går tabt, data kan være efterladt halvfærdige, og samme tråd kan blive valgt hver gang (starvation).

![[05.1-deadlocks-3.pdf#page=16]]