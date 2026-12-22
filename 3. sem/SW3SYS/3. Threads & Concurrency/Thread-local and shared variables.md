# Thread local and shared variables
Hvem der kan se variablen.
- Lokale variable ligger på trådens egen stack, så hver tråd har sin egen (`upper` og `local_sum`).
- Globale variable deles af alle tråde (`sum`).
- Statiske lokale variable ser lokale ud, men findes kun i én udgave og deles (`shared_sum`).
- `thread_local` variable giver hver tråd sin egen kopi, som lever lige så længe som tråden.

## Eksempel
**THREAD LOCAL & SHARED VARIABLES AND
STORAGE** [[03.2a-Threads-and-Concurrency.pdf#page=15]]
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