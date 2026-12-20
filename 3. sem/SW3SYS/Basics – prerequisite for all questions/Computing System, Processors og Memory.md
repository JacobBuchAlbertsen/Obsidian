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
Processing Arkitektur beskriver hvordan flere CPU'er tilgår hukommelse og kommuniker med hinanden. Her er der tre typer  **SMP**, **NUMA** og **Clustered system**

## tdlr
- SMP = Flere CPU'er, Fælles RAM.
- NUMA = Lokal RAM + adgang til andres RAM.
- Cluster = Flere selvstændige computere, der samarbejder.

## SMP
 SMP eller **S**ymmetric **M**ulti**P**rocessing bygger på flere CPU'er har adgang til den samme RAM, hver CPU her sin egen cache som ses i slidet. Her kører CPU'erne typisk på det samme operativsystem.

CPU'erne kan læse på sammetid fra RAM'ene, det betyder de kan arbejde parrellet. Dog er der en ulempe ved denne løsning hvis mange processorer prøver at tilgå den samme hukommelse på sammetid kan der ske Memory Contention. Dette resultere ydeevnen, da processorene kommer i "kø".

## NUMA
**N**on-**U**niform **M**emory **A**ccess. hvis man ser på slidet kan vi se, at alle CPU'er har deres egen tilknuttede RAM. Samt har de en relationen imellem hver CPU. Dette gør at alle CPU'er kan tilgå deres lokale- og fjern-hukommelse.

Dette skaber et scenarie hvor en f.eks. CPU 1 kan tilgå sin lokale hukommelse meget hurtigt, samt kan den også tilgå hukommelsen fra CPU 2, dette er dog ikke ligeså hurtigt som den lokale hukommelse. 

Denne form for opbygning fungere godt i større systemer med flere CPU'erne da det reducerer konkurrencen om hukommelse adgang. 

**Eksempel:**

- CPU 1 har sin egen lokale RAM.
- CPU 2 har sin egen lokale RAM.

Hvis CPU 1 skal læse fra sin egen RAM, går det hurtigt.
Hvis CPU 1 skal læse fra CPU 2's RAM, skal data overføres via forbindelsen mellem CPU'erne.

## Clustered System
Et Clustered System består af flere selvstændige computere, som er forbundet via et netværk.

Hver computer kaldes en **Node**.

- Hver node har sin egen CPU og RAM.
- Hver node har typisk sit eget operativsystem.
- Noderne kommunikerer via et netværk.
- Opgaver kan fordeles mellem flere noder.

**Eksempel:**

Et system med fire Raspberry Pi'er kunne se sådan her ud, når der skal laves beregninger.

1. Raspberry Pi 1 udfører beregning A.
2. Raspberry Pi 2 udfører beregning B.
3. Raspberry Pi 3 udfører beregning C.
4. Raspberry Pi 4 udfører beregning D.

Resultaterne kan derefter samles.

Det er et eksempel på parallel computing i et cluster.

**Ulempe:**

Kommunikation mellem noderne foregår via netværket, hvilket typisk er langsommere end kommunikation mellem CPU'er i samme computer.

![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=8]]