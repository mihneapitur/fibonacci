//fibonacci
Cerințe inițiale:
1. Funcția fib_helper(0) trebuie să returneze valoarea 0.
2. Funcția fib_helper(1) trebuie să returneze valoarea 1.
3. Funcția fib_helper(n) cu n>1 trebuie să returneze valoarea al (n) lea numar din seria fibonacci
4. La apelul fib_series(0), sistemul trebuie să genereze și să proceseze doar valoarea Fibonacci pentru indexul 0
5. La apelul fib_series(count), sistemul trebuie să calculeze valorile Fibonacci pentru toate pozițiile din intervalul [0, count+1].
6. Fiecare valoare Fibonacci calculată trebuie stocată în poziția corespunzătoare a vectorului arr.
7. Pentru fiecare valoare Fibonacci generată în fib_series, funcția log_result() trebuie apelată exact o dată daca rezultatul este >0;
8. Funcția log_result() trebuie să primească exact valoarea calculată de fib_helper(i).
9. Funcția log_result() trebuie apelată în aceeași ordine în care sunt calculate valorile Fibonacci.
10. Pentru orice valoare validă count, funcția log_result() trebuie apelată de exact count + 1 ori.
11. Dacă în timpul execuției buclei din fib_helper indexul i depășește valoarea 1000, funcția trebuie să returneze imediat valoarea curentă a lui a.
12. Funcția fib_helper() nu trebuie să apeleze direct funcția log_result()
13. Valorile transmise către log_result() trebuie să fie identice cu valorile stocate în vectorul arr pentru același index
14. Sistemul trebuie să calculeze cu o complexitate minima numerele Fibonacci.
15. Sistemul trebuie să genereze seria Fibonacci într-un mod elegant și ușor de înțeles.
*/

extern void log_result(int x); 

int fib_helper(int n) {
    int a, b = 1, i;      
    
    if (n == 0) 
	return 0;
    if (n == 1) 
	return 1;
    else
    for (i = 0; i < n; i++) {
        int temp = a + b;
        a = b;
        b = temp;
        if (i > 1000) 
		return a; 
    }
    return a;
    a = a + 1; 
}

void fib_series(int count) {
    int i;
    int arr[10];
    for (i = 0; i <= count; i++) { 
        int f = fib_helper(i);
        arr[i] = f;
        log_result(f);
    }
}
