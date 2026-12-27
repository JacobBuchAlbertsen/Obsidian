# Conditional variables
En mutex kan beskytte data, men den kan ikke fortælle en tråd, at noget har ændret sig. Uden andre værktøjer må tråden låse, tjekke, låse op og prøve igen, altså busy waiting. En condition variable `std::condition_variable` lader tråden sove, indtil en anden giver besked.

Den består i af tre ting:
- En mutex, der beskytter den delte tilstand.
- Et predicate, altså betingelsen man venter på, f.eks. i == 1.
- Selve condition variablen, som man venter på og notificerer.
![[06.1-Synchronisation-Examples-3.pdf#page=8]]
![[06.1-Synchronisation-Examples-3.pdf#page=10]]

`wait(lock, pred)` svarer til `while (!pred) wait(lock);` Det beskytter mod spurious wakeups, hvor tråden vågner uden grund. Det hjælper også, hvis notify kom, før tråden nåede at vente, for en notifikation gemmes ikke. Det kræver, at den delte tilstand ændres, mens mutex'en holdes.

Hvorfor unique_lock  
wait() skal kunne låse op og i igen undervejs, og det kan lock_guard ikke.
![[06.1-Synchronisation-Examples-3.pdf#page=11]]

Hvad sker der i `wait()` 
- Mutex'en frigives, og tråden går i Waiting. Det sker atomisk.
- Ved notify flyttes tråden til Ready.
- Når den kører igen, tager den mutex'en, før `wait()` returnerer.
- Predicatet tjekkes, og er det falsk, sover den videre.

`notify_one() `vækker én ventende tråd, og `notify_all()` vækker alle.
![[06.1-Synchronisation-Examples-3.pdf#page=12]]

![[06.1-Synchronisation-Examples-3.pdf#page=13]]

## Ekempel
![[06.1-Synchronisation-Examples-3.pdf#page=14]]
![[06.1-Synchronisation-Examples-3.pdf#page=15]]