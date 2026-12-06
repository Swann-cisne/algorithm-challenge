# Problema 10: Median of Two Sorted Arrays

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 10 (Semana 2)
* **Número oficial en LeetCode:** 4
* **Nombre:** Median of Two Sorted Arrays
* **URL:** https://leetcode.com/problems/median-of-two-sorted-arrays/
* **Dificultad:** Hard
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dados dos arreglos ordenados `nums1` y `nums2` de tamaños `m` y `n` respectivamente, devolver la mediana de los dos arreglos combinados. La complejidad temporal global del algoritmo debe ser $O(\log(m + n))$.
* **Entradas:** Dos arreglos de números enteros ordenados ascendentemente `nums1` y `nums2`.
* **Salida esperada:** Un número decimal o entero (`number`) que representa la mediana de la unión ordenada de ambos arreglos.
* **Restricciones principales:** `nums1.length == m`, `nums2.length == n`, `0 <= m <= 1000`, `0 <= n <= 1000`, `1 <= m + n <= 2000`, `-10^6 <= nums1[i], nums2[i] <= 10^6`.

## 3. Estrategia de solución
Se aplicó **búsqueda binaria sobre particiones (*Binary Search on Partition*)** ejecutada siempre sobre el arreglo de menor longitud (`nums1`). Se busca un punto de corte `i` en `nums1` y su corte complementario `j = Math.floor((m + n + 1) / 2) - i` en `nums2` de manera que la mitad izquierda combinada contenga exactamente la mitad de los elementos totales y cumpla la condición de orden cruzado: `maxLeft1 <= minRight2` y `maxLeft2 <= minRight1`. Al encontrar la partición válida, la mediana se calcula directamente a partir de los valores frontera sin necesidad de fusionar los arreglos.

## 4. Complejidad temporal
* **Notación Big O:** $O(\log(\min(m, n)))$
* **Justificación:** La búsqueda binaria divide a la mitad el espacio de búsqueda sobre el arreglo más corto en cada iteración, realizando únicamente comparaciones en tiempo constante $O(1)$.

## 5. Complejidad espacial
* **Notación Big O:** $O(1)$
* **Justificación:** No se construye ningún arreglo fusionado; únicamente se mantienen punteros y variables escalares de frontera en memoria constante.

## 6. Casos relevantes
* **Caso normal:** Entrada: `nums1 = [1, 2]`, `nums2 = [3, 4]` (cantidad total par) $\rightarrow$ Salida: `2.5` (`(2 + 3) / 2`).
* **Caso límite:** Entrada: `nums1 = []`, `nums2 = [1]` (uno de los arreglos vacío, manejado mediante `-Infinity` e `Infinity` en los extremos) $\rightarrow$ Salida: `1.0`.

## 7. Reflexión breve
Aplicar búsqueda binaria directamente sobre el índice de partición del arreglo menor evita la fusión lineal $O(m + n)$ y demuestra cómo reducir un problema sobre dos estructuras ordenadas a una búsqueda logarítmica sobre sus fronteras.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/median-of-two-sorted-arrays/submissions/2210496822/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 21:49
* * **Commit SHA:** 69d2dd175f9b2bea5d8ae87d925d7e4588dca5fd
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/69d2dd175f9b2bea5d8ae87d925d7e4588dca5fd
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 21:53