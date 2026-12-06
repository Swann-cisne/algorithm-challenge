# Problema 07: Merge Intervals

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 07 (Semana 2)
* **Número oficial en LeetCode:** 56
* **Nombre:** Merge Intervals
* **URL:** https://leetcode.com/problems/merge-intervals/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de intervalos `intervals` donde `intervals[i] = [start_i, end_i]`, fusionar todos los intervalos que se superponen y devolver un arreglo con los intervalos no superpuestos que cubran exactamente los mismos rangos de la entrada.
* **Entradas:** Un arreglo bidimensional de enteros `intervals`.
* **Salida esperada:** Un arreglo bidimensional `number[][]` con los intervalos fusionados.
* **Restricciones principales:** `1 <= intervals.length <= 10^4`, `intervals[i].length == 2`, `0 <= start_i <= end_i <= 10^4`.

## 3. Estrategia de solución
Se aplicó **ordenamiento previo por extremo inicial seguido de una barrida lineal (*Sorting + Greedy Merge*)**. Al ordenar los intervalos ascendentemente por su límite inferior `a[0] - b[0]`, cualquier par de intervalos que se solapen quedará necesariamente en posiciones adyacentes. Se mantiene un arreglo `merged` con el último intervalo consolidado: si el inicio del intervalo actual es menor o igual al fin del último consolidado (`current[0] <= last[1]`), se extiende `last[1] = Math.max(last[1], current[1])`; de lo contrario, se agrega como nuevo intervalo independiente.

## 4. Complejidad temporal
* **Notación Big O:** $O(n \log n)$
* **Justificación:** El ordenamiento inicial de los $n$ intervalos toma $O(n \log n)$, seguido de un único recorrido lineal de $O(n)$ para fusionarlos, dominando el término logarítmico.

## 5. Complejidad espacial
* **Notación Big O:** $O(n)$
* **Justificación:** El arreglo `merged` almacena hasta $n$ intervalos en el peor caso en que ninguno se superponga, además del espacio auxiliar $O(\log n)$ del algoritmo de ordenamiento.

## 6. Casos relevantes
* **Caso normal:** Entrada: `intervals = [[1,3],[2,6],[8,10],[15,18]]` $\rightarrow$ Salida: `[[1,6],[8,10],[15,18]]` (los intervalos `[1,3]` y `[2,6]` se fusionan en `[1,6]`).
* **Caso límite:** Entrada: `intervals = [[1,4],[4,5]]` (intervalos que se tocan exactamente en un extremo) $\rightarrow$ Salida: `[[1,5]]`.

## 7. Reflexión breve
Ordenar los intervalos por su punto de inicio garantiza que las superposiciones sean locales y consecutivas, evitando comparaciones cuadráticas entre todos los pares de rangos.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/merge-intervals/submissions/2210391830/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 19:20
* **Commit SHA:** ccc0c74c3904f6c3127702f04b4d78acf8aa6707
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/ccc0c74c3904f6c3127702f04b4d78acf8aa6707
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 19:24