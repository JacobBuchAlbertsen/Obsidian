# Higher-order funktions
Slide [[03.1-SW3SYS-Higher-Order-Programming-1.pdf]]
## Definition 
### Første orden funktion
En første orden funktion arbejder kun med data. 

**Eksempel fra slide**
- for all x, if x is a man, then x is mortal

Førsteorden: square tager kun data (et heltal) og returnerer data.
```cpp
//First order: takes only data
int square(int x) { return x * x; }
```

### Higher order funktion
En higher order funktion arbejder med både data og andre funktioner som input. 

En higher-order funktion er altså en funktion, der tager en funktion som argument, returnerer en funktion, eller begge dele.

Som ses i diagrammet under tager en higher order funktion også en funktion med. Denne illustration tager udgangspunk i eksemplerne for førsteordens og andenordens. 
![[03.1-SW3SYS-Higher-Order-Programming-1.pdf#page=7]]

**Eksempel fra slide**
- For all predicates P, if P holds for all mortals, then P holds for Socrates

Andenorden: map tager funktionen square og en vektor af tal, og anvender funktionen på hvert element.
```cpp
//Second order: takes function as well
vector<int> map(function<int(int)> the_func,vector<int>& numbers)
{ 
	vector<int> sq_numbers;
	
	for (int number : numbers)
		sq_numbers.push_back(the_func(number));
		
	return sq_numbers;
}

void second_order_example() {
	vector<int> numbers = {1, 2, 3, 4, 5};
	vector<int> squared_numbers;
	squared_numbers = map(square, numbers);
	for (int squared_number : squared_numbers)
		cout << "squared: " << squared_number << endl;  
}
```

Tredjeorden: metaApply tager map (som selv tager en funktion) samt square og tallene, og kalder map med dem.
```cpp
// Third-order: Takes function that itself takes a function
std::vector<int>
			metaApply(std::function<std::vector<int>(std::function<int(int)>,                  std::vector<int>&)> secondOrderFunc,
			std::function<int(int)> firstOrderFunc,
			std::vector<int>& numbers) {
	return secondOrderFunc(firstOrderFunc, numbers);
}

void third_order_example() {
	vector<int> numbers = {1, 2, 3, 4, 5};
	vector<int> squared_numbers;
	squared_numbers = metaApply(map, square, numbers);
	for (int squared_number : squared_numbers)
		cout << "squared: " << squared_number << endl;  
}
```

```cpp
// Første orden
int add(int a, int b) {
    return a + b;
}

// Anden orden
int calculate(function<int(int, int)> operation) {
    return operation(5, 3);
}

// Tredje orden
int execute(function<int(function<int(int, int)>)> func) {
    return func(add);
}
```