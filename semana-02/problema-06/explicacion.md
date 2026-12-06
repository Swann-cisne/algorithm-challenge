# Problema 06: Maximum Subarray

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 06 (Semana 2)
* **Número oficial en LeetCode:** 53
* **Nombre:** Maximum Subarray
* **URL:** https://leetcode.com/problems/maximum-subarray/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de números enteros `nums`, encontrar el subarreglo contiguo (que contenga al menos un elemento) cuya suma sea la mayor posible y devolver dicha suma.
* **Entradas:** Un arreglo de enteros `nums`.
* **Salida esperada:** Un número entero que representa la suma máxima obtenida por un subarreglo contiguo.
* **Restricciones principales:** `1 <= nums.length <= 10^5`, `-10^4 <= nums[i] <= 10^4`.

## 3. Estrategia de solución
Se implementó el **algoritmo de Kadane** (programación dinámica optimizada en espacio). Se mantienen dos variables: `currentSum` (la suma máxima del subarreglo que termina en la posición actual) y `maxSum` (el máximo global encontrado hasta el momento). En cada índice `i`, se decide si conviene extender el subarreglo acumulado (`currentSum + nums[i]`) o iniciar uno nuevo desde `nums[i]`, actualizando `maxSum` en cada paso.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** El arreglo se recorre una única vez de izquierda a derecha realizando comparaciones y sumas en tiempo constante $O(1)$ por elemento.

## 5. Complejidad espacial
* **Notación Big O:** $O(1)$
* **Justificación:** Únicamente se utilizan dos variables escalares (`currentSum` y `maxSum`) sin requerir memoria adicional proporcional al tamaño de la entrada.

## 6. Casos relevantes
* **Caso normal:** Entrada: `nums = [-2,1,-3,4,-1,2,1,-5,4]` $\rightarrow$ Salida: `6` (correspondiente al subarreglo `[4,-1,2,1]`).
* **Caso límite:** Entrada: `nums = [-5, -2, -9]` (todos los elementos negativos) $\rightarrow$ Salida: `-2` (el menor valor negativo individual).

## 7. Reflexión breve
El algoritmo de Kadane demuestra cómo descartar prefijos con suma negativa permite resolver un problema de optimización sobre subarreglos en tiempo lineal sin evaluar todos los pares de índices posibles ($O(n^2)$).

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/maximum-subarray/submissions/2210382173/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 18:25
* **Commit SHA:** c7eca282541c3032352320106e848b7632772173
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/c7eca282541c3032352320106e848b7632772173
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 18:29