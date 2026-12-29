# Resource Allocation Graph (RAG)
En RAG er en orienteret graf, der viser, hvem der holder hvad, og hvem der venter på hvad.
- Tråde er den ene type knuder (cirkler), ressourcer den anden (firkanter).
- Prikkerne i en ressource er dens instanser.
- Request edge går fra tråd til ressource: tråden venter på den.
- Assignment edge går fra ressource til tråd: ressourcen er tildelt tråden.
![[05.1-deadlocks-3.pdf#page=7]]
- Ingen cirkel betyder ingen deadlock.
- Cirkel, hvor hver ressource har én instans, betyder deadlock.
- Cirkel med flere instanser betyder, at der måske er deadlock.
![[05.1-deadlocks-3.pdf#page=8]]
**DEADLOCK**
ingen af trådene i cirklerne blive færdige, så ingen instans bliver frigivet.
![[05.1-deadlocks-3.pdf#page=9]]
**Ingen DEADLOCK**
Her er der en cirkel, men en tråd uden for den holder en instans af en af ressourcerne, og den venter ikke på noget. Når den bliver færdig og frigiver, kan en ventende tråd få instansen, og cirklen brydes.
![[05.1-deadlocks-3.pdf#page=10]]