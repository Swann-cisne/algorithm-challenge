# Problema 01: Longest Substring Without Repeating Characters

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 01 (Semana 1)
* **Número oficial en LeetCode:** 3
* **Nombre:** Longest Substring Without Repeating Characters
* **URL:** https://leetcode.com/problems/longest-substring-without-repeating-characters/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dada una cadena de texto `s`, encontrar la longitud máxima de una subcadena contigua que no tenga caracteres repetidos.
* **Entradas:** Un string `s`.
* **Salida esperada:** Un número entero con la longitud de la subcadena sin repetidos más larga.
* **Restricciones principales:** `0 <= s.length <= 5 * 10^4`.

## 3. Estrategia de solución
Se utilizó una **ventana deslizante (Sliding Window)** con dos punteros (`left` y `right`) y un `Set` para registrar los caracteres activos dentro de la ventana. Cuando `right` encuentra un carácter que ya está en el `Set`, se eliminan elementos desde `left` hasta quitar el duplicado, actualizando en cada iteración la longitud máxima.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** Cada carácter de la cadena de tamaño $n$ se inserta y se elimina del `Set` como máximo una vez, recorriendo el arreglo de forma lineal.

## 5. Complejidad espacial
* **Notación Big O:** $O(\min(n, m))$
* **Justificación:** El `Set` almacena únicamente los caracteres únicos de la ventana actual, acotado por el largo $n$ del texto o el tamaño $m$ del conjunto de caracteres.

## 6. Casos relevantes
* **Caso normal:** Entrada: `"abcabcbb"` $\rightarrow$ Salida: `3` (`"abc"`).
* **Caso límite:** Entrada: `""` (cadena vacía) $\rightarrow$ Salida: `0`.

## 7. Reflexión breve
Usar un `Set` junto con dos punteros evitó tener que reiniciar la búsqueda desde cero al hallar un carácter repetido, bajando el tiempo de $O(n^2)$ a $O(n)$.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/longest-substring-without-repeating-characters/submissions/2210348120/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 15:39
* **Commit SHA:** eed3fe53c8ac2b02c4b528b6b0057245884c4a8b
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/eed3fe53c8ac2b02c4b528b6b0057245884c4a8b
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 16:30