Kilder:  [[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf | 01.1b]]

# Computing systems og OS
Rollen af en OS er at være mellemlaget, der administrere processortid, hukommelse og I/O. Som ses på slidet nedenunder finder man OS'et mellem applications laget og hardware laget. Applikationer går altså igennem OS'et, Se [[Dual-mode operations]]
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=2]]
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=3]]

# Von Neumann-arkitektur 
Von Nuemann arkitekturen beskriver hvordan en computer er opbygget og hvordan dens CPU, hukommelse og I/O arbejder sammen. Se modellen under.

Det essentielle i denne  arkitektur er at program instruktioner og data ligger i den samme memory. 

Et kendt problem i denne struktur er at CPU'en er hurtigere end memory'en. Så derfor bruges et hierarchy se [[#Memory Hierachy]]

Blokkene er forklaret i tabellen under: 

| Komponent                       | Funktion                                                                    |
| ------------------------------- | --------------------------------------------------------------------------- |
| **CPU**                         | Computerens processor, som udfører instruktioner.                           |
| **Control Unit (CU)**           | Styrer, hvilke instruktioner CPU'en skal udføre.                            |
| **Arithmetic Logic Unit (ALU)** | Udfører matematiske og logiske operationer, fx addition og sammenligninger. |
| **Memory**                      | Gemmer både data og programinstruktioner.                                   |
| **Input**                       | Modtager information, fx fra et tastatur eller en sensor.                   |
| **Output**                      | Sender resultater ud, fx til en skærm eller LED.                            |
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=4]]

# Memory Hierachy
Som ses i tabellen under er der hukommelsen byggen op i et hierarki. Det der kan ses er at jo hurtiger at CPU'en skal kunne tilgå den gældene data, jo mindre er også dens lager sted. Her ses det for eksempel at registers ligger i toppen, dette er en meget lille hukommelse som kun tager en ca 1 CPU cyklus at tilgå. Se tabellen under. 

CPU'en kan kun tilgå registre og main memory direkte. Alt andet skal først loades. Cache er der til at skjule hastigheds forskellen mellem CPU'en og RAM.

| Niveau            | Egenskab                                        |
| ----------------- | ----------------------------------------------- |
| Registre          | Inde i CPU'en, adgang på ca. 1 CPU-cyklus       |
| Cache (L1/L2/...) | Gemmer ofte brugte instruktioner og data        |
| Main memory (RAM) | Adgang via memory bus tager mange CPU-cyklusser |
| Disk/storage      | Langsomt, men stort og vedvarende               |

![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=5]]
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=6]]

# Processors
Slidet under forklare meget sig selv. Det vigtige takeaway er at en Processor med flere Cores har muligheden for at udføre opgaver parallelt  med hinanden. 

Det er vigtigt at skelne imellem en Duel-core og en SIMD. 
- En multicore kan udføre forskellige intruktuioner samtidig.
- En SIMD udføre den samme instruktion på flere forskellige dataelementer samtidigt. 
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=7]]

Evt se [[Amdahl’s law]].

# Processing Architecture

![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=8]]