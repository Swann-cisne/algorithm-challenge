# Problema 02: Add Two Numbers

## 1. Identificación
* **Ejercicio dentro del reto:** Problema 02 (Semana 1)
* **Número oficial en LeetCode:** 2
* **Nombre:** Add Two Numbers
* **URL:** https://leetcode.com/problems/add-two-numbers/
* **Dificultad:** Medium
* **Lenguaje:** JavaScript

## 2. Comprensión del enunciado
* **Explicación:** Se reciben dos listas enlazadas no vacías que representan dos enteros no negativos cuyos dígitos están almacenados en orden inverso (cada nodo contiene un solo dígito). Se deben sumar ambos números y devolver la suma como una nueva lista enlazada en el mismo formato inverso.
* **Entradas:** Dos listas enlazadas simples `l1` y `l2`.
* **Salida esperada:** Una lista enlazada `ListNode` representando la suma dígito por dígito.
* **Restricciones principales:** El número de nodos en cada lista está en el rango `[1, 100]`, `0 <= Node.val <= 9`, y los números no tienen ceros a la izquierda (salvo el número `0`).

## 3. Estrategia de solución
Se utilizó un **nodo centinela (`dummy`)** y una variable de acarreo (`carry`) para simular la suma elemental dígito por dígito desde las unidades hacia las cifras mayores. Mientras exista un nodo en `l1`, un nodo en `l2` o un acarreo pendiente (`carry > 0`), se suman los valores disponibles más el acarreo, se crea un nuevo nodo con `sum % 10` y se actualiza `carry = Math.floor(sum / 10)`.

## 4. Complejidad temporal
* **Notación Big O:** $O(\max(n, m))$
* **Justificación:** Se recorren simultáneamente ambas listas de longitudes $n$ y $m$ una única vez, realizando operaciones aritméticas y de creación de nodos en tiempo constante $O(1)$ por paso.

## 5. Complejidad espacial
* **Notación Big O:** $O(\max(n, m))$
* **Justificación:** La lista resultante contiene a lo sumo $\max(n, m) + 1$ nodos (en caso de producirse un acarreo final en el dígito más significativo).

## 6. Casos relevantes
* **Caso normal:** Entrada: `l1 = [2,4,3], l2 = [5,6,4]` ($342 + 465$) $\rightarrow$ Salida: `[7,0,8]` ($807$).
* **Caso límite:** Entrada: `l1 = [9,9,9,9,9,9,9], l2 = [9,9,9,9]` (listas de distinta longitud con acarreos encadenados hasta el final) $\rightarrow$ Salida: `[8,9,9,9,0,0,0,1]`.

## 7. Reflexión breve
El uso de un nodo ficticio inicial (`dummy`) evita condicionales adicionales para inicializar la cabeza de la lista resultado, manteniendo el ciclo limpio y uniforme incluso cuando ambas listas tienen distinta longitud.

## 8. Evidencia y trazabilidad
* **Capturas:** `./evidencias/accepted.png`
* **URL del envío Accepted:** https://leetcode.com/problems/add-two-numbers/submissions/2210370976/
* **Fecha y hora del Accepted (Guatemala UTC-6):** 05/12/2026 17:26
* **Commit SHA:** 7477d71229451bcb053799206b4f78437ec57e19
* **Enlace permanente al commit:** https://github.com/Swann-cisne/algorithm-challenge/commit/7477d71229451bcb053799206b4f78437ec57e19
* **Fecha y hora del commit (Guatemala UTC-6):** 05/12/2026 17:30