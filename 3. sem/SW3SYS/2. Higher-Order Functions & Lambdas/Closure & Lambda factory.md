# Closure
En [[Lambda functions in C++ Capture, Parameters, Body | Lambda funktion]] er det, man skriver i koden. En closure er det objekt, der opstår ved kørsel, som indeholder både funktionen og de fangede variable. Closuren "husker" altså det miljø, den blev skabt i, også efter at scopet er forsvundet.

```cpp
auto make_adder = [] (int x) { return [=] (int y) { return x + y; }; };

auto add5 = make_adder(5);

std::cout << add5(3);
```
Forløbet:
- `make_adder(5)` kaldes, og `x = 5`.
- Den returnerer en ny lambda, som har kopieret `x`.
- `make_adder` er nu færdig, og dens lokale x findes ikke længere.
- `add5(3)` giver alligevel 8, fordi closuren har sin egen kopi.

`make_adder` er i sig selv en higher-order function, fordi den returnerer en funktion.

Faldgruben: havde man fanget x by reference med [&], ville closuren pege på en variabel, der ikke længere findes. Det er en dangling reference og giver undefined behaviour. Når en closure skal leve længere end sit scope, bør man fange by value. Se [[Lambda functions in C++ Capture, Parameters, Body#Capture clause|Capture clause]].
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=25]]

# Lambda factory
En Lambda Factory er en funktion, der opretter og returnerer en lambda-funktion.
Det betyder, at vi kan lave en funktion, som producerer andre funktioner.

### Forskellen

- **Lambda:** En anonym funktion
- **Lambda Factory:** En funktion, der opretter og returnerer lambdaer.

**Vigtigt:** Når en lambda returneres fra en factory, bør lokale variabler normalt captures **by value `[x]`** frem for **by reference `[&x]`**, da de lokale variabler ophører med at eksistere, når factory-funktionen afsluttes.

### Eksempel
```cpp
auto makeMultiplier(int x) {
    return [x](int y) {
        return x * y;
    };
}

int main() {
    auto doubleNumber = makeMultiplier(2);
    auto tripleNumber = makeMultiplier(3);

    cout << doubleNumber(5) << endl; // 10
    cout << tripleNumber(5) << endl; // 15
}
```
### Trinvis forklaring

1. `makeMultiplier(2)` kaldes med `x = 2`.
2. Funktionen opretter en lambda, der gemmer en kopi af `x` gennem `[x]`.
3. Lambdaen returneres og gemmes i `doubleNumber`.
4. Når `doubleNumber(5)` kaldes, beregnes `2 * 5 = 10`.

Det smarte er, at lambdaen **husker værdien af `x`**, selv efter `makeMultiplier()` er afsluttet.

**Eksempel fra slides**
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=25]]