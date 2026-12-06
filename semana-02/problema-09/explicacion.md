# Problema 09: Trapping Rain Water

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 09 (Semana 2)
* **Número oficial en LeetCode:** 42
* **Nombre:** Trapping Rain Water
* **URL:** https://leetcode.com/problems/trapping-rain-water/
* **Dificultad:** Hard
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de `n` enteros no negativos `height` que representan un mapa de elevación donde el ancho de cada barra es `1`, calcular cuántas unidades de agua de lluvia pueden quedar atrapadas entre las barras después de llover.
* **Entradas:** Un arreglo de enteros no negativos `height`.
* **Salida esperada:** Un número entero que representa la cantidad total de unidades de agua retenida.
* **Restricciones principales:** `n == height.length`, `1 <= n <= 2 * 10^4`, `0 <= height[i] <= 10^5`.

## 3. Estrategia de solución
Se implementó la técnica de **dos punteros convergentes (*Two Pointers*)** con seguimiento de alturas máximas laterales (`leftMax` y `rightMax`). Dado que el nivel de agua retenida sobre cualquier índice depende del mínimo entre la barra más alta a su izquierda y la más alta a su derecha ($\min(\text{leftMax}, \text{rightMax}) - \text{height}[i]$), en cada paso se avanza el puntero que apunta a la barra más baja (`height[left] < height[right]`), garantizando que el lado opuesto ya posee una barrera suficiente para contener el agua calculada.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** Los punteros `left` y `right` recorren el arreglo desde ambos extremos hasta encontrarse en el centro, visitando cada elemento exactamente una vez con operaciones de tiempo constante $O(1)$.

## 5. Complejidad espacial
* **Notación Big O:** $O(1)$
* **Justificación:** Solo se utilizan cinco variables escalares auxiliares (`left`, `right`, `leftMax`, `rightMax`, `water`), evitando arreglos auxiliares de máximos por prefijo y sufijo.

## 6. Casos relevantes
* **Caso normal:** Entrada: `height = [0,1,0,2,1,0,1,3,2,1,2,1]` $\rightarrow$ Salida: `6`.
* **Caso límite:** Entrada: `height = [1, 2, 3, 4]` o `height = [5]` (elevaciones estrictamente crecientes o un único elemento donde no se forma cuenca) $\rightarrow$ Salida: `0`.

## 7. Reflexión breve
El enfoque de dos punteros reduce la memoria de $O(n)$ a $O(1)$ frente a la solución de precalcular arreglos de máximos izquierdos y derechos, ya que el extremo menor determina el límite real de retención en cada iteración.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/trapping-rain-water/submissions/2210467945/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 21:23
* * **Commit SHA:** 02f96fac230dde2dc9138093c570049e138c0e5e
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/02f96fac230dde2dc9138093c570049e138c0e5e
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 21:27