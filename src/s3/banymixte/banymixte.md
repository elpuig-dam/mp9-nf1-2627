# Exercici: El bany mixt

## Enunciat

En un local hi ha un **bany mixt** amb un aforament màxim de persones que hi
poden entrar alhora. El bany el poden fer servir tant **homes** com
**dones**, però per una qüestió d'intimitat no es permet que hi hagi homes i
dones dins el bany al mateix temps: mentre hi hagi alguna dona dins, només
poden entrar més dones (fins arribar al màxim), i mentre hi hagi algun home
dins, només poden entrar més homes (fins arribar al màxim). Si el bany està
buit, pot entrar-hi indistintament un home o una dona, i a partir d'aquell
moment el bany queda "reservat" per a aquell gènere fins que es buidi de
nou.

Cada persona es comporta de manera repetitiva i independent (simular-ho amb
un `Thread`): vol entrar al bany, hi entra, l'utilitza durant una estona,
en surt i treballa (o fa altres coses) durant una altra estona, per tornar
a repetir el cicle indefinidament.

Es demana implementar aquesta simulació seguint l'estructura de **monitor**
vista a classe:

* Una classe `Bany` que actuarà com a **monitor**, és a dir, com a recurs
  compartit que controla l'accés de les persones. Ha d'oferir (com a mínim)
  els mètodes `entrar(genere)` i `sortir()`, implementats amb
  `synchronized`, `wait()` i `notifyAll()`. El bany ha de recordar quantes
  persones hi ha dins, quin gènere les ocupa (o si està lliure) i si ha
  arribat a l'aforament màxim.
* Una classe `Persona` que estengui `Thread` i que representi cada persona
  (home o dona). Dins el seu mètode `run()`, en un bucle infinit, ha de:
  demanar entrar al bany indicant el seu gènere, utilitzar-lo durant un
  temps aleatori, sortir-ne i, finalment, esperar un altre temps aleatori
  (treballant) abans de tornar a voler entrar-hi.
* Una classe amb el mètode `main` que creï un únic objecte `Bany` (amb un
  aforament màxim indicat) i diversos objectes `Persona`, tant homes com
  dones, que comparteixin aquest bany, i els posi en marxa.

## Requisits a complir

La solució ha de garantir:

1. **Exclusió per gènere**: mai poden coincidir dins el bany un home i una
   dona alhora; un cop el bany queda ocupat per un gènere, només persones
   d'aquest mateix gènere hi poden entrar fins que es buidi del tot.
2. **Aforament màxim**: mai pot haver-hi dins el bany més persones que
   l'aforament màxim establert, encara que siguin del mateix gènere.
3. **No interbloqueig (deadlock)**: el sistema no es pot quedar mai
   bloquejat de manera que cap persona pugui avançar.
4. **No inanició (starvation)**: cap persona (ni cap gènere) pot quedar-se
   esperant indefinidament per entrar al bany mentre l'altre gènere
   l'ocupa contínuament; a la llarga, tant els homes com les dones han de
   poder entrar-hi.

## Pistes

* Fixeu-vos en com es gestiona alhora l'estat del bany (lliure, ocupat per
  homes, ocupat per dones o ple) i el nombre de persones que hi ha dins en
  cada instant; cal combinar totes dues coses en la condició d'espera.
* Per mostrar que l'exercici funciona correctament, cal imprimir per
  pantalla, com a mínim, quan cada persona entra al bany (indicant el seu
  gènere i quantes persones hi ha en total) i quan en surt.
