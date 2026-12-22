# Multicore
Concurrency betyder, at flere opgaver er i gang i samme tidsrum. Parallelism betyder, at de udføres i præcis samme øjeblik. På én kerne kan man kun have concurrency, fordi trådene skiftes til at køre (interleaving). På flere kerner kan OS fordele dem, så de kører parallelt.
![[03.2a-Threads-and-Concurrency.pdf#page=5]]

Der er nogle udfordringer ved multicore, disse kan ses på slidet under:
![[03.2a-Threads-and-Concurrency.pdf#page=7]]

# Amdahl’s law
Amdahls lov siger, hvor meget et program højst kan blive hurtigere, når kun en del af det kan optimeres eller paralleliseres:

$$
Speedup = 1 / ((1 - p) + p / N)
$$

Her er $p$ andelen, der kan paralleliseres, og $N$ er antallet af kerner (eller den faktor, delen bliver hurtigere). Pointen er, at den serielle del sætter loftet. Når $N$ går mod uendelig, går speedup mod $1 / (1 - p)$. Er 90 % parallelt, kan man altså aldrig få mere end 10 gange speedup.

![[03.2a-Threads-and-Concurrency.pdf#page=6]]
> [!fejl i slide. t_optimised_A2 = (1-0,7) + 0,7/3 = 0,65 burde at være t_optimised_A2 = (1-0,7) + 0,7/2 = 0,65. Da der er 2 kerner og ikke 3]