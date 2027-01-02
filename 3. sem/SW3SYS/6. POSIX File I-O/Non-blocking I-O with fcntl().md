# Non-blocking I-O with fcntl()
fcntl (file control) er et generelt POSIX-kald til at manipulere en åben file descriptor: læse og ændre flags, duplikere descriptoren og låse filer.

```cpp
int flags = fcntl(STDIN_FILENO, F_GETFL, 0);
  
fcntl(STDIN_FILENO, F_SETFL, flags | O_NONBLOCK);
  
ssize_t n = read(STDIN_FILENO, buf, sizeof(buf));
```
-` F_GETFL` henter de nuværende status flags.
- `F_SETFL` skriver flags tilbage med `O_NONBLOCK `tilføjet.
- Man henter først, fordi man ellers ville overskrive de øvrige flags

Derefter håndteres resultatet:

```cpp
if (n == -1 && (errno == EAGAIN || errno == EWOULDBLOCK)) {  
	// ingen data endnu, lav noget andet  
}
```

![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=5]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=6]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=7]]

## Eksempel
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=8]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=9]]