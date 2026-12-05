# Exercici: Potència ràpida (RecursiveTask)

Imaginem que no tenim cap mètode ni operació per calcular la potència d'un
nombre (`a` elevat a `n`) i en volem implementar una solució. Hem triat dos
algoritmes que ens resolen aquesta tasca però la seva eficiència depèn de la
grandària de l'exponent, així que cal que, mitjançant una classe estesa de
`RecursiveTask`, implementis aquesta solució posant un llindar per a la
solució recursiva la següent condició.

**LLINDAR:** Si l'exponent (`n`) és més gran que `1000` usar mètode_recursiu
SINO usar mètode_iteratiu.

## Fórmula (mètode recursiu tradicional)

```
pot(a, n) = 1                     si n == 0
pot(a, n) = a * pot(a, n-1)       si n > 0
```

Aquesta seria la implementació recursiva "tradicional" (sense fork/join),
tal com es faria amb una funció recursiva normal:

```java
public static long potTradicional(long a, int n) {
    if (n == 0) return 1;
    return a * potTradicional(a, n - 1);
}
```

## Mètode iteratiu (amb bucle)

Aquesta seria la implementació iterativa equivalent, fent servir un bucle
en lloc de recursivitat:

```java
public static long potIterativa(long a, int n) {
    long resultat = 1;
    for (int i = 0; i < n; i++) {
        resultat *= a;
    }
    return resultat;
}
```
