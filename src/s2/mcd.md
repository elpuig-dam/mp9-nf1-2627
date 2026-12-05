# Exercici: Càlcul del MCD amb `RecursiveTask`

## Enunciat

El **Màxim Comú Divisor (MCD)** de dos nombres enters `a` i `b` es pot calcular
mitjançant l'**algorisme d'Euclides**, que es defineix de forma recursiva amb
la següent fórmula:

```
mcd(a, b) = a                  si b == 0
mcd(a, b) = mcd(b, a % b)      si b != 0
```

És a dir, el MCD de `a` i `b` és igual al MCD de `b` i el residu de dividir
`a` entre `b`. El procés s'atura quan `b` val `0`, moment en què el resultat
és el valor de `a`.

Es demana implementar una classe `MCD` que estengui `RecursiveTask<Integer>`
i que calculi el MCD de dos nombres fent ús del framework **Fork/Join** de
Java, seguint l'estructura treballada a classe (com als exemples `Maxim`,
`FactorialTask` o `FibonacciTask`):

1. La classe ha de tenir dos atributs `a` i `b` (els dos nombres dels quals
   es vol calcular el MCD) i un constructor que els inicialitzi.
2. Cal definir un **llindar (`LLINDAR`)**. Si `a` i `b` són **ambdós menors
   que `10`**, el problema es considera prou petit i s'ha de resoldre de
   manera **iterativa/seqüencial** (mètode `mcdSeq()`), sense crear noves
   tasques.
3. Si algun dels dos valors és igual o superior al llindar, el problema s'ha
   de resoldre de manera **recursiva** (mètode `mcdRec()`), aplicant la
   fórmula de l'algorisme d'Euclides: cal crear una nova tasca `MCD` amb els
   valors `(b, a % b)`, llençar-la amb `fork()` i recollir el resultat amb
   `join()`.

## Llindar a utilitzar

```java
private final int LLINDAR = 10;
```
