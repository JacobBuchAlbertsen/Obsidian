# Synchronization caveats
Synkronisering løser race conditions, men kan skabe nye problemer. De vigtigste for liveness-problemer, altså problemer der forhindrer programmet i at komme videre.

- **Deadlock**: tråde venter på hinanden i en cirkel. Det uddybes i [[5. Deadlocks]].
- **Priority inversion:** en lavprioritetstråd holder en lås, som en højprioritetstråd venter på. Ekstra: det bliver værst, hvis en mellemprioritetstråd fortrænger den lave. En løsning er priority inheritance, hvor låseholderen midlertidigt får den høje prioritet.
- **Starvation:** en tråd kommer aldrig til, fordi andre hele tiden kommer først.
- **Glemt unlock:** brug `lock_guard` eller `unique_lock`.
- **Misbrug af semaforer:** en ekstra release bryder beskyttelsen.
- **Instruction reordering:** hjemmelavede løsninger som Peterson kan fejle.
- **Spurious og mistede wakeups:** brug predicate, og ændr tilstanden under mutex'en.
- **Høj contention og busy waiting:** spild af CPU-tid.