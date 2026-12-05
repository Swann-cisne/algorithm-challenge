# Problema 03: Valid Parentheses

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 03 (Semana 1)
* **Número oficial en LeetCode:** 20
* **Nombre:** Valid Parentheses
* **URL:** https://leetcode.com/problems/valid-parentheses/
* **Dificultad:** Easy
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Dada una cadena `s` que contiene únicamente los caracteres `(`, `)`, `{`, `}`, `[` y `]`, determinar si la cadena de entrada es válida (los paréntesis abiertos deben cerrarse con el mismo tipo y en el orden correcto).
* **Entradas:** Una cadena de texto `s`.
* **Salida esperada:** Un valor booleano (`true` si la secuencia es válida, `false` en caso contrario).
* **Restricciones principales:** `1 <= s.length <= 10^4`, y `s` consiste exclusivamente en paréntesis `'()[]{}'`.

## 3. Estrategia de solución
Se utilizó una **pila (`Stack`)** mediante un arreglo y un objeto diccionario de correspondencias (`pairs`). Al recorrer cada carácter de la cadena, si es un símbolo de apertura se apila (`push`); si es de cierre, se extrae el último elemento apilado (`pop`) y se comprueba si coincide con su apertura correspondiente. Al finalizar, la pila debe quedar completamente vacía.

## 4. Complejidad temporal
* **Notación Big O:** $O(n)$
* **Justificación:** Se recorre la cadena `s` de longitud $n$ una única vez, realizando operaciones de inserción (`push`) y extracción (`pop`) en tiempo constante $O(1)$ por carácter.

## 5. Complejidad espacial
* **Notación Big O:** $O(n)$
* **Justificación:** En el peor de los casos (cuando todos los caracteres de la cadena son símbolos de apertura), la pila almacena hasta $n$ caracteres.

## 6. Casos relevantes
* **Caso normal:** Entrada: `s = "()[]{}"` $\rightarrow$ Salida: `true`.
* **Caso límite:** Entrada: `s = "([)]"` o `s = "("` (cierre desordenado o apertura sin cierre) $\rightarrow$ Salida: `false`.

## 7. Reflexión breve
El uso de una estructura LIFO (*Last-In, First-Out*) mediante una pila resuelve de forma natural el anidamiento de símbolos sin necesidad de realizar múltiples pasadas ni reemplazos repetitivos sobre la cadena.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/valid-parentheses/submissions/2210367921/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 17:12
* **Commit SHA:** a73a1f161252616861c91544da9a9aeee99d84a2
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/a73a1f161252616861c91544da9a9aeee99d84a2
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 17:17