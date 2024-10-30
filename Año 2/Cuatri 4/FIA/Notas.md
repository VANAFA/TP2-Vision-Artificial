# Fundamentos de la IA

## Clase 1

### Agentes racionales

- **Agente**: Entidad que percibe y actúa.
- **Agente racional**: Aquel que actúa para conseguir el mejor resultado o, cuando hay incertidumbre, el mejor resultado esperado.

### Sistemas inteligentes

- **Ambiente**: Todo lo que rodea al agente.
- **Acciones**: Cambios en el ambiente.
- **Percepciones**: Información que recibe el agente del ambiente.

### Parámetros

- **Métrica**: Función que mide el rendimiento del agente.
- **Ambiente**: Conjunto de estados posibles.
- **Acciones**: Conjunto de acciones posibles.
- **Sensores**: Conjunto de percepciones posibles.

### El Ambiente

- Puede ser **total** o **parcialmente observable**.
- Puede permitir un **único** o **múltiples agentes**.
- Puede ser **determinista** o **estocástico**.
- Puede ser **episódico** o **secuencial**.
- Puede ser **estático** o **dinámico**.
- Puede ser **discreto** o **continuo**.

### Agente Tabular

Un agente que actúa mediante una tabla de decisión.

## Clase 2

### Branching factor

Número promedio de hijos de un nodo en un árbol de búsqueda.

### IDFS

Iterative Deepening Depth-First Search. Búsqueda en profundidad iterativa.

Es un DFS con límite de profundidad que se incrementa en cada iteración.

### UCS

Uniform Cost Search. Búsqueda de costo uniforme.

Es un BFS que expande el nodo con menor costo acumulado.

**Problema** : No sabe si está yendo en la dirección correcta.

### A*

A* es una búsqueda informada que expande el nodo con menor costo acumulado más una heurística.

Similar a UCS pero

$$G(n) + H(n)$$

G(n) = Costo acumulado

H(n) = Estimación del costo restante

si H(n) = 0, A* = UCS

si H(n) = $\infty$, A* = BFS (pero nunca termina)

### Distancias

- **Manhattan**: $|x_1 - x_2| + |y_1 - y_2|$ (por cuadras)
- **Euclidiana**: $\sqrt{(x_1 - x_2)^2 + (y_1 - y_2)^2}$ (línea recta)
- **Chebyshev**: $\max(|x_1 - x_2|, |y_1 - y_2|)$ (Manhattan + Diagonales)

### Admisibilidad

Una heurística es admisible si nunca sobreestima el costo.

### Consistencia

Una heurística es consistente si la diferencia de costos entre dos nodos es menor o igual al costo de llegar de un nodo al otro.

Sólo es necesaria si es en grafos, no en árboles. (si hay ciclos)

**Consistencia implica Admisibilidad**
