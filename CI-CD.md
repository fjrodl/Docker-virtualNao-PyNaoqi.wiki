# CI/CD: fundamentos, GitHub Actions y pruebas

> Capítulo de la Wiki de `Docker-virtualNao-PyNaoqi`. Objetivo: explicar integración continua, entrega y despliegue continuos, los conceptos de GitHub Actions y la clasificación de pruebas, aplicándolos al repositorio.

## Objetivos del capítulo
- Diferenciar **integración continua (CI)**, **entrega continua (Delivery)** y **despliegue continuo (Deployment)**.
- Comprender automatización, trazabilidad, reproducibilidad y feedback.
- Identificar los conceptos de GitHub Actions (workflow, event, job, step, action, runner, artifact, cache, environment, secret, variable, matrix, permisos).
- Clasificar las pruebas reales del repositorio y distinguir SIL/HIL/robot físico.

## 1. Integración continua, entrega y despliegue

| Concepto | Qué automatiza | ¿Despliega a producción/robot? | En este repo |
|---|---|---|---|
| **Integración continua (CI)** | Compilar/construir y **verificar** cada cambio (build + pruebas) | No | **Implementada** (5 workflows) |
| **Entrega continua (Delivery)** | Deja el artefacto **listo para desplegar** (build + pruebas + publicación de imagen/artefacto), con despliegue **manual** | No (requiere aprobación) | **No implementada** (propuesta) |
| **Despliegue continuo (Deployment)** | Despliega **automáticamente** a un entorno tras pasar los controles | Sí | **No implementada** (propuesta) |

```mermaid
flowchart LR
    subgraph CI["CI (implementada)"]
        A[Push/PR] --> B[Build imágenes]
        B --> C[Pruebas + verificación grep]
    end
    subgraph Delivery["Delivery (propuesta)"]
        C --> D[Publicar imagen/artefacto]
        D --> E[Despliegue MANUAL con aprobación]
    end
    subgraph Deployment["Deployment (propuesta)"]
        D --> F[Despliegue AUTOMÁTICO]
    end
```

**Texto alternativo:** la CI (implementada) hace push/PR → build → pruebas/verificación; la entrega continua (propuesta) añade publicación de artefacto y despliegue **manual** con aprobación; el despliegue continuo (propuesta) despliega **automáticamente** tras los controles.

**Automatización:** ejecutar sin intervención manual las tareas repetibles (build, pruebas, verificación).
**Trazabilidad:** cada ejecución queda asociada a un commit y a un resultado registrado.
**Reproducibilidad:** mismas entradas → mismo entorno (imágenes fijadas, versiones conocidas).
**Feedback:** el resultado llega rápido al autor del cambio (estado del workflow, badges, logs).

> Una CI satisfactoria **no** autoriza por sí sola un despliegue sobre hardware físico. La validación en un entorno virtualizado (SIL) no demuestra el comportamiento en el robot real (HIL/físico).

## 2. GitHub Actions: conceptos

- **Workflow:** archivo YAML en `.github/workflows/` que define la automatización. Evento → jobs → steps.
- **Event (evento):** disparador. En este repo: `push` y `pull_request` hacia `main`.
- **Job:** conjunto de steps que se ejecutan en el mismo runner. Cada workflow define el job `test`.
- **Step:** paso individual (ejecutar un comando `run` o usar una `action`).
- **Action:** unidad reutilizable. Ejemplo en este repo: `actions/checkout@v4` (con `lfs: true`).
- **Runner:** máquina que ejecuta el job. Aquí `runs-on: ubuntu-latest` (runner compartido de GitHub).
- **Artifact (artefacto):** archivo generado por el job que se puede conservar/descargar. Este repo **no** sube artefactos (los logs se imprimen y se verifican con `grep`).
- **Cache:** almacenamiento reutilizable entre ejecuciones (p. ej. capas de Docker). Este repo **no** configura caché explícita.
- **Environment (entorno):** contexto con reglas de protección (aprobaciones, secretos). No usado aquí.
- **Secret:** valor sensible cifrado (p. ej. tokens). Este repo **no** define secretos en los workflows.
- **Variable:** valor no sensible reutilizable. Distingue dos contextos: `vars` (variables de repositorio/entorno definidas en la configuración de GitHub, `${{ vars.X }}`) y `env` (variables definidas en el propio YAML para pasos/jobs). En este repo se usa `env:` (`DOCKER_BUILDKIT: "1"`), no `vars`.
- **Matrix:** ejecutar un job con combinaciones de parámetros. Este repo **no** usa matrix.
- **Permisos (`permissions`):** ámbito del `GITHUB_TOKEN`. Este repo **no** los declara (se aplican los permisos por defecto) → mejora recomendada (mínimo privilegio).

## 3. Los workflows del repositorio

Cinco workflows, uno por ejemplo con CI:

| Workflow | Evento | Job | Pasos clave | Verificación | Limpieza |
|---|---|---|---|---|---|
| `ci-example-1-pubsub.yml` | push/PR a `main` | `test` | checkout LFS, build `nao:test`+`pynaoqi:test`, arranque NAO virtual, suscriptor+publicador | `grep` de `Conectado…`, `Suscrito…`, `[PUBLISHED] example/test/counter` | `if: always()` |
| `ci-example-2-latency.yml` | push/PR a `main` | `test` | igual; suscriptor + publicador de latencia | `grep` de `Conectado…`, `[PUBLISHED] example/latency/seq` | `if: always()` |
| `ci-example-3-subscribe-event.yml` | push/PR a `main` | `test` | igual; `subscribe_event.py` | `grep` de `Conectado…`, `Suscrito…`, `[PUBLISHED] example/subscribe_event/demo` | `if: always()` |
| `ci-example-4-albroker.yml` | push/PR a `main` | `test` | broker + espera puerto 55555 + cliente | `grep` de conexión, `saludar`, `sumar`, `[EVENTO-BROKER]` | `if: always()` |
| `ci-example-5-multithread.yml` | push/PR a `main` | `test` | `nao_multiprocessing_demo.py` | `grep` de `Conectado…`, `Suscrito…`, `[PUBLISHER]` | `if: always()` |

Comunes: `timeout-minutes: 45`, `DOCKER_BUILDKIT: "1"`, `docker build --platform linux/amd64`, espera activa al puerto `9559` (bucle de 60 intentos).

**Manejo de fallos:** si el puerto `9559` no aparece, se imprimen los logs del contenedor y se hace `exit 1` (falla el paso → falla el job). Los publicadores se ejecutan con `timeout 8 … || true` (se permite terminar por timeout). La verificación real la hacen los `grep`: si falta una cadena, el `grep -q` devuelve error y falla el paso.

**Logs y artefactos:** los logs se vuelcan con `docker logs … | tee /tmp/…` y se imprimen en el job; **no** se suben como artefactos.

### Pipeline actual vs propuesto

```mermaid
flowchart LR
    subgraph Actual["Pipeline ACTUAL (CI)"]
        a1[Checkout LFS] --> a2[Build nao+pynaoqi] --> a3[Arrancar NAO virtual] --> a4[Ejecutar ejemplo] --> a5[Verificar grep] --> a6[Limpiar]
    end
    subgraph Propuesto["Pipeline PROPUESTO (Delivery)"]
        b1[Checkout] --> b2[Build] --> b3[Pruebas] --> b4[Escáneres + SBOM] --> b5[Publicar imagen] --> b6[Aprobación] --> b7[Despliegue manual]
    end
```

**Texto alternativo:** el pipeline actual hace checkout LFS, build, arranque del NAO virtual, ejecución, verificación por grep y limpieza. El propuesto añade escáneres/SBOM, publicación de imagen, aprobación y despliegue manual (entrega continua).

## 4. Clasificación de pruebas

| Tipo | ¿Existe en el repo? | Evidencia |
|---|---|---|
| **Smoke** | Sí | Arranque del NAO virtual y comprobación de puerto `9559` |
| **Integración** | Sí | Construcción de ambas imágenes y arranque conjunto NAO virtual + cliente en contenedores separados |
| **Funcionales** | Sí | Ejecución de cada ejemplo y verificación de las cadenas esperadas con `grep` |
| **Sistema (end-to-end)** | Parcial | Ejemplos completos (suscriptor+publicador) en contenedores; no cubre el robot físico |
| **Regresión** | No automatizada | No hay batería de regresión formal |
| **Unitarias** | No | No hay framework de pruebas unitarias |
| **Rendimiento** | Observacional | Ejemplo 2 mide latencia/jitter; no hay umbrales ni gates |
| **Seguridad** | No | No hay escaneo en CI |

## 5. SIL, HIL y robot físico

- **SIL (Software-in-the-Loop):** el sistema se ejecuta en software/emulación. Aquí, el **NAO virtual** en Docker (`nao:test`) es SIL: mismo SDK, pero sin hardware.
- **HIL (Hardware-in-the-Loop):** el software se ejecuta contra hardware real (controladores, sensores) en banco de pruebas.
- **Robot físico:** el NAO real en el puerto `9559`. Los ejemplos se validan contra el NAO **virtual**, no contra el robot.

**Limitación de validez:** una prueba SIL satisfactoria valida la lógica del middleware y la comunicación, pero **no** garantiza tiempos reales ni comportamiento físico (latencia de red real, jitter del hardware, seguridad de movimientos).

## 6. Runners compartidos vs autogestionados

| Aspecto | Runner compartido (`ubuntu-latest`) | Runner autogestionado |
|---|---|---|
| Mantenimiento | Lo gestiona GitHub | Lo gestionas tú |
| Aislamiento | Compartido; sin garantías de tiempo real | Controlable (máquina dedicada) |
| Hardware | Limitado (amd64, sin GPU por defecto) | Personalizable |
| Coste/seguridad | Según plan; menos control | Mayor control; mayor responsabilidad |

En este repo se usan runners compartidos; para mediciones de rendimiento más estables convendría un runner autogestionado, pero **no** se implementa aquí.

## Ideas clave
- CI ≠ Delivery ≠ Deployment. Este repo solo implementa CI.
- Los workflows verifican con `grep` sobre logs; no hay artefactos ni gates de rendimiento.
- Las pruebas son smoke/funcionales sobre SIL, no HIL ni robot físico.

## Preguntas de reflexión (no evaluables)
- ¿Qué añadirías para pasar de CI a entrega continua sin tocar los ejemplos?
- ¿Qué cambiaría si las pruebas corrieran contra el robot físico?
- ¿Qué riesgos tiene verificar con `grep` en lugar de con aserciones estructuradas?

## Referencias
- [GitHub Actions](https://docs.github.com/actions) · [Workflow syntax](https://docs.github.com/actions/using-workflows/workflow-syntax-for-github-actions) · [Permissions](https://docs.github.com/actions/security-guides/automatic-token-authentication)
- [Docker buildx / multi-platform](https://docs.docker.com/build/building/multi-platform/)
