# Deadlock Characterization
En deadlock er en tilstand, hvor en gruppe tråde alle venter på noget, som kun en anden tråd i samme gruppe kan frigive. Ingen kan derfor komme videre, og programmet går i stå uden at crashe.

En deadlock kommer til at **SKE* hvis:
- Mutual exclusion: mindst en ressource kan kun holdes af en tråd ad gangen. En mutex kan kun låses en gang.
- Hold and wait: en tråd holder en ressource, mens den venter på en anden. A holder mut_a og venter på mut_b.
- No preemption: en ressource kan ikke tages fra en tråd, den skal selv frigive den. Kun ejeren kan unlocke en mutex.
- Circular wait: der er en ring af ventende tråde. A venter på B, som venter på A.
![[05.1-deadlocks-3.pdf#page=5]]

## Eksempler
![[05.1-deadlocks-3.pdf#page=2]]
I sunshine-scenariet når A at tage begge låse, før B har taget nogen. B må vente til A fri gir mutexen.
![[05.1-deadlocks-3.pdf#page=3]]
I rainy day-scenariet tager A mut_a, og B tager mut_b. Nu venter A på mut_b, og B venter på mut_a, for evigt.

Koden er den samme i begge tilfælde. Kun schedulingen afgør udfaldet, så en deadlock kan overleve mange tests og først vise sig senere.
![[05.1-deadlocks-3.pdf#page=4]]
**Eksempel fra slide 6*
![[05.1-deadlocks-3.pdf#page=6]]