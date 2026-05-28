# Calculadora Python

Una calculadora sencilla con las cuatro operaciones básicas.

## Funciones

| Función        | Descripción                          |
|----------------|--------------------------------------|
| `sumar(a, b)`       | Devuelve la suma de a y b            |
| `restar(a, b)`      | Devuelve la resta de a y b           |
| `multiplicar(a, b)` | Devuelve el producto de a y b        |
| `dividir(a, b)`     | Devuelve el cociente; lanza `ValueError` si b es 0 |

## Uso

```python
from calculadora import sumar, dividir

print(sumar(10, 5))    # 15
print(dividir(10, 2))  # 5.0
```

## Tests

```bash
python -m pytest tests/
```
