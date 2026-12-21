# Function pointers and C++ function objects
Slide [[03.1-SW3SYS-Higher-Order-Programming-1.pdf]]
## Definition 
For at kunne sende en funktion videre som argument skal man kunne referere til den. En pointer er en variabel, der indeholder en adresse. En data pointer peger på data, mens en function pointer peger på den adresse i hukommelsen, hvor funktionens maskinkode starter.
[[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=8]]

### Data pointer
- ptr = &arr[0] peger på første element.
- ptr++ flytter pointeren ét element frem, ikke én byte. For en int på 4 bytes går adressen fra 0x80000000 til 0x80000004, og *ptr giver 20.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=9]]

### Funktion pointer
`int (*ptr)(int) = &square`
Læses: ptr er en pointer til en funktion, der tager en int og returnerer en int. Kaldet ptr(10) giver 100.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=10]]

### Funktion pointers as parameters
Funktioner som parametre kan skrives på to måder. Som ses i slidet under: 

Forskellen i de to metoder:
- En function (C) pointer er simpel og billig, men kan kun pege på en funktion (eller en lambda uden captures). Den kan ikke bære data med sig.
- std::function (`function<int(int, int)> the_func` C++) kan indeholde almindelige funktioner, function objects og lambdaer med captures. Prisen er et lille overhead ved kaldet og eventuelt en heap-allokering, kan tage data med sig.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=11]]

### Funktion objects
Function objects (funktorer) er objekter, der kan kaldes som funktioner, fordi klassen overloader operator().

**Eksempel**
I eksemplet under ses klassen *Multiply*. Her overloades operatoren (). Se også eksempel fra slidet under. 
```cpp
class Multiply {

public:

    int operator()(int a, int b) {

        return a * b;

    }

};

int main() {

    Multiply multiply; // Opretter et objekt

    cout << multiply(5, 3) << endl; // Output: 15

    return 0;

}
```
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=12]]
**Const:** en funktion, der sendes ind, bør normalt ikke kunne ændres, så parameteren gøres const.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=13]]