# POSIX File operations
POSIX (Portable Operating System Interface) er et sæt standarder for, hvordan UNIX-lignende systemer stiller funktionalitet til rådighed for programmer. Formålet er portabilitet. Før POSIX havde styresystemerne forskellige interfaces, så det var dyrt at flytte software fra det ene til det andet.

Funktionerne er system calls. Et kald laver en trap fra user space til kernel space, kernen udfører arbejdet, og kontrollen returneres. Derfor er de dyrere end almindelige funktionskald. Se [[Dual-mode operations]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=2]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=3]]

## Common POSIX calls
![[05.2-POSIX file IO and process-related system calls.pdf#page=4]]

## file descriptor "fd"
En file descriptor er et ikke-negativt heltal, der fungerer som et håndtag til noget åbent: en fil, socket, pipe eller enhed. Kernen holder selv styr på den tilhørende tilstand, fx positionen i filen og adgangsrettighederne.
- 0 er stdin, 1 er stdout, og 2 er stderr.
- open returnerer det laveste ledige tal, så den første fil får typisk 3.
- Descriptors skal lukkes, ellers får man resource leaks og kan ramme grænsen for åbne filer.
![[05.2-POSIX file IO and process-related system calls.pdf#page=5]]

### Open
```cpp
int fd = open(path, flags, mode);
```
Returnerer en file descriptor, eller -1 ved fejl.
![[05.2-POSIX file IO and process-related system calls.pdf#page=6]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=8]]

### Close
```cpp
close(fd);
```
Frigiver descriptoren og de tilhørende ressourcer. Returnerer 0 ved succes og -1 ved fejl.
![[05.2-POSIX file IO and process-related system calls.pdf#page=8]]

### Read
```cpp
n = read(fd, buf, count);
```
Læser højst count bytes ind i bufferen.

- n større end 0: antal læste bytes, som godt kan være færre end count.
- n lig 0: end of file.
- n lig -1: fejl, og errno fortæller hvilken.

read sætter ikke selv en nulterminator på. Vil man behandle data som en C-streng, skal man læse højst sizeof(buf) - 1 og selv sætte 0 bagefter.
![[05.2-POSIX file IO and process-related system calls.pdf#page=9]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=10]]

### Write
```cpp
n = write(fd, buf, count);
```
Returnerer antal skrevne bytes eller -1. Den vigtige pointe er, at write ikke garanterer, at alle count bytes bliver skrevet. Man skal tjekke returværdien og eventuelt skrive resten i en løkke.
![[05.2-POSIX file IO and process-related system calls.pdf#page=11]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=12]]

### IOCTL
ioctl (input/output control) bruges til det, der ikke passer ind i read og write, typisk konfiguration af enheder: sætte I2C-slaveadressen, indstille SPI-hastigheden eller anmode om GPIO-linjer. Se [[Non-blocking I-O with ioctl()]].

