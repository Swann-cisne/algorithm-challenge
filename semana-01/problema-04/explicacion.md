# Problema 04: Container With Most Water

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 04 (Semana 1)
* **Número oficial en LeetCode:** 11
* **Nombre:** Container With Most Water
* **URL:** https://leetcode.com/problems/container-with-most-water/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de enteros `height` de longitud $n$, donde cada elemento representa la altura de una línea vertical dibujada en la coordenada `i`, encontrar dos líneas que junto con el eje X formen un contenedor capaz de almacenar la mayor cantidad de agua posible.
* **Entradas:** Un arreglo de números enteros no negativos `height`.
* **Salida esperada:** Un número entero que representa el área máxima de agua que puede contener el recipiente.
* **Restricciones principales:** `2 <= height.length <= 10^5`, `0 <= height[i] <= 10^4`.

## 3. Estrategia de solución
Se aplicó la **técnica de dos punteros (*Two Pointers*)** iniciando en los extremos opuestos del arreglo (`left = 0` y `right = height.length - 1`) para maximizar el ancho inicial. En cada paso se calcula el área actual como `(right - left) * Math.min(height[left], height[right])` y se desplaza hacia el centro el puntero correspondiente a la barra de menor altura, ya que mover la más alta nunca permitiría superar el área limitada por la más baja al reducirse el ancho.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** Ambos punteros recorren el arreglo desde los extremos hacia el centro en una sola pasada lineal, evaluando cada posición a lo sumo una vez.

## 5. Complejidad espacial
* **Notación Big O:** $O(1)$
* **Justificación:** Solo se emplean variables escalares (`left`, `right`, `maxWater`) sin estructuras de datos adicionales dependientes de la entrada.

## 6. Casos relevantes
* **Caso normal:** Entrada: `height = [1, 8, 6, 2, 5, 4, 8, 3, 7]` $\rightarrow$ Salida: `49` (entre los índices `1` y `8`, con ancho `7` y altura mínima `7`).
* **Caso límite:** Entrada: `height = [1, 1]` (longitud mínima permitida de 2 barras) $\rightarrow$ Salida: `1`.

## 7. Reflexión breve
Descartar de forma voraz (*greedy*) la línea más corta en cada iteración permite evitar la evaluación cuadrática de todos los pares posibles ($O(n^2)$) y resolver el problema en tiempo estrictamente lineal.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/container-with-most-water/submissions/2210373662/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 17:40
* * **Commit SHA:** 0316d6daf7035bbd2aed39fa16df90a01e57fb55
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/0316d6daf7035bbd2aed39fa16df90a01e57fb55
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 17:44