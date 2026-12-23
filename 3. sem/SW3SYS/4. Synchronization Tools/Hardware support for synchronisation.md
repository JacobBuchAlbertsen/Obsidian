# Hardware support for synchronisation
Siden at synkronisering er påkrævet, nu til dags, er der hardware support indbygget i CPU'er i dag.
- [[Hardware support for synchronisation#Memory Barriers|Memory Barriers]]
- [[Hardware support for synchronisation#Atomic Barriers|Atomic Barriers]]
![[04.1-Synchronisation-tools-1.pdf#page=8]]
## Memory Barriers
En barriere sikrer, at load/store-operationer før den er udført, før de efterfølgende må udføres. Den styrer altså rækkefølgen, men giver ikke i sig selv mutual exclusion.

I eksemplet under ses det at der bliver brugt `std::atomic_thread_fence();`. Som er en barrier.
![[04.1-Synchronisation-tools-1.pdf#page=9]]
## Atomic Barriers
En atomisk operation udføres udeleligt: andre tråde ser den enten som slet ikke sket eller helt færdig.
- `load()` og `store()` læser og skriver.
- test-and-set sætter en ny værdi og returnerer den gamle. I eksemplet vises det med `exchange()`.
- compare-and-swap opdaterer kun, hvis værdien er den forventede. `compare_exchange_strong()`.
![[04.1-Synchronisation-tools-1.pdf#page=10]]
**Eksempel**
![[04.1-Synchronisation-tools-1.pdf#page=11]]

