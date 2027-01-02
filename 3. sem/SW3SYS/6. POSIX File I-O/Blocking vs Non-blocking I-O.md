# Blocking vs Non-blocking I-O
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=4]]

## Blocking
Blocking er standard for file descriptors. Kalder man read, og der ikke er data, suspenderer kernen processen. Den går fra Running til Waiting og bruger ingen CPU-tid. Når data kommer, bliver den Ready og senere Running igen, og read returnerer. Læser man fra en terminal, returnerer read normalt først, når der trykkes Enter, fordi terminalen samler en hel linje.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=2]]

## Non-Blocking
Non-blocking betyder, at kaldet returnerer med det samme. Er der ingen data, returnerer read -1, og errno sættes til EAGAIN eller EWOULDBLOCK. Det er ikke en rigtig fejl, men betyder "prøv igen senere".

- Blocking: simpel kode og intet CPU-spild, men programmet kan ikke lave andet imens (i den pågældende tråd).
- Non-blocking: programmet kan lave andet imens, men skal selv finde ud af, hvornår der skal prøves igen.
- Prøver man igen i en tæt løkke, får man busy waiting, som bruger CPU uden at udrette noget.
- Typiske anvendelser er servere, event-drevne systemer og real-time applikationer.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=3]]