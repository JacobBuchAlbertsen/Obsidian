# Non-blocking I-O with ioctl()
ioctl er beregnet til enhedsspecifikke operationer på terminaler, sockets, block devices, netværksinterfaces og lignende.

```cpp
ioctl(fd, request, argp);
```

- `request `er en kommandokode, der afgør, hvad der skal ske.
- `argp` er typisk en pointer til data, der sendes ind eller ud.
- Returnerer typisk 0 ved succes og -1 ved fejl.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=10]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=11]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=12]]

## Eksempel
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=14]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=15]]