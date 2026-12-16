# Introducción

> Punto de entrada de la Wiki de `Docker-virtualNao-PyNaoqi`.

## Qué es este proyecto
Un entorno reproducible para operar el robot **NAO-V5** de Aldebaran mediante **NAOqi** (Python 2.7), empaquetado en **dos contenedores Docker**: el NAO virtual (`nao`) y el entorno de desarrollo (`pynaoqi`). Sirve de base para las prácticas de middleware robótico del máster en Robótica e Inteligencia Artificial de la Universidad de León.

## A quién va dirigida
A estudiantes de posgrado que ya conocen Docker básico (*suposición de diseño docente; confirmar con el docente*) y quieren:
- Entender el middleware NAOqi (ALMemory, `subscribeToEvent`, ALBroker, concurrencia).
- Practicar reproducibilidad de entornos **legados**.
- Introducirse en CI, pruebas, observación de rendimiento y seguridad de CI/CD.

## Cómo está organizada la Wiki
La Wiki se agrupa (como en el menú lateral) en:
- **Fundamentos:** [Introducción](Introduccion), [Arquitectura](Arquitectura), [Contenedores y reproducibilidad](Contenedores-y-reproducibilidad).
- **CI/CD y pruebas:** [CI-CD](CI-CD), [GitHub Actions](GitHub-Actions), [Pruebas automatizadas](Pruebas-automatizadas), [Continuous Performance Testing](Performance-Testing).
- **Seguridad:** [Ciberseguridad de CI/CD y contenedores](Security-CICD), [Seguridad GitHub Actions](Seguridad-GitHub-Actions), [Seguridad contenedores](Seguridad-contenedores), [Cadena de suministro](Cadena-de-suministro), [DevSecOps y software legado](DevSecOps).
- **Docencia y referencia:** [Actividades docentes](Actividades-docentes), [Buenas prácticas](Buenas-practicas), [Glosario](Glosario), [Referencias](Referencias).

## Aviso importante
La **actividad 6** (latencia y jitter con distintos tamaños de payload) se documenta como **trabajo pendiente del alumnado**. Esta Wiki **no** contiene su solución (ni workflow, ni evaluador, ni umbrales definitivos).

## Estado del contenido
- CI **implementada** (5 workflows); CD **no implementada** (solo propuesta).
- Las medidas de rendimiento son de un entorno **virtualizado (SIL)**, no del robot físico.
- Las recomendaciones de seguridad son **propuestas**, no cambios aplicados.

Continúa en **[Arquitectura](Arquitectura)**.
