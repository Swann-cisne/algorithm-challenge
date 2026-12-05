# Problema 02: Two Sum

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 02 (Semana 1)
* **Número oficial en LeetCode:** 1
* **Nombre:** Two Sum
* **URL:** https://leetcode.com/problems/two-sum/
* **Dificultad:** Easy
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de números enteros `nums` y un entero `target`, devolver los índices de los dos números distintos cuya suma sea exactamente igual a `target`.
* **Entradas:** Un arreglo de enteros `nums` y un número entero `target`.
* **Salida esperada:** Un arreglo con dos índices `[i, j]` donde `nums[i] + nums[j] === target`.
* **Restricciones principales:** `2 <= nums.length <= 10^4`, `-10^9 <= nums[i] <= 10^9`, existe exactamente una solución válida y no se puede usar el mismo elemento dos veces.

## 3. Estrategia de solución
Se empleó una **tabla hash (`Map`)** para almacenar cada número recorrido junto con su índice. En cada iteración se calcula el complemento necesario (`target - nums[i]`) y se verifica en tiempo constante si ya fue visto previamente; de ser así, se retornan ambos índices de inmediato en una sola pasada.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** Se recorre el arreglo `nums` de longitud $n$ una única vez, y las operaciones de búsqueda e inserción en el `Map` toman tiempo promedio constante $O(1)$.

## 5. Complejidad espacial
* **Notación Big O:** $O(n)$
* **Justificación:** En el peor de los casos (cuando la pareja solución está al final del arreglo), el `Map` almacena hasta $n - 1$ elementos.

## 6. Casos relevantes
* **Caso normal:** Entrada: `nums = [2, 7, 11, 15], target = 9` $\rightarrow$ Salida: `[0, 1]`.
* **Caso límite:** Entrada: `nums = [3, 3], target = 6` (valores duplicados en distintas posiciones) $\rightarrow$ Salida: `[0, 1]`.

## 7. Reflexión breve
Utilizar un `Map` en lugar de dos ciclos anidados redujo la complejidad temporal de $O(n^2)$ a $O(n)$, permitiendo resolver el problema en una sola pasada lineal.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/two-sum/submissions/2210361972/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 16:43
* **Commit SHA:** 689ca7677477d8fac3a454db625e456cb65a5ae3
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/689ca7677477d8fac3a454db625e456cb65a5ae3
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 16:48