# RPI user-space Gpio access
GPIO tilgås fra user space gennem device-filen `/dev/gpiochip0`. Man åbner den med `open`, anmoder om linjer med `ioctl` og læser derefter værdier eller events.

## Level vs edge trig

![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=17]]
## GPIO layout
![[06.2 - POSIX IO - blocking and non-blocking IO.pdf#page=16]]