ICEM (_In-Cartesian Environmental Mapping_) es un sistema diseñado para transformar la complejidad de los datos físicos en una representación geométrica visual, continua e intuitiva. En lugar de depender de la interpretación numérica tradicional, el operador interactúa con un entorno donde el sistema se manifiesta como un espacio navegable, permitiendo comprender su estado, evolución y nivel de riesgo de forma inmediata.

El núcleo conceptual de ICEM consiste en representar cada variable relevante —como velocidad, altitud o presión— como un eje dentro de un espacio multidimensional. En este entorno, el estado actual del sistema se define como un punto, mientras que el objetivo (setpoint) se representa como otro punto de referencia, pero estático. La relación entre ambos se expresa mediante tres vectores dinámicos, los cuales indican simultáneamente la dirección en la que el sistema debe evolucionar, la dirección en la que está evolucionando y la aceleración con la que el sistema intenta corregir la desviación (todos con sus respectivas magnitudes vectoriales).

La dirección del vector objetivo se mantiene orientada hacia el setpoint, mientras que su magnitud se ajusta continuamente dado el punto medio entre el estado y el setpoint.

Un segundo vector de velocidad se mantiene orientada hacia el rumbo (momento de inercia) del punto de estado.

El último vector; aceleración, expresa gráficamente la "fuerza" que hace el hardware de vuelo sobre el vector de estado para desviar el vector velocidad y ritmo de desplazamiento del punto de estado actual. La dirección y la magnitud dependen de la distancia entre la recta formada por el vector velocidad y el setpoint...

$$
d(P,r)=\frac{|Ax_0+By_0+C|}{\sqrt{A^2+B^2}}
$$

El espacio en el que opera ICEM no es neutro, sino que está estructurado en regiones funcionales claramente diferenciadas. Estas zonas —segura, de precaución y crítica— están integradas directamente en la representación visual, proporcionando contexto inmediato sobre el estado del sistema. Esta segmentación no solo facilita la interpretación, sino que también puede influir en la lógica de control, favoreciendo la estabilización automática y la mitigación de riesgos.

En este marco, ICEM incorpora un sistema de alerta temprana basado en la posición actual, la dirección del vector y la tendencia futura del sistema. Cuando se detecta una posible transición hacia regiones críticas, el entorno visual lo refleja de forma inmediata, permitiendo tanto la intervención del operador como la activación automática de mecanismos de seguridad. Este enfoque predictivo transforma la detección de fallos en un proceso anticipativo, en lugar de reactivo.

Uno de los pilares del sistema es su orientación a la percepción humana. ICEM está diseñado para minimizar la carga cognitiva, eliminando la necesidad de interpretar constantemente valores numéricos. En su lugar, el operador identifica patrones, desviaciones y riesgos de manera casi instantánea. Bajo este principio, cualquier anomalía relevante **debe ser evidente a simple vista**.

A pesar de esta prioridad visual, los datos numéricos no desaparecen. Siguen desempeñando un papel fundamental en la validación, el análisis detallado y el registro histórico, y por este motivo, aunque dejan de ser la interfaz principal de interacción, no abandonan el ecosistema de monitoreo, sino que se desplazan a entornos discretos o menos invasivos.

El sistema también admite una operación distribuida, en la que variables individuales pueden representarse en vistas simplificadas y ser gestionadas por operadores especializados, mientras que una vista global mantiene la coherencia del sistema completo y las interdependencias entre variables. Esto permite escalar la supervisión sin perder integración.

Gracias a estas características, ICEM resulta especialmente adecuado para sistemas complejos con múltiples variables interdependientes y donde el tiempo de reacción es limitado, como en aplicaciones aeroespaciales, control industrial, sistemas autónomos y entornos de simulación y entrenamiento.