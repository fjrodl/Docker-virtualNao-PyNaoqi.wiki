# Actividades docentes

> Actividades del repositorio y su estado. **La actividad 6 se documenta como pendiente y no se resuelve aquí.**

## Ejemplos con CI (demostraciones funcionales)
- **Ejemplo 1:** pub/sub básico (contador).
- **Ejemplo 2:** latencia y jitter por intervalos.
- **Ejemplo 3:** `subscribeToEvent`.
- **Ejemplo 4:** servicio remoto con `qi` (ALBroker).
- **Ejemplo 5:** multihilo/multiproceso con ALMemory.

Estos ejemplos están **implementados** y verificados por CI.

## Actividad 6 — pendiente (trabajo del alumnado)
**Tema:** latencia y jitter con **diferentes tamaños de payload** en ALMemory.

- Script base existente: `naoqi_pySketch/work/pubsub_payload.py` (tres claves `small`/`medium`/`large`).
- **No** tiene workflow de CI asociado.
- **No** se incluye aquí su solución (ni workflow, ni evaluador, ni umbrales definitivos, ni respuestas a preguntas evaluables).
- La relación «a mayor payload, mayor latencia/jitter» **debe medirse**, no se presenta como resultado.

> Esta Wiki describe la actividad, pero **no** la resuelve. El alumnado debe diseñar y medir su propio experimento y definir sus criterios.

## Otras actividades sugeridas (no evaluables)
- Comparar el modelo de concurrencia NAOqi con ROS 2.
- Analizar qué mide realmente cada ejemplo y sus límites SIL.
- Proponer (sin implementar) cómo se añadiría entrega continua.

## Cómo se relacionan con los capítulos
- Conceptos: [CI-CD](CI-CD), [Pruebas](Pruebas-automatizadas), [Performance](Performance-Testing).
- Seguridad: [Ciberseguridad](Security-CICD), [DevSecOps](DevSecOps).

Continúa en **[Buenas prácticas](Buenas-practicas)**.
