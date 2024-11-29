Soit les fonctions suivantes :
```python
def notify1():
    print("notification from first")

def notify2():
    print("notification from second")

def notify3():
    print("notification from third")

def send_notifications():
    pass
```

Recopiez ce code dans un fichier source.

Ces fonctions `notifyX()` sont des fonctions d’envoi de message. 

## Exercice
### Première partie

Nous allons créer un décorateur. Celui-ci décorera les (mais pas forcément toutes) fonctions `notifyX()`.

Lors d’un appel à `send_notifications()`, toutes les fonctions décorées devront être exécutées.

Vous aurez certainement besoin d’une liste pour cela…

### Seconde partie
Pour cette partie, vous pouvez soit faire évoluer le code de la partie 1 soit le dupliquer pour l’adapter.

Le décorateur de ces fonction doit pouvoir recevoir un paramètre qui est la priorité représenté par un entier. La fonction `send_notifications(priority)`  doit activer toutes les fonction décorées par la priorité indiquée ou supérieure.