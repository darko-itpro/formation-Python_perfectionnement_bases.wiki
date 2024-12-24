## Exercices
* [Premier exercice](Context-Manager-01)
* [Second exercice](Context-Manager-02)
* [Troisième exercice](Context-Manager-03)

## Rappels
```python
class MyContext:
    def __enter__(self):
        return self

    def __exit__(self, exc_type, exc_value, exc_tb):
        pass
```