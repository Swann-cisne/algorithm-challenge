# Problema 08: Product of Array Except Self

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 08 (Semana 2)
* **Número oficial en LeetCode:** 238
* **Nombre:** Product of Array Except Self
* **URL:** https://leetcode.com/problems/product-of-array-except-self/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de enteros `nums`, devolver un arreglo `answer` tal que `answer[i]` sea igual al producto de todos los elementos de `nums` excepto `nums[i]`. El algoritmo debe ejecutarse en tiempo $O(n)$ y sin utilizar la operación de división.
* **Entradas:** Un arreglo de números enteros `nums`.
* **Salida esperada:** Un arreglo de enteros `number[]` con los productos acumulados excluyendo cada posición.
* **Restricciones principales:** `2 <= nums.length <= 10^5`, `-30 <= nums[i] <= 30`, y el producto de cualquier prefijo o sufijo cabe en un entero de 32 bits.

## 3. Estrategia de solución
Se aplicó la técnica de **productos de prefijos y sufijos (*Prefix & Suffix Products*)** en dos recorridos lineales sobre el arreglo de salida `result`. En la primera pasada (de izquierda a derecha), se almacena en `result[i]` el producto acumulado de todos los elementos anteriores a `i` (`prefix`). En la segunda pasada (de derecha a izquierda), se multiplica cada posición `result[i]` por el producto acumulado de todos los elementos posteriores a `i` (`suffix`), obteniendo el producto total sin incluir `nums[i]` y sin usar división.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** Se realizan dos recorridos lineales independientes sobre los $n$ elementos del arreglo, ejecutando multiplicaciones en tiempo constante $O(1)$ por iteración.

## 5. Complejidad espacial
* **Notación Big O:** $O(1)$ (espacio auxiliar adicional sin contar el arreglo de salida requerido).
* **Justificación:** Los productos parciales se acumulan directamente sobre el arreglo `result` utilizando únicamente dos variables escalares auxiliares (`prefix` y `suffix`).

## 6. Casos relevantes
* **Caso normal:** Entrada: `nums = [1, 2, 3, 4]` $\rightarrow$ Salida: `[24, 12, 8, 6]`.
* **Caso límite:** Entrada: `nums = [-1, 1, 0, -3, 3]` (presencia de ceros y números negativos) $\rightarrow$ Salida: `[0, 0, 9, 0, 0]`.

## 7. Reflexión breve
Descomponer cada resultado en el producto de su izquierda por el producto de su derecha resuelve el manejo de ceros de forma natural y cumple la restricción de tiempo lineal sin división y con espacio auxiliar constante.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/product-of-array-except-self/submissions/2210397833/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 19:52
* **Commit SHA:** a3a748e8e85ba096b4aaac0b32fe50fcb3a5d3b2
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/a3a748e8e85ba096b4aaac0b32fe50fcb3a5d3b2
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 19:57