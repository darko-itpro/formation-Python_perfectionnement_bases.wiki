## Sujet
Écrire un décorateur qui permet de compter le nombre d’appels à une fonction.

## Exemple
Ainsi, si nous écrivons le code
```python
@count_calls
def some_func():
    print("func called")

print(some_func.nbcalls())
some_func()
some_func()
print(some_func.nbcalls())
```

Doit donner
```
0
func called
func called
2
```

Indice : en python, il est possible d’associer une fonction à une fonction… Essayez.