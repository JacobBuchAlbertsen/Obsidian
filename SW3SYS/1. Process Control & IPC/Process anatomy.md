# Process anatomy
Et Program er en fil med instruktioner. En process er et program der er i udførelse.
For et program kan udføres skal det bruge en processor og en hukommelse, det vil sige en cpu med program counterer og registre samt interrupts. Program counteren peger på den næste instruktion, og registrene holder de værdier processen regner på lige nu. En proces er også en instans af et program, som udføres af en/flere tråde.

I slidet under ses hvilket skridt et program går igennem når det udføres. Modellen er en typsik 5 trins CPU pipeline. Trinene er beskrevet i tabellen under.

| Trin    | Navn               | Funktion                                                               |
| ------- | ------------------ | ---------------------------------------------------------------------- |
| **IF**  | Instruction Fetch  | Henter den næste instruktion fra hukommelsen.                          |
| **ID**  | Instruction Decode | Afkoder instruktionen og læser de nødvendige registre.                 |
| **EX**  | Execute            | Udfører beregninger med ALU'en, eksempelvis addition.                  |
| **MEM** | Memory Access      | Læser eller skriver data i hukommelsen, hvis instruktionen kræver det. |
| **WB**  | Write Back         | Skriver resultatet tilbage til et register, hvis nødvendigt.           |
![[02.1-Process-Management.pdf#page=3]]

## Memory fordeling

I slidet under ses hvordan den gældende process' hukommelse er fordelt.

| Område                       | Funktion                                                                           | Eksempel                           |
| ---------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------- |
| **Text**                     | Indeholder programmets maskininstruktioner.                                        | `main()`                           |
| **Initialized Data**         | Globale og statiske variabler, som har en startværdi forskellig fra 0.             | `int y = 15;`                      |
| **Uninitialized Data (BSS)** | Globale og statiske variabler uden eksplicit startværdi eller initialiseret til 0. | `int x;`                           |
| **Heap**                     | Hukommelse, der allokeres dynamisk under programmets udførelse.                    | `malloc()`                         |
| **Stack**                    | Indeholder typisk lokale variabler, funktionsparametre og returadresser.           | `int i;`                           |
| **argc, argv**               | Argumenter, der gives til programmet ved opstart.                                  | `int main(int argc, char *argv[])` |
![[02.1-Process-Management.pdf#page=4]]

### Stack & heap
**Stack:**
- Bruges typisk til lokale variabler.
- Håndteres automatisk.
- Hukommelsen frigives automatisk, når funktionen afsluttes.
- Vokser typisk mod lavere hukommelsesadresser.

**Heap:**
- Bruges til dynamisk hukommelsesallokering.
- Hukommelse kan reserveres med `malloc()`.
- Hukommelsen skal frigives manuelt med `free()`.
- Vokser typisk mod højere hukommelsesadresser.

### 3. Eksempel fra slide

Der tages udgangspunkt i denne del af koden:
```cpp
int *values;
int i;
 
values = (int *)malloc(sizeof(int) * 5);
```
**Trin 1:**
```cpp
int *values;
```

Der oprettes en lokal pointer `values` på **Stack**.
Pointeren kan indeholde adressen på en integer.

**Trin 2:**
```cpp
values = (int *)malloc(sizeof(int) * 5);
```
Her reserveres hukommelse på **Heap** til fem integers.

Hvis en integer fylder 4 bytes, reserveres:

$$5*4=20\text{ bytes}$$

`malloc()` returnerer adressen til det reserverede hukommelsesområde.
Denne adresse gemmes i pointeren `values` på Stack.
Det betyder:
- **Stack:** Indeholder pointeren `values`.
- **Heap:** Indeholder plads til de fem integers.

## Process control block (PCB)
En PCB er en datastruktur som OS opretter for alle processor. Den indeholder alle de informationer OS skal bruger for at administrerer den gældende process. 

| Information              | Forklaring                                                              |
| ------------------------ | ----------------------------------------------------------------------- |
| **Process State**        | Processens aktuelle tilstand, eksempelvis Running, Ready eller Waiting. |
| **Process Number (PID)** | Et unikt ID, som identificerer processen.                               |
| **Program Counter (PC)** | Adressen på den næste instruktion, processen skal udføre.               |
| **Registers**            | Gemte værdier fra CPU'ens registre.                                     |
| **Memory Limits**        | Information om processens hukommelsesområder og begrænsninger.          |
| **List of Open Files**   | Information om de filer, processen har åbnet.                           |
PCB'en gør det muligt for operativsystemet at stoppe en proces og senere fortsætte den.
![[02.1-Process-Management.pdf#page=6]]

### Queue
For mere info omkring states se [[Process state]]. 
#### Ready Queue
En **Ready Queue** indeholder processer, der er klar til at blive udført, men venter på CPU-tid.

Eksempel:
- Proces P1 er klar til at køre.
- Proces P2 er klar til at køre.
- Proces P3 er klar til at køre.

Operativsystemets **scheduler** bestemmer, hvilken proces der skal have CPU'en.

Når en proces får CPU-tid, skifter den fra:

**Ready til Running** 
#### Wait Queue
En **Wait Queue** indeholder processer, der venter på en bestemt hændelse, før de kan fortsætte.

Det kan eksempelvis være:

- At data bliver læst fra en disk.
- At der modtages data fra netværket.
- At en bestemt ressource bliver tilgængelig.

En proces, der venter på I/O, kan skifte fra:

**Running til Waiting**

Når hændelsen er afsluttet, skifter processen typisk fra:

**Waiting til Ready**

Den kan derefter igen blive valgt af scheduleren.
![[02.1-Process-Management.pdf#page=7]]
### Context switching 
Context switching er når CPU'en skifter fra en process til en anden.

Eksempel:
1. Proces P1 kører på CPU'en.
2. Operativsystemet afbryder P1.
3. CPU'ens relevante registerværdier og Program Counter gemmes i P1's PCB.
4. Operativsystemet indlæser den gemte tilstand fra P2's PCB.
5. CPU'en fortsætter udførelsen af P2.

På denne måde kan flere processer dele den samme CPU.

![[02.1-Process-Management.pdf#page=8]]