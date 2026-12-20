# Bash
Bash - Bourne Again Shell
![[01.2 - Introduction to Operating Systems.pdf#page=19]]
![[01.2 - Introduction to Operating Systems.pdf#page=20]]
![[01.2 - Introduction to Operating Systems.pdf#page=21]]
# File permissions
![[01.2 - Introduction to Operating Systems.pdf#page=22]]
![[01.2 - Introduction to Operating Systems.pdf#page=23]]
![[01.2 - Introduction to Operating Systems.pdf#page=24]]
![[01.2 - Introduction to Operating Systems.pdf#page=25]]
![[01.2 - Introduction to Operating Systems.pdf#page=26]]
![[01.2 - Introduction to Operating Systems.pdf#page=27]]
# Fil struktur:
> [!Alle ting i RPi er filer. Det vil sige skærme, enheder, knapper, LED'er osv]

![[01.2 - Introduction to Operating Systems.pdf#page=5]]
![[01.2 - Introduction to Operating Systems.pdf#page=6]]
![[01.2 - Introduction to Operating Systems.pdf#page=7]]

# Commands
## Sudo, Root and su
![[01.2 - Introduction to Operating Systems.pdf#page=8]]
![[01.2 - Introduction to Operating Systems.pdf#page=9]]

## Basic
| Kommando               | Beskrivelse                                |
| ---------------------- | ------------------------------------------ |
| `startx`               | Starter det grafiske skrivebord (GUI).     |
| `sudo shutdown -h now` | Lukker Raspberry Pi ned.                   |
| `sudo poweroff`        | Slukker Raspberry Pi.                      |
| `sudo reboot`          | Genstarter Raspberry Pi.                   |
| `sudo shutdown -r now` | Genstarter Raspberry Pi med det samme.     |
| `man <kommando>`       | Åbner manualen for en kommando.            |
| `<kommando> --help`    | Viser hjælp og muligheder for en kommando. |
| `sudo raspi-config`    | Åbner Raspberry Pi-konfigurationsmenuen.   |
[[01.2 - Introduction to Operating Systems.pdf#page=10]]

## File commands
| Kommando | Beskrivelse                                                    |
| -------- | -------------------------------------------------------------- |
| `ls`     | Viser filer og mapper i den aktuelle mappe.                    |
| `touch`  | Opretter en tom fil eller opdaterer dens tidsstempel.          |
| `cd`     | Skifter til en anden mappe.                                    |
| `mv`     | Flytter eller omdøber filer og mapper.                         |
| `rm`     | Sletter filer.                                                 |
| `rmdir`  | Sletter en tom mappe.                                          |
| `mkdir`  | Opretter en ny mappe.                                          |
| `pwd`    | Viser stien til den aktuelle mappe.                            |
| `cp`     | Kopierer filer eller mapper.                                   |
| `wget`   | Downloader filer fra internettet.                              |
| `cat`    | Viser hele indholdet af en fil.                                |
| `tail`   | Viser de sidste 10 linjer i en fil.                            |
| `head`   | Viser de første 10 linjer i en fil.                            |
| `more`   | Viser filindhold én skærmside ad gangen.                       |
| `less`   | Viser filindhold med mulighed for at navigere frem og tilbage. |
| `grep`   | Søger efter tekst i filer eller kommandooutput.                |
| `find`   | Søger efter filer og mapper ud fra bestemte kriterier.         |
| `tar`    | Opretter eller udpakker arkivfiler.                            |
| `rsync`  | Kopierer og synkroniserer filer og mapper.                     |
| `lsof`   | Viser åbne filer og de processer, der bruger dem.              |
[[01.2 - Introduction to Operating Systems.pdf#page=11]]
[[01.2 - Introduction to Operating Systems.pdf#page=12]]

## User-related
| Kommando   | Beskrivelse                                            |
| ---------- | ------------------------------------------------------ |
| `chmod`    | Ændrer adgangsrettigheder for filer og mapper.         |
| `chgrp`    | Ændrer gruppen, der ejer en fil eller mappe.           |
| `chown`    | Ændrer ejeren af en fil eller mappe.                   |
| `useradd`  | Opretter en ny bruger.                                 |
| `adduser`  | Opretter en ny bruger via en mere brugervenlig proces. |
| `passwd`   | Ændrer en brugers adgangskode.                         |
| `usermod`  | Ændrer indstillinger for en eksisterende bruger.       |
| `userdel`  | Sletter en bruger.                                     |
| `groupadd` | Opretter en ny brugergruppe.                           |
| `groupmod` | Ændrer en eksisterende brugergruppe.                   |
[[01.2 - Introduction to Operating Systems.pdf#page=13]]

## Network and internet
| Kommando     | Beskrivelse                                                   |
| ------------ | ------------------------------------------------------------- |
| `hostname`   | Viser computerens værtsnavn.                                  |
| `ping`       | Tester forbindelsen til en IP-adresse og måler svartiden.     |
| `traceroute` | Viser netværksruten, som pakker følger til destinationen.     |
| `netstat`    | Viser information om netværksforbindelser.                    |
| `route`      | Viser systemets routing-tabel.                                |
| `host`       | Slår DNS-oplysninger op for et domæne.                        |
| `ifconfig`   | Viser og konfigurerer netværksinterfaces.                     |
| `nslookup`   | Finder DNS-oplysninger om domæner og servere.                 |
| `dig`        | Forespørger DNS-servere om domæneoplysninger.                 |
| `w`          | Viser aktive brugere, deres aktiviteter og systemets oppetid. |
[[01.2 - Introduction to Operating Systems.pdf#page=14]]

## System commands
| Kommando                | Beskrivelse                                                 |
| ----------------------- | ----------------------------------------------------------- |
| `df -h`                 | Viser ledig og brugt diskplads i læsbart format.            |
| `du -h`                 | Viser diskforbrug for filer og mapper.                      |
| `lscpu`                 | Viser information om CPU'en.                                |
| `lsblk`                 | Viser tilsluttede lagerenheder og partitioner.              |
| `lsusb`                 | Viser tilsluttede USB-enheder.                              |
| `lsusb -v`              | Viser detaljerede oplysninger om USB-enheder.               |
| `fdisk -l`              | Viser diskpartitioner.                                      |
| `cat /proc/cpuinfo`     | Viser detaljerede CPU-oplysninger.                          |
| `cat /proc/meminfo`     | Viser information om systemets hukommelse.                  |
| `cat /proc/partitions`  | Viser information om diskpartitioner.                       |
| `cat /proc/version`     | Viser Linux-kernelversion og build-information.             |
| `vcgencmd measure_temp` | Viser CPU-temperaturen på Raspberry Pi.                     |
| `vcgencmd get_mem gpu`  | Viser hukommelse tildelt GPU'en.                            |
| `vcgencmd get_mem arm`  | Viser hukommelse tildelt ARM-processoren.                   |
| `free -h`               | Viser systemets hukommelsesforbrug i læsbart format.        |
| `vmstat`                | Viser statistik over hukommelse, processer og CPU.          |
| `uname -a`              | Viser system- og kernelinformation.                         |
| `ps -A`                 | Viser alle kørende processer.                               |
| `top`                   | Viser aktive processer og deres CPU- og hukommelsesforbrug. |
| `kill`                  | Sender et signal til en proces, typisk for at afslutte den. |
| `uptime`                | Viser, hvor længe systemet har kørt.                        |
[[01.2 - Introduction to Operating Systems.pdf#page=15]]
[[01.2 - Introduction to Operating Systems.pdf#page=16]]