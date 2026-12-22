# Scheduling algorithms & criteria
Se også [[Scheduling]].
## Burst cycle
En tråd skifter mellem CPU bursts, hvor den regner, og I/O bursts, hvor den venter. Når den venter, vælger scheduleren en anden fra ready-køen.
![[03.2b-cpu-scheduling-1.pdf#page=2]]

## Defination
Ved non-preemptive (cooperative) scheduling afgiver tråden selv CPU'en. Ved preemptive scheduling kan OS afbryde den. Det forhindrer, at én tråd sidder på CPU'en, men giver race conditions og gør timing uforudsigelig. Linux, Windows og macOS er preemptive.
![[03.2b-cpu-scheduling-1.pdf#page=3]]

## Kriterierne
- **CPU utilization:** hvor travlt CPU'en har (maksimeres)
- **Throughput:** færdige processer pr. tidsenhed (maksimeres)
- **Turnaround time:** fra en proces indsendes, til den er færdig (minimeres)
- **Waiting time:** samlet tid i ready-køen, ikke i waiting-køen (minimeres)
- **Response time:** fra indsendelse til første reaktion (minimeres)
![[03.2b-cpu-scheduling-1.pdf#page=4]]

## Algorithms
- **FCFS:** i den rækkefølge de kommer. Simpel, men korte opgaver kan hænge bag en lang (convoy-effekten).
- **SJF:** korteste burst først. Giver lavest gennemsnitlig ventetid, men burst-længden skal gættes.
- **Round Robin:** hver får et time quantum på skift. God responstid. For lille quantum giver mange context switches, for stort ligner FCFS.
- **Priority:** højeste prioritet først. Lave prioriteter kan sulte (starvation), hvilket løses med aging.
- **Multilevel (feedback) queue:** flere køer med hver sin prioritet. Med feedback kan processer flytte mellem dem.
![[03.2b-cpu-scheduling-1.pdf#page=5]]