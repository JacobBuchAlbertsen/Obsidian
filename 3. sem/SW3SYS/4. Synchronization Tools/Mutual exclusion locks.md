# Mutual exclusion locks
En mutex er en lås, der beskytter en kritisk sektion. Den har to operationer, `lock()` og `unlock()`, og er implementeret med atomiske instruktioner. Er låsen taget, sættes tråden i en wait queue og bruger ikke CPU-tid, mens den venter.
Rækkefølge
- Tag låsen.
- Udfør den kritiske sektion.
- Frigiv låsen.
Kun den tråd, der har låst en mutex, må låse den op.
![[04.1-Synchronisation-tools-1.pdf#page=12]]
![[04.1-Synchronisation-tools-1.pdf#page=13]]

RAII-wrappere
- `std::lock_guard` låser, når den oprettes, og låser op, når scopet slutter, også ved exceptions.
- `std::unique_lock` gør det samme, men kan desuden låses op og i igen undervejs. Det kræver condition variables.
![[06.1-Synchronisation-Examples-3.pdf#page=9]]

## Eksempel
**Mutex eksempel**[[04.1-Synchronisation-tools-1.pdf#page=15]]
```cpp
voidmutex_example() { 
	constintnum_threads=10; 
	std::vectorthreads; 
	std::mutexthe_lock; 
	
	autolocking_thread=[&](intid) { 
		the_lock.lock(); //TrytoacquirelockandaccessCS std::cout<<"Thread#"<
```
