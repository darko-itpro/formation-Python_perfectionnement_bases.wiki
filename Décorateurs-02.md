Soit les fonctions suivantes :
```python
def notice1():
    print("first notice")

def notice2():
    print("second notice")

def notice3():
    print("third notice")

def send_notices():
    pass
```

Recopiez ce code dans un fichier source.

Ces fonctions `noticeX()` sont des fonctions d’envoi de message. 

## Exercice
### Première partie

Nous allons créer un décorateur. Celui-ci décorera les (mais pas forcément toutes) fonctions `noticeX()`.

Lors d’un appel à `send_notices()`, toutes les fonctions décorées devront être exécutées.

Vous aurez certainement besoin d’une liste pour cela…

### Seconde partie
Pour cette partie, vous pouvez soit faire évoluer le code de la partie 1 soit le dupliquer pour l’adapter.

Le décorateur de ces fonction doit pouvoir recevoir un paramètre qui est la priorité représenté par un entier. La fonction `send_notices(priority)`  doit activer toutes les fonction décorées par la priorité indiquée ou supérieure.