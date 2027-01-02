# Non-blocking I-O with poll()
Poll() overvåger flere file descriptors på én gang og fortæller, hvilke der er klar. I stedet for at prøve read på hver enkelt spørger man kernen én gang.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=27]]
Vigtige flags er POLLIN (data kan læses), POLLOUT (der kan skrives), POLLERR (fejl), POLLHUP (forbindelsen er lukket) og POLLNVAL (ugyldig descriptor).

Timeout angives i millisekunder, og det er den vigtigste detalje:

- -1: vent uendeligt. Processen sover, til der sker noget.
- 0: returnér straks.
- N: vent højst N ms.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=28]]

## Eksempel
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=29]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=30]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=31]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=32]]