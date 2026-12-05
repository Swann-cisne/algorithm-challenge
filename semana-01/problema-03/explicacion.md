# Problema 03: 3Sum

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 03 (Semana 1)
* **Número oficial en LeetCode:** 15
* **Nombre:** 3Sum
* **URL:** https://leetcode.com/problems/3sum/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de enteros `nums`, devolver todas las tripletas únicas `[nums[i], nums[j], nums[k]]` con índices distintos (`i != j`, `i != k`, `j != k`) tales que `nums[i] + nums[j] + nums[k] === 0`. La solución no debe contener tripletas duplicadas.
* **Entradas:** Un arreglo de números enteros `nums`.
* **Salida esperada:** Un arreglo bidimensional con todas las tripletas únicas que suman `0`.
* **Restricciones principales:** `3 <= nums.length <= 3000`, `-10^5 <= nums[i] <= 10^5`.

## 3. Estrategia de solución
Se aplicó **ordenamiento previo seguido de la técnica de dos punteros (*Two Pointers*)**. Primero se ordena el arreglo de forma ascendente ($O(n \log n)$). Luego se fija un elemento base `nums[i]` y se desplazan dos punteros (`left = i + 1` y `right = nums.length - 1`) hacia el centro según si la suma es menor o mayor a cero, saltando valores adyacentes idénticos para evitar tripletas repetidas.

## 4. Complejidad temporal
* **Notación Big O:** $O(n^2)$
* **Justificación:** El ordenamiento inicial toma $O(n \log n)$ y el ciclo principal recorre hasta $n$ elementos ejecutando una búsqueda lineal con dos punteros de $O(n)$ en cada iteración, resultando en $O(n \log n + n^2) = O(n^2)$.

## 5. Complejidad espacial
* **Notación Big O:** $O(1)$ (sin contar el arreglo de salida) o $O(\log n)$ por la pila interna del algoritmo de ordenamiento.
* **Justificación:** No se utilizan estructuras auxiliares proporcionales al tamaño de entrada más allá de variables de control de índices.

## 6. Casos relevantes
* **Caso normal:** Entrada: `nums = [-1, 0, 1, 2, -1, -4]` $\rightarrow$ Salida: `[[-1, -1, 2], [-1, 0, 1]]`.
* **Caso límite:** Entrada: `nums = [0, 0, 0, 0]` (múltiples ceros duplicados) $\rightarrow$ Salida: `[[0, 0, 0]]`.

## 7. Reflexión breve
Ordenar el arreglo previamente reduce un problema cúbico de fuerza bruta ($O(n^3)$) a uno cuadrático ($O(n^2)$) y simplifica enormemente la eliminación de duplicados sin requerir conjuntos hash adicionales.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/3sum/submissions/2210372311/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 17:33
* **Commit SHA:** 4fa6e163cea603f20ea1534cc51aaa363a7b0ce7
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/4fa6e163cea603f20ea1534cc51aaa363a7b0ce7
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 17:36