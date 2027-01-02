# Non-blocking I-O with ioctl()
ioctl er beregnet til enhedsspecifikke operationer på terminaler, sockets, block devices, netværksinterfaces og lignende.

```cpp
ioctl(fd, request, argp);
```

- `request `er en kommandokode, der afgør, hvad der skal ske.
- `argp` er typisk en pointer til data, der sendes ind eller ud.
- Returnerer typisk 0 ved succes og -1 ved fejl.

Non-blocking slås til med FIONBIO:

```cpp
int flags = 1;  
ioctl(STDIN_FILENO, FIONBIO, &flags);
```

Værdien 1 giver non-blocking, og 0 giver blocking. Bagefter opfører read sig præcis som med fcntl. Forskellen ligger kun i, hvordan man slår det til, og man behøver ikke hente de gamle flags først.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=10]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=11]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=12]]

- Formål: fcntl styrer file descriptoren generelt, ioctl styrer den bagvedliggende enhed.
- Portabilitet: fcntl er standardiseret og portabel. ioctl-koder er ofte platform- eller enhedsspecifikke.
- Typisk brug: fcntl til non-blocking, fillåse og duplikering. ioctl til hardwarekonfiguration og terminal- og netværksindstillinger.
- Til non-blocking alene er fcntl det mest portable valg.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=15]]

## Eksempel
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=14]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=15]]