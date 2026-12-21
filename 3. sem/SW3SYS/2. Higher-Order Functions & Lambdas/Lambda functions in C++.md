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

### Capture clause
Der findes flere måde at bruge variabler uden for en lambda funktion.
- `[]` : Ingen variabler captures.
- `[x]` : Capture `x` **by value** (kopi).
- `[&x]` : Capture `x` **by reference**.
- `[=]` : Capture anvendte lokale variabler by value.
- `[&]` : Capture anvendte lokale variabler by reference.
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=15]]
