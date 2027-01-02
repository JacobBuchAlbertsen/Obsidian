# RPI user-space Gpio access
GPIO tilgås fra user space gennem device-filen `/dev/gpiochip0`. Man åbner den med `open`, anmoder om linjer med `ioctl` og læser derefter værdier eller events.

## Level vs edge trig
- Level: man aflæser pinnens aktuelle tilstand, lav eller høj.
- Edge: man reagerer på skiftet. Lav til høj er rising edge, høj til lav er falling edge.
- Active-low: et tryk forbinder pinnen til ground, så trykket læses som 0.
- Active-high: et tryk forbinder pinnen til forsyningen, så trykket læses som 1.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=17]]

### Level trigger
- open på /dev/gpiochip0.
- Udfyld en gpiohandle_request: hvilke linjer, input eller output, antal og et navn.
- ioctl med GPIO_GET_LINEHANDLE_IOCTL giver en ny file descriptor i request.fd.
- ioctl med GPIOHANDLE_GET_LINE_VALUES_IOCTL på den descriptor fylder data.values med 0 eller 1.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=18]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=19]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=20]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=21]]

### Egde trigger
- Udfyld en gpioevent_request for hver linje med GPIOHANDLE_REQUEST_INPUT og fx GPIOEVENT_REQUEST_BOTH_EDGES.
- ioctl med GPIO_GET_LINEEVENT_IOCTL giver en event-descriptor.
- read på den blokerer, til der kommer en edge, og fylder en gpioevent_data med id (rising eller falling) og et timestamp i nanosekunder.

Ulempen ved flere knapper: Man læser én linje ad gangen. Venter programmet i read på knap 1, opdages et tryk på knap 2 ikke, før knap 1 har givet et event.

Løsningen er at lægge alle event-descriptors i et array af pollfd med events sat til POLLIN. poll fortæller, hvilke linjer der har et event, og kun dem kalder man read på. Se [[Non-blocking I-O with poll()]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=22]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=23]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=24]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=25]]
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=26]]

## GPIO layout
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=16]]