# Problema 05: Group Anagrams

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 05 (Semana 1)
* **Número oficial en LeetCode:** 49
* **Nombre:** Group Anagrams
* **URL:** https://leetcode.com/problems/group-anagrams/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dado un arreglo de cadenas de texto `strs`, agrupar todas las palabras que son anagramas entre sí dentro de subarreglos y devolver la lista de grupos en cualquier orden.
* **Entradas:** Un arreglo de cadenas `strs`.
* **Salida esperada:** Un arreglo bidimensional `string[][]` donde cada subarreglo contiene cadenas que comparten exactamente las mismas letras con la misma frecuencia.
* **Restricciones principales:** `1 <= strs.length <= 10^4`, `0 <= strs[i].length <= 100`, y `strs[i]` consiste únicamente en letras minúsculas del alfabeto inglés.

## 3. Estrategia de solución
Se empleó una **tabla hash (`Map`)** utilizando como clave canónica cada palabra con sus caracteres ordenados alfabéticamente (`str.split('').sort().join('')`). Dado que dos palabras son anagramas si y solo si producen la misma secuencia al ordenarse, cada cadena se inserta en el arreglo asociado a su clave en el mapa, devolviendo finalmente todos los valores agrupados.

## 4. Complejidad temporal
* **Notación Big O:** $O(n \cdot k \log k)$
* **Justificación:** Se iteran las $n$ cadenas del arreglo de entrada y, para cada cadena de longitud máxima $k$, se ordenan sus caracteres en $O(k \log k)$ mientras las inserciones en el `Map` toman tiempo promedio $O(1)$.

## 5. Complejidad espacial
* **Notación Big O:** $O(n \cdot k)$
* **Justificación:** El `Map` almacena la totalidad de las $n$ cadenas de longitud promedio $k$ distribuidas en sus respectivos grupos de anagramas.

## 6. Casos relevantes
* **Caso normal:** Entrada: `strs = ["eat","tea","tan","ate","nat","bat"]` $\rightarrow$ Salida: `[["eat","tea","ate"],["tan","nat"],["bat"]]`.
* **Caso límite:** Entrada: `strs = [""]` o `strs = ["a"]` (cadena vacía o un solo elemento) $\rightarrow$ Salida: `[[""]]` o `[["a"]]`.

## 7. Reflexión breve
Normalizar cada entrada mediante una clave canónica ordenada permite agrupar equivalencias en una sola pasada utilizando un `Map`, evitando comparaciones carácter por carácter entre pares de cadenas.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/group-anagrams/submissions/2210375039/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 17:47
* ***Commit SHA:** e929a248f6a38a2fcc9cf1befc11968f576bfdd8
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/e929a248f6a38a2fcc9cf1befc11968f576bfdd8
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 17:51