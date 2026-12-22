# Thread local and shared variables
## tdlr
**Local variable:**
- Oprettes normalt, hver gang funktionen kaldes.
- Forsvinder, når funktionen afsluttes.
- Tilhører det enkelte funktionskald.

**Thread Local Storage:**
- Oprettes separat for hver thread.
- Bevarer sin værdi mellem funktionskald.
- Eksisterer normalt, indtil threaden afsluttes.

**Keypoints**
- **Local:** Hver thread har sine egne lokale variabler.
- **Shared:** Flere threads arbejder med samme variabel, hvilket kan kræve synkronisering.
- **Global:** En variabel, der kan tilgås fra flere funktioner og threads.
- **TLS:** Hver thread har sin egen permanente kopi af en variabel, som kan genbruges mellem funktionskald.

| Type               | Delt mellem threads? | Levetid                   |
| ------------------ | -------------------- | ------------------------- |
| Local              | Nej, normalt ikke    | Funktionskald             |
| Shared             | Ja                   | Afhænger af deklarationen |
| Global             | Ja, hvis tilgængelig | Hele programmet           |
| Thread Local (TLS) | Nej                  | Threadens leveti          |

## Local Variables
En lokal variabel tilhører den enkelte funktion, der bliver kørt.
Når flere threads kører den samme funktion, har de hver deres lokale variabler.
Disse variabler kan kun ses og ændres af deres egen tråd og derfor undgår for eksempel race conditions. 

## Shared Variables
En shared variable er en variabel, som flere threads har adgang til.
Det betyder, at ændringer foretaget af én thread kan ses af andre threads.

`static std::atomic<int> shared_sum{0};` fra [[Thread-local and shared variables#Eksempel|Eksempel]]
Her betyder:
- `static`: Variablen eksisterer gennem hele programmets levetid, men er kun synlig inden for funktionen.
- `atomic`: Gør det muligt at udføre bestemte operationer på variablen sikkert mellem flere threads.

**Problemet med shared variables:**
To threads forsøger at øge samme variabel:
- Thread 1 læser værdien 5.
- Thread 2 læser også værdien 5.
- Thread 1 lægger 1 til og skriver 6.
- Thread 2 lægger 1 til og skriver 6.
- 
Resultatet bliver 6, selvom det burde være 7.
Dette er en **race condition**.

For at undgå den type problemer kan man bruge:
- `std::atomic`
- `std::mutex`

## Global Variables
En global variabel er defineret uden for funktionerne.
En global variabel kan deles mellem alle threads i programmet, hvis de har adgang til den.

`static std::atomic<int> sum{0};` fra [[Thread-local and shared variables#Eksempel|Eksempel]]

## Thread local storage (TLS)
TLS er en måde at give **hver thread sin egen version af en variabel**, selvom variablen er defineret globalt eller som `static`.

I C++ `thread_local`. Se [[Thread-local and shared variables#Eksempel|TLS Eksempel]]

**Fordele ved TLS:**
- Undgår race conditions på den pågældende variabel.
- Kræver normalt ikke mutex.
- Variablen eksisterer, så længe den pågældende thread lever.
- Velegnet til data, som skal genbruges mellem flere funktionskald i samme thread.

## Eksempel
**THREAD LOCAL & SHARED VARIABLES AND
STORAGE** [[03.2a-Threads-and-Concurrency.pdf#page=15]]
Hvem der kan se variablen.
- Lokale variable ligger på trådens egen stack, så hver tråd har sin egen (`upper` og `local_sum`).
- Globale variable deles af alle tråde (`sum`).
- Statiske lokale variable ser lokale ud, men findes kun i én udgave og deles (`shared_sum`).
- `thread_local` variable giver hver tråd sin egen kopi, som lever lige så længe som tråden.
```cpp
// Thread
void runner(int id, char *param) {
	// Local variables
	int upper = std::atoi(param);
	int local_sum = 0;
	
	// Shared Storage (across threads)
	static std::atomic<int> shared_sum{0};
	for (int i = 1; i <= upper; ++i) {
		local_sum += i; }
	
	// Update shared storage
	shared_sum += local_sum;
	
	// Atomic: sum = shared_sum
	sum.store(shared_sum.load());
}

// Global Variable
static std::atomic<int> sum{0};

int main(int argc, char* argv[]) {
	// Create and run threads
	std::thread t1(runner, argv[1]);
	std::thread t2(runner, argv[2]);
	
	// Wait for threads to finish
	t1.join();
	t2.join();
	
	std::cout << ”res = " << final_sum << "\n";
	return 0;
}

```
**THREAD LOCAL STORAGE (TLS)** [[03.2a-Threads-and-Concurrency.pdf#page=16]]
```cpp
// Thread-local Random number generator setup (expensive and not thread safe)
thread_local std::mt19937 rng(std::random_device{}());

void generate_random(int thread_id) {
	std::uniform_int_distribution<int> dist(1, 100);
	int rand_num = dist(rng); // Generate number
	std::cout << "ID " << thread_id << " NUM: " << rand_num << std::endl;
}

int main() {
	std::vector<std::thread> threads;
	
	for (int i = 0; i < 4; ++i)
		threads.emplace_back(generate_random, i); // A copy of rng is created for each thread
		
	for (auto& t : threads)
		t.join();
	
	return 0;
}

```