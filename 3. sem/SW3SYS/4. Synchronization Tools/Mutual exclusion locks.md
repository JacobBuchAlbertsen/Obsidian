# Mutual exclusion locks
En mutex er en lås, der beskytter en kritisk sektion. Den har to operationer, `lock()` og `unlock()`, og er implementeret med atomiske instruktioner. Er låsen taget, sættes tråden i en wait queue og bruger ikke CPU-tid, mens den venter.
Rækkefølge
- Tag låsen.
- Udfør den kritiske sektion.
- Frigiv låsen.
Kun den tråd, der har låst en mutex, må låse den op.
![[04.1-Synchronisation-tools-1.pdf#page=12]]
![[04.1-Synchronisation-tools-1.pdf#page=13]]

## RAII-wrappere
se [[RAII]]
- `std::lock_guard` låser, når den oprettes, og låser op, når scopet slutter, også ved exceptions.
- `std::unique_lock` gør det samme, men kan desuden låses op og i igen undervejs. Det kræver condition variables.
![[06.1-Synchronisation-Examples-3.pdf#page=9]]

## Spinlocks
En spinlock venter aktivt i en løkke i stedet for at sove: `while (lock_.exchange(true));` Så længe exchange returnerer true, holder en anden låsen.

- Fordel: ingen context switch.
- Ulempe: bruger CPU-tid på at vente.
- Tommelfingerregel: kun hvis ventetiden er kortere end to context switches (én for at lægge tråden til at sove og én for at vække den).
- `memory_order_acquire` ved låsning og release ved oplåsning sikrer, at koden i den kritiske sektion ikke flyttes ud af den.

## Monitor
En monitor er et objekt, der selv indkapsler sine data og sin lås. I eksemplet er `value_ privat`, og `increment()` og `get()` låser selv. Brugeren kan derfor ikke glemme låsen. mutex'en er mutable, så den kan låses i den const metode `get()`.

![[04.1-Synchronisation-tools-1.pdf#page=24]]
![[04.1-Synchronisation-tools-1.pdf#page=25]]

![[04.1-Synchronisation-tools-1.pdf#page=16]]
## Eksempel
**Mutex eksempel**[[04.1-Synchronisation-tools-1.pdf#page=15]]
```cpp
voidmutex_example() { 
	constintnum_threads=10; 
	std::vectorthreads; 
	std::mutexthe_lock; 
	
	autolocking_thread=[&](intid) { 
		the_lock.lock(); //Try to acquire lock and access CS 
		std::cout<<"Thread#"<< id
				 << " running" std::endl;
		the_lock.unlock(); //Releaselock 
		};
	//Launch threads and wait for them to join
	for(inti= 0;i<num_threads;++i)
		threads.emplace_back(locking_thread, i);
	
	for(auto&t: threads)
		t.join();
}
```
