# Recursion in Java — Complete Chapter Project

## Waxa ku jira
Mashruucan wuxuu daboolayaa tusaalooyinka iyo fikradaha Chapter 5:
1. Sum of natural numbers (`sum(n) = n + sum(n-1)`)
2. Factorial
3. Power of a number
4. Sum of array elements using linear recursion
5. Recursive execution: calling phase, returning phase, call stack
6. Direct recursion: countdown
7. Indirect recursion: methodA() and methodB()
8. Linear recursion
9. Binary recursion: Fibonacci
10. Multiple recursion: Tribonacci
11. Memoization: optimized Fibonacci
12. Recursion versus iteration
13. Common errors and debugging
14. Steps for designing a recursive solution
15. Run All Examples

## Sida loo ordo
### Habka 1: Terminal / CMD
1. Ku rakib JDK (Java Development Kit).
2. Fur folder-ka project-ka.
3. Fur CMD gudaha folder-ka `src`.
4. Compile:
   `javac Main.java`
5. Run:
   `java Main`

### Habka 2: IntelliJ IDEA / Eclipse / NetBeans
1. Samee ama fur Java project.
2. Geli `src/Main.java`.
3. Run file-ka `Main.java`.

## Tusaalooyin natiijooyin la filayo
- `sumNatural(4)` = 10
- `factorial(5)` = 120
- `power(2, 4)` = 16
- `sumArray({2,4,6,8}, 0)` = 20
- `fibonacci(6)` = 8
- `tribonacci(6)` = 7 (T0=0, T1=0, T2=1)
- `iterativeSum(5)` = 15

## Xusuusin
- Factorial waxaa loo xaddiday 0–20 si looga fogaado `long` overflow.
- Standard recursive Fibonacci iyo Tribonacci waa kuwo si ula kac ah u muujiya binary/multiple recursion; input-yada waa la xaddiday si aysan u noqon kuwo aad u gaabis ah.
- Memoized Fibonacci wuxuu kaydiyaa natiijooyinkii hore, sidaas darteed wuu ka waxtar badan yahay standard recursion.
- Tribonacci starting values waxaa mashruucan loogu qeexay T(0)=0, T(1)=0, T(2)=1.
