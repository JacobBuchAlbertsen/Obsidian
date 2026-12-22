# Threaded process
## Defination
Se [[Process anatomy]].

Et program er bare en fil på disken, og en proces er programmet under udførelse. En tråd er en selvstændig udførelsesvej inde i processen. En almindelig proces har en tråd og kan derfor kun være et sted i koden ad gangen. En flertrådet proces har flere tråde, som arbejder i det samme adresserum. 

I slidet under er der illustreret hvordan threaded process bliver opdelt med fælles hukommelse. 
Delt mellem trådene:
- Koden (text), globale og statiske variable (data) og heapen
- Åbne filer og andre ressourcer fra OS

Hver tråd har sin egen:
- Stack (lokale variable og returadresser)
- Program counter og registre
- Et thread ID og en tilstand [[Process state|(ready, running, waiting)]]

Fordelen ved delt hukommelse er, at kommunikation er hurtig og nem. Ulempen er, at den kræver synkronisering for at undgå f.eks. deadlocks.

![[03.2a-Threads-and-Concurrency.pdf#page=3]]

I/O-bound og CPU-bound:
- En I/O-bound opgave venter det meste af tiden. Andre tråde kan bruge CPU'en imens, så flere tråde hjælper på en kerne.
- En CPU-bound opgave regner hele tiden. Flere tråde på samme kerne gør den ikke hurtigere, kun flere kerner gør.
![[03.2a-Threads-and-Concurrency.pdf#page=4]]
