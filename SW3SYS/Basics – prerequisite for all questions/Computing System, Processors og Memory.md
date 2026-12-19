Kilder:  [[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf | 01.1b]]

# Computing systems og OS
Rollen af en OS er at være mellemlaget, der administrere processortid, hukommelse og I/O. Som ses på slidet nedenunder finder man OS'et mellem applications laget og hardware laget. Applikationer går altså igennem OS'et, Se [[Dual-mode operations]]
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=2]]
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=3]]

# Von Neumann-arkitektur 
Von Nuemann arkitekturen beskriver hvordan en computer er opbygget og hvordan dens CPU, hukommelse og I/O arbejder sammen. Se modellen under.

Det essentielle i denne  arkitektur er at program instruktioner og data ligger i den samme memory. 

Et kendt problem i denne struktur er at CPU'en er hurtigere end memoryen. Så derfor bruges et hierarchy se [[#Memory]]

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

# Memory

![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=5]]
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=6]]