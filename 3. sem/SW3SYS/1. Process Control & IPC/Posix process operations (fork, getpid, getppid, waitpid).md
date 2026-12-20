# Posix process operations (fork, getpid, getppid, waitpid)
I UNIX oprettes nye processer med fork og exec.
- **Fork** duplikerer processens kontekst og kører i den duplikerede kontekst
-  **Exec** udfører et nyt program i den nuværende kontekst (samme pid)  
Når man skriver `ls` i bash, kalder bash fork, barnet kalder exec for at køre `ls`, og forælderen venter på at barnet bliver færdigt (join). Med & i slutningen kører `ls` i baggrunden, og forælderen fortsætter straks.
![[02.1-Process-Management.pdf#page=10]]

## Fork, getpid, getppid
![[05.2-POSIX file IO and process-related system calls.pdf#page=16]]
### Eksempel
**Diagram eksempel**
![[05.2-POSIX file IO and process-related system calls.pdf#page=18]]
**Kode eksempel**
![[05.2-POSIX file IO and process-related system calls.pdf#page=17]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=19]]

## Waitpid
![[05.2-POSIX file IO and process-related system calls.pdf#page=20]]
![[05.2-POSIX file IO and process-related system calls.pdf#page=21]]
### Eksempel
**Diagram eksempel**
![[05.2-POSIX file IO and process-related system calls.pdf#page=22]]