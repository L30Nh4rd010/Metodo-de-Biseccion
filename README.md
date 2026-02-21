# Método de Bisección

Implementación del método de bisección en Python para el cálculo numérico de raíces de funciones reales.

## Descripción

Este proyecto contiene una implementación propia del método de bisección con:

- Control de tolerancia
- Número máximo de iteraciones
- Validación del intervalo inicial

El objetivo es fortalecer habilidades en programación científica aplicada a problemas de física.
## Ejemplo de uso

```python
def f(x):
    return x**2 - 2
raiz = biseccion( 1, 2, 10**(-4),100)
print(raiz)
