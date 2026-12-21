# Lambda
## Defination
En lambda er en anonym funktion, som man kan definere direkte dér, hvor den skal bruges. Det er praktisk til små stykker logik, der kun bruges ét sted, især som argument til en higher-order function.

Grundbegreber:
- Anonym: funktionen behøver ikke et navn.
- First-class: den kan gemmes i en variabel, sendes som argument og returneres.
- Closure: den kan gemme sin kontekst (se [[Closure]]).
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=14]]

## Syntax
En Lambda funktion er bygges sådan op.
```cpp
[capture clause] (parametre) -> returtype { body }
```
**Eksempel**
```cpp
int x = 10;

auto add = [x](int y) -> int {
    return x + y;
};

cout << add(5); // Output: 15
```

| Del            | Eksempel            | Betydning                                                       |
| -------------- | ------------------- | --------------------------------------------------------------- |
| Capture clause | `[x]`               | Giver lambdaen adgang til variablen `x` fra det omgivende scope , kan være tom.|
| Parameter list | `(int y)`           | Modtager parameteren `y`                                       |
| Return type    | `-> int`            | Angiver, at funktionen returnerer en `int`, dette kan også udlades|
| Body           | `{ return x + y; }` | Koden, som funktionen udfører                                   |
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=15]]
### Capture clause
En lambda kan ikke uden videre se de lokale variable omkring sig. Capture clause angiver, hvilke den får med, og hvordan. Globale og static variable kan bruges uden capture.

Værdierne fanges, når lambdaen oprettes, ikke når den kaldes. Ændrer man x efter oprettelsen, ser en **by-value** lambda stadig den gamle værdi.

Der findes flere måde at bruge variabler uden for en lambda funktion.
- `[]` : Ingen variabler captures.
- `[x]` : Capture `x` **by value** (kopi).
- `[&x]` : Capture `x` **by reference**.
- `[=]` : Capture anvendte lokale variabler by value.
- `[&]` : Capture anvendte lokale variabler by reference.
#### Eksempler 
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=17]]
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=18]]
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=19]]
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=20]]
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=21]]
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=22]]

### Parameter
Parametrene fungerer som i almindelige funktioner og er dem, man giver med ved kaldet.
- De kan være typede og have default-værdier.
- De kan være generiske med auto, så compileren genererer en version for hver type, de kaldes med.

Forskellen på capture og parametre er at capture bindes ved oprettelsen, mens parametre gives ved hvert kald.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=23]]

### Higher order functions
Brug i en higher-order function, hvor lambdaen skal matche den forventede signatur/type f.eks. int(int, int) i slidet under.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=24]]