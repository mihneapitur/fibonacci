# fibonacci
Aplicația calculează numere Fibonacci și poate genera o serie de valori folosind funcțiile `fib_helper` și `fib_series`. Valorile calculate sunt transmise funcției `log_result`.

Proiectul include teste automate GoogleTest pentru verificarea rezultatelor, a limitelor de intrare și a apelurilor funcției de logare. La ultima rulare raportată, toate cele 33 de teste au trecut.
#include <stdio.h>
#include <stdint.h>
#define FIB_ITER_LIMIT 1000U   
#define ARR_SIZE       10U
extern void log_result(int x);
static uint32_t fib_helper(uint32_t n)
{
    uint32_t result = 0U;
    if (n == 1U)
    {
        result = 1U;
    }
    else if (n > 1U)
    {
        uint32_t a = 0U;
        uint32_t b = 1U;
        uint32_t i;

        for (i = 0U; (i < n) && (i <= FIB_ITER_LIMIT); ++i)
        {
            const uint32_t temp = a + b;
            a = b;
            b = temp;
        }
        result = a;
    }
    else
    {
        /* n == 0U: result ramane 0U */
    }

    return result;
}

void fib_series(uint32_t count)
{
    uint32_t arr[ARR_SIZE] = { 0U };
    uint32_t i;

    if (count < ARR_SIZE)
    {
        for (i = 0U; i <= count; ++i)
        {
            const uint32_t f = fib_helper(i);
            arr[i] = f;
            log_result((int)f);
        }
    }
}
void log_result(int x)
{
    printf("%d\n", x);
}
