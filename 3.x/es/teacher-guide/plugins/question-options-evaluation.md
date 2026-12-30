# Evaluación de opciones de pregunta

Evaluación de opciones de pregunta <img src="../../.gitbook/assets/icons/mdi-calculator-variant.svg" alt="Evaluación de opciones de pregunta" data-size="line"> permite aplicar una fórmula de puntuación negativa (penalización) a la calificación de un ejercicio, en lugar del comportamiento predeterminado de Chamilo, que consiste simplemente en sumar las respuestas correctas.

## Configuración de una fórmula

Una vez activada, aparece un icono adicional junto a cada ejercicio en la lista de la herramienta **Ejercicios** del curso. Al hacer clic en él se abre un pequeño formulario en el que se elige una de las siguientes opciones:

* **Sin fórmula** — puntuación normal de Chamilo (predeterminada)
* **Mantener solo normalización de puntuación por defecto** — mismo resultado que **Sin fórmula**: puntuación normal de Chamilo, sin penalización. No se recalculan las puntuaciones de las preguntas ni de las respuestas
* **Aciertos − Fallos**
* **Aciertos − Fallos / 2**
* **Aciertos − Fallos / 3**

La fórmula elegida se aplica únicamente a ese ejercicio concreto.

> Este ajuste no modifica los pesos de las preguntas ni de las respuestas en sí mismos: cambia la forma en que se calcula la puntuación final. Si el complemento está desactivado o no se selecciona ninguna fórmula, Chamilo vuelve a su puntuación original.

## Consejos

* **Pruebe primero en una copia** — Cambiar una fórmula puede modificar las puntuaciones que obtienen los estudiantes en ese ejercicio; pruébela en un ejercicio duplicado antes de aplicarla a uno en uso
* **Explique el cambio a los estudiantes** — Una fórmula de penalización puede resultar sorprendente si los alumnos están acostumbrados a una puntuación basada simplemente en las respuestas correctas; menciónelo en sus instrucciones