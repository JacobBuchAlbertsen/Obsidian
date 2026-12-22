# Scheduling
Idéen er at holde CPU'en optaget. Når en proces venter på I/O, vælger CPU-scheduleren en ny proces fra ready-køen CPU-I/O burst cycle. Se også [[Scheduling algorithms & criteria]].
![[03.2b-cpu-scheduling-1.pdf#page=2]]
![[03.2b-cpu-scheduling-1.pdf#page=3]]
![[03.2b-cpu-scheduling-1.pdf#page=4]]
![[03.2b-cpu-scheduling-1.pdf#page=5]]
## CFS
### Nice numbers
Jo lavere nice nummer, desto højere prioritet 

| Nice Number | Prioritet         | CPU-tid      |
| ----------- | ----------------- | ------------ |
| -20         | Meget høj         | Meget mere   |
| -10         | Høj               | Mere         |
| 0           | Normal (standard) | Normal       |
| +10         | Lav               | Mindre       |
| +19         | Meget lav         | Meget mindre |

**Eksempel**
- **Proces A:** Nice = 0
- **Proces B:** Nice = +5

Proces A får cirka 75 % af CPU-tiden, mens proces B får cirka 25 %.

Det skyldes, at en forskel på 5 i Nice Number svarer til cirka 3 gange så stor vægt i CFS.
### VRT
Virtual runtime er et mål for hvor meget CPU tid en proces har brugt, som er justeret efter processens Nice nummer. 

**1. Eksempel**

| Proces        | Faktisk CPU-tid | Virtual Runtime |
| ------------- | --------------- | --------------- |
| A (Nice = 0)  | 10 ms           | 10 ms           |
| B (Nice = +5) | 10 ms           | Ca. 30 ms       |

Selvom begge processer har kørt i **10 ms**, har proces B fået en højere Virtual Runtime.

**2. Eksempel**

| Proces | Nice | Virtual Runtime |
| ------ | ---- | --------------- |
| A      | 0    | 20 ms           |
| B      | +5   | 15 ms           |
| C      | 0    | 30 ms           |

Hvilken proces vælger CFS?

**Proces B**, fordi den har den laveste Virtual Runtime (15 ms).

Selvom B har en lavere prioritet end A og C, har den stadig den laveste Virtual Runtime.
Når B kører, stiger dens Virtual Runtime hurtigt på grund af dens Nice Number.
På et tidspunkt vil en anden proces have den laveste Virtual Runtime og dermed blive prioriteret.

![[03.2b-cpu-scheduling-1.pdf#page=6]]
![[03.2b-cpu-scheduling-1.pdf#page=7]]
![[02.1-Process-Management.pdf#page=7]]
