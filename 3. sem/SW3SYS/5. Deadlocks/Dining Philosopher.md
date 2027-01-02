# Dining Philosopher
Fem filosoffer sidder om et bord med én spisepind mellem hver. For at spise skal man bruge begge naboer-pinde. Hver filosof er en tråd, og hver pind er en mutex
![[06.1-Synchronisation-Examples-3.pdf#page=2]]

Naiv løsning: alle låser først højre og så venstre. Hvis alle når at tage højre pind, venter alle på venstre, som naboen holder. Alle fire betingelser er opfyldt, og RAG'en har en cirkel.
![[06.1-Synchronisation-Examples-3.pdf#page=3]]
![[06.1-Synchronisation-Examples-3.pdf#page=4]]
![[06.1-Synchronisation-Examples-3.pdf#page=5]]

Tag altid pinden med lavest nummer først, og slip den, hvis den anden er optaget. Rækkefølgen alene er nok til at forhindre deadlock, fordi filosof 4 så tager C0 før C4, og cirklen brydes.
![[06.1-Synchronisation-Examples-3.pdf#page=6]]

Tag højre med `lock()`, prøv venstre med `try_lock()`, og slip højre, hvis det mislykkes. Det bryder reelt hold and wait, da man ikke bliver ved med at holde én pind, mens man venter på den anden. 
Problemer
- Busy waiting, som spilder CPU-tid.
- Risiko for livelock: alle tager og slipper i takt, så de er aktive, men ingen kommer videre.
- Risiko for starvation: en filosof kan være uheldig hver gang.
![[06.1-Synchronisation-Examples-3.pdf#page=7]]

I stedet for at spinne går filosoffen i dvale med `wait()` og bliver vækket med `notify_one(),` når en pind frigives. En fælles table_mtx beskytter selve forsøget på at tage pindene.
![[06.1-Synchronisation-Examples-3.pdf#page=16]]