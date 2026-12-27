# Semaphores
En Semaphor er en tæller med to atomiske operationer:
- wait/acquire: venter, til tælleren er over 0, og tæller den ned.
- signal/release: tæller op, så en ventende tråd kan fortsætte.

Der er to typer:
- Binary semaphore (0 eller 1): kan give mutual exclusion ligesom en mutex.
- Counting semaphore: styrer adgang til et begrænset antal ressourcer, f.eks. N pladser.

Den vigtigste forskel til en mutex er, at en semafor ikke har en ejer. Enhver tråd må kalde release. Det gør den velegnet til signalering mellem tråde, men også let at bruge forkert.
![[04.1-Synchronisation-tools-1.pdf#page=17]]
![[04.1-Synchronisation-tools-1.pdf#page=18]]
## Danger
![[04.1-Synchronisation-tools-1.pdf#page=23]]

## Eksempler
![[04.1-Synchronisation-tools-1.pdf#page=19]]
![[04.1-Synchronisation-tools-1.pdf#page=20]]
![[04.1-Synchronisation-tools-1.pdf#page=21]]
![[04.1-Synchronisation-tools-1.pdf#page=22]]