# Fundamentos de programación · de los bucles a la recursión

![C++ · GCC · Algoritmos](docs/images/tecnologias.svg)

La colección reúne 213 fuentes C++ entre ejercicios, ejemplos por tema y exámenes. Una misma operación se puede estudiar desde el control de flujo, la representación en memoria y el coste de las llamadas.

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Iteración](Tema4-Repetitivas/descomposicionFactoresPrimos.cc) | La descomposición en factores permite seguir cómo cambia el problema con cada división y cuándo termina el bucle. |
| [Direcciones](Tema7-Punteros/intercambia_parametros.cc) | El intercambio de parámetros permite comprobar si los cambios se observan también en las variables que conserva el llamador. |
| [Reserva dinámica](Tema8-Memoria%20din%C3%A1mica/Fibonacci.cc) | Se reserva un vector de `n` enteros con `new[]`. Cada posición se obtiene de las dos anteriores. Al final se libera el bloque con `delete[]`. |
| [Dos versiones de Euclides](tema9.Recursividad/mcd.cc) | La llamada `mcd(y, x % y)` y la reasignación de variables aplican la misma reducción. La versión iterativa conserva un número constante de variables. |

**Material complementario** · [ExamenesPracticas](ExamenesPracticas)

## Flujo de trabajo

```mermaid
flowchart LR
    A["Par inicial"] --> B{"Segundo valor igual a cero"}
    B -->|Sí| C["Devolver el primero"]
    B -->|No| D["Sustituir por divisor y resto"]
    D --> B
```

## Preparación y ejecución

Con G++ desde la raíz, ejecuta `g++ tema9.Recursividad/mcd.cc -o mcd` y abre `./mcd` o `.\mcd.exe`. Cada programa se construye de forma independiente. Los objetos y ejecutables históricos no intervienen en esta prueba.

### Ejemplo de uso

Entrada `48 18`. La secuencia de pares es (48,18) → (18,12) → (12,6) → (6,0). El programa imprimió 6 tanto en el cálculo recursivo como en el iterativo. Los enteros positivos reducen el problema en un número logarítmico de pasos.

## Del análisis sintáctico al ejecutable

![Cobertura de compilación · G++ 16.2](docs/images/resultados.svg)

Nueve fuentes fallaron antes del enlace. Otra unidad pasó el análisis sintáctico pero carece de `main`. Para probarla por separado habría que aportar un controlador que invoque sus funciones. Los ejemplos de ejecución cubren una selección de los programas enlazados.

## Verificación y límites

G++ 16.2 aceptó la sintaxis de 204 de 213 fuentes y generó 203 ejecutables independientes. Se realizaron 21 ejecuciones sobre ocho programas.

**Próximo paso.** Corregir el caso del 1 en la prueba de primalidad, revisar las nueve fuentes con errores y comprobar límites de memoria y desbordamiento.

### Resultados de ejecución

| Programa | Entradas o estado inicial | Comportamiento observado |
|---|---|---|
| `mcd.cc` | (48,18), (15,0), (42,42), (17,13) | Ambas versiones devolvieron 6, 15, 42 y 1 |
| [Palíndromos](tema9.Recursividad/palindromo.cc) | radar, casa, a | Sí, no y sí |
| [Potencia](tema9.Recursividad/potencia.cc) | 2 elevado a 7 en el fuente | 128 |
| [Primalidad](Tema6-Funciones/primo.cc) | 1, 2, 25, 97 | Clasificó 1, 2 y 97 como primos y descartó 25 |
| [Suma recursiva](tema9.Recursividad/suma_n_enteros.cc) | 1, 10 y una ejecución con 0 seguido de 5 | 1, 55 y 15. El cero provoca una nueva lectura |
| `Fibonacci.cc` | 0, 1, 2 y 8 elementos | Serie vacía para 0. Para 1 y 2, produjo `0` y `0 1`. Con 8 términos llegó a 13 |
| `intercambia_parametros.cc` | 4 y 10 | Tras la llamada quedaron 10 y 4 |
| `descomposicionFactoresPrimos.cc` | 60 | 2² × 3 × 5 |

**Caso límite.** El 1 no es primo. Al entrar en `esPrimo(1)`, la condición `i*i <= n` ya es falsa para el primer divisor y la función devuelve verdadero sin examinar ningún candidato.

### Diagnóstico de compilación y enlace

[Ejercicio16.cpp](EjerciciosTema6/Ejercicio16.cpp) define `menu(int)` sin un punto de entrada `main`. Pasa el análisis sintáctico, pero no se puede enlazar por sí solo como aplicación. Los otros nueve fallos se producen antes del enlace.

| Fuente | Primer problema localizado |
|---|---|
| [EjerciciosTema4/Ejercicio15.cpp](EjerciciosTema4/Ejercicio15.cpp) | Se abre un segundo `main` dentro del primero. |
| [EjerciciosTema4/Ejercicio17.cpp](EjerciciosTema4/Ejercicio17.cpp) | Cadena sin cerrar en la línea 21. |
| [EjerciciosTema6/Ejercicio15.cpp](EjerciciosTema6/Ejercicio15.cpp) | La declaración de `perfecto` termina sin cuerpo ni punto y coma. |
| [EjerciciosTema6/Ejercicio19.cpp](EjerciciosTema6/Ejercicio19.cpp) | El bucle aparece fuera del cuerpo de `producto`. |
| [EjerciciosTema6/Ejercicio28.cpp](EjerciciosTema6/Ejercicio28.cpp) | Se compara una estructura `datos` con el entero 0. |
| [EjerciciosTema6/Ejercicio7.cpp](EjerciciosTema6/Ejercicio7.cpp) | Directiva `#incldue` mal escrita. |
| [EjerciciosTema6/Ejercicio9.cpp](EjerciciosTema6/Ejercicio9.cpp) | Falta el punto y coma al terminar la instrucción de salida. |
| [ExamenesPracticas/Examen2practicas2012.cpp](ExamenesPracticas/Examen2practicas2012.cpp) | En la firma de `lista`, `tMax` ocupa el lugar de un tipo. |
| [ExamenesPracticas/Examenpractico2010.cpp](ExamenesPracticas/Examenpractico2010.cpp) | Se intenta asignar una cadena completa a un carácter de otra cadena. |

---

Rafael Osuna Ventura · [Licencia](LICENSE)
