# RPI user-space Gpio access
GPIO tilgås fra user space gennem device-filen `/dev/gpiochip0`. Man åbner den med `open`, anmoder om linjer med `ioctl` og læser derefter værdier eller events.

## Level vs edge trig
- Level: man aflæser pinnens aktuelle tilstand, lav eller høj.
- Edge: man reagerer på skiftet. Lav til høj er rising edge, høj til lav er falling edge.
- Active-low: et tryk forbinder pinnen til ground, så trykket læses som 0.
- Active-high: et tryk forbinder pinnen til forsyningen, så trykket læses som 1.
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=17]]


## GPIO layout
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=16]]