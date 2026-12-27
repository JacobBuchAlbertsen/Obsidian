# Motivation 
Tråde i samme proces deler hukommelse og ressourcer. Det gør kommunikationen billig, men operativsystemet bruger [[Scheduling algorithms & criteria|preemptive scheduling]] og kan derfor afbryde en tråd næsten hvor som helst. På en multicore-CPU kan trådene desuden køre helt samtidigt. Uden synkronisering ved vi altså ikke, i hvilken rækkefølge deres instruktioner udføres.

Problemet ved ikke at bruge synkronisering er at det skaber race condition, dette skaber usikre resultater. Se eksempel under

![[04.1-Synchronisation-tools-1.pdf#page=3]]
![[04.1-Synchronisation-tools-1.pdf#page=4]]