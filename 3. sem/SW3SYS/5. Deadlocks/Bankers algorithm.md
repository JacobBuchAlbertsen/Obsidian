# Bankers algorithm
Claus forklaring:

**Banker's Algorithm ** er en algoritme, der bruges i operativsystemer til at **undgå deadlocks**.

Ideen er, at operativsystemet kun giver en proces adgang til ressourcer, hvis det kan garantere, at systemet stadig er i en _safe state_.

### Hvordan fungerer den?

Forestil 3 processer, som alle har brug for ressourcer.

Banker's Algorithm holder styr på:

| Begreb         | Betydning                                                  |
| -------------- | ---------------------------------------------------------- |
| **Available**  | Hvor mange ressourcer der er ledige.                       |
| **Max**        | Det maksimale antal ressourcer, en proces kan få brug for. |
| **Allocation** | Hvor mange ressourcer processen allerede har.              |
| **Need**       | Hvor mange ekstra ressourcer processen kan få brug for.    |

$$
\boxed{Need = Max - Allocation}
$$

### Eksempel

Vi har 10 ressourcer i alt.

| Proces | Max | Allocation | Need |
| ------ | --- | ---------- | ---- |
| P1     | 7   | 3          | 4    |
| P2     | 5   | 2          | 3    |
| P3     | 6   | 3          | 3    |

Der er allerede fordelt:

$$
3+2+3=8
$$

Derfor har vi:

$$
Available=10-8=2
$$

**Problemet:** Ingen af processerne kan garanteres at kunne afslutte, fordi alle potentielt mangler mindst 3 ressourcer, men vi kun har 2 ledige.

Systemet er derfor i en **unsafe state**.

Det betyder ikke nødvendigvis, at der allerede er deadlock, men at deadlock kan opstå.

### Hvad er en Safe State?

En _safe state_ betyder, at der findes mindst én rækkefølge, hvor alle processer kan afslutte.

**Eksempel:

| Proces | Max | Allocation | Need |
| ------ | --- | ---------- | ---- |
| P1     | 7   | 3          | 4    |
| P2     | 5   | 3          | 2    |
| P3     | 6   | 3          | 3    |

Der er **10 ressourcer i alt**, og 9 er allerede fordelt.

$$
Available = 10-(3+3+3)=1
$$

**P2 mangler 2 ressourcer, men der er kun 1 ledig.**

Derfor kan P2 ikke få alle de ressourcer, den potentielt mangler, og vi kan ikke garantere, at den kan afslutte.

Det samme gælder P1 og P3.

### Hvordan gør vi eksemplet safe?

Lad os i stedet ændre P2's Max fra 5 til 4:

| Proces | Max | Allocation | Need |
| ------ | --- | ---------- | ---- |
| P1     | 7   | 3          | 4    |
| P2     | 4   | 3          | 1    |
| P3     | 6   | 3          | 3    |

Nu har vi stadig **1 ledig ressource**.

1. **P2** mangler kun 1 ressource, så den kan afslutte og frigive sine ressourcer.
2. Vi har nu 4 ledige ressourcer (den oprindelige 1 + P2's 3).
3. **P1** kan afslutte og frigive sine 3 ressourcer.
4. **P3** kan derefter afslutte.

### 4. Hvordan undgår algoritmen deadlock?

Når en proces beder om flere ressourcer:

1. Operativsystemet kontrollerer, om ressourcerne er tilgængelige.
2. Det simulerer, at processen får ressourcerne.
3. Det undersøger, om systemet stadig er i en safe state.
4. Hvis ja, godkendes anmodningen.
5. Hvis nej, må processen vente.