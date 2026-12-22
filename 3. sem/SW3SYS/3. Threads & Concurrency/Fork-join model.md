# Fork join model
## Fork threading
I fork-join opretter main-tråden et antal børnetråde (fork), de arbejder parallelt, og main venter, til de alle er færdige (join). Først derefter fortsætter den. Modellen er synkron, fordi forælderen venter. Her betyder fork at oprette tråde, ikke POSIX fork(), som opretter en ny proces.

I C++ forker du ved at oprette et std::thread-objekt, f.eks `std::thread t(runner, argv[1]);` og joiner med `t.join();`. Se [[Fork-join model#Eksempler|Eksempler]].
![[03.2a-Threads-and-Concurrency.pdf#page=11]]

**Andet trådstyring**
- `detach()` slipper tråden fri, så den kører i baggrunden som en service. Den kan ikke joines bagefter, og den stopper, når processen slutter.
- `joinable()` fortæller, om objektet stadig har en tråd, der kan joines. Den er false efter både detach() og join().
- Et `std::thread`-objekt, der destrueres, mens det er joinable, kalder `std::terminate`. 
- std::thread har ingen cancel. Tråden skal selv tjekke et flag og afslutte (deferred cancellation). 
- Signaler håndteres med `std::signal`.
![[03.2a-Threads-and-Concurrency.pdf#page=14]]

## Implicit Threading
Implicit threading betyder, at man selv beskriver opgaverne, og et bibliotek eller compileren styrer trådene.

- **Thread pool:** et fast antal tråde oprettes på forhånd og genbruges. Det sparer oprettelsestid og begrænser antallet af tråde.
- `std::async:` starter en opgave og giver et `std::future` med resultatet.
- **OpenMP:** compiler-direktiver. Skriver man `#pragma omp parallel for` over en løkke, deles iterationerne mellem trådene, og der er en implicit join til sidst. Det kræver, at iterationerne er uafhængige, og at man kompilerer med `-fopenmp`. Headeren hedder `omp.h`. Se [[Fork-join model#Eksempler|OPENMP eksemple]].
![[03.2a-Threads-and-Concurrency.pdf#page=17]]
## Eksempler 
**Threading example** [[03.2a-Threads-and-Concurrency.pdf#page=12]]
```cpp
#include <iostream>
#include <thread>
#include <cstdlib> // std::atoi
#include <atomic>

// Use atomic to safely share across threads
std::atomic<int> sum{0};

void runner(char *param) {
	int upper = std::atoi(param);
	int local_sum = 0;
	
	for (int i = 1; i <= upper; ++i) {
		local_sum += i;
	}
	sum = local_sum;
}

int main(int argc, char* argv[]) {
	// Fork new thread
	std::thread t(runner, argv[1]);
	
	// Wait for thread to finish (join)
	t.join();
	
	std::cout << "sum = " << sum << "\n";
	return 0;
}
```

**Threading example (lambda)** [[03.2a-Threads-and-Concurrency.pdf#page=13]]
```cpp
#include <iostream>
#include <thread>
#include <cstdlib> // std::atoi
#include <atomic>

// Use atomic to safely share across threads
std::atomic<int> sum{0};

void runner(char *param) {
	int upper = std::atoi(param);
	int local_sum = 0;
	
	for (int i = 1; i <= upper; ++i) {
		local_sum += i;
	}
	sum = local_sum;
}

int main(int argc, char* argv[]) {
	// Fork new thread
	std::thread t(runner, argv[1]);
	
	// Wait for thread to finish (join)
	t.join();
	
	std::cout << "sum = " << sum << "\n";
	return 0;
}
```

**OPENMP  example ** [[03.2a-Threads-and-Concurrency.pdf#page=18]]
```cpp
#include <iostream>
#include <vector>
#include <omp>

int main() {
	const int N = 10;
	std::vector<int> numbers(N);
	std::vector<int> squares(N);
	
	// Initialize the numbers 0 to N-1
	for (int i = 0; i < N; ++i) {
		numbers[i] = i;
	}
	
	// Parallel for loop using OpenMP
	#pragma omp parallel for
	for (int i = 0; i < N; ++i) {
		squares[i] = numbers[i] * numbers[i];
	}
	
	// Print the results
	for (int i = 0; i < N; ++i) {
		std::cout << numbers[i] << "^2 = " <<
		squares[i] << "\n";
	}
	
	return 0;
}
```

## Trådbibliotekker
![[03.2a-Threads-and-Concurrency.pdf#page10]]