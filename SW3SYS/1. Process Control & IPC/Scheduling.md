# Scheduling
Idéen er at holde CPU'en optaget. Når en proces venter på I/O, vælger CPU-scheduleren en ny proces fra ready-køen CPU-I/O burst cycle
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
### vruntime


![[03.2b-cpu-scheduling-1.pdf#page=6]]
![[03.2b-cpu-scheduling-1.pdf#page=7]]
![[02.1-Process-Management.pdf#page=7]]
