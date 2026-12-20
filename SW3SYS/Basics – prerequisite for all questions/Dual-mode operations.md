# Dual Mode operations
Dual mode operations er et sikkerheds system der bygget ind i et operativsystem, som deler udførelsen af kode op i to niveauer med forskellige rettigheder, *Userspace* og *Kernalspace*. Formålet er sikre at userspacet ikke kan tilgå kritiske systemer og filer direkte. 

Der findes en gruppe *privileged instructions*, som kun kan blive udført af *kernalspace*. Eksempler på dette er intruktioner til I/O, ændringer i base- og limit registrene, der afgrænser et programs hukommelse, at slå interrups til og fra der afgrænser programet hukommelse, sætte timeren. Hvis et brugerprogram prøver på dette eller forsøger at tilgå hukommelse udefor sit område, opdagere hardwaren det og udlæser en trap. En trap er en software interrupt der kaster CPU'en ind i kernal mode og lader OS'et overtage.
![[01.1b-SW3SYS-Introduction-to-Computing-Systems-3.pdf#page=11]]

Hvordan tilgår et bruger program så en LED f.eks.?
Hvis vi kigger i slidet under ser vi strukturen. Dette sker via *System calls*, det er "porten" imellem de to niveauer. 
Dette sker i tre trin.
1. Userspace kalder et system call,
2. En trap som skifter CPU'en over til kernalspace,
3. Kernen udfærere kaldet og vendter tilbage til userspace med resultatet.
Dette kan ses i slidet under.
![[12.1-Linux-Device-Drivers.pdf#page=4]]

Derfor er POSIX funktioner også dyrere end almindinlige funktioner fordi de indeholder skift mellem de to spaces.

> [!Multimode er samme princip som Dual-mode, her har systemet bare flere niveauer end 2 niveauer]