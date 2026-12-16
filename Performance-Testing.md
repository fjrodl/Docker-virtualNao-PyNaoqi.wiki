# Continuous Performance Testing y Quality Gates

> Capítulo de la Wiki. Objetivo: definir métricas de rendimiento (latencia, intervalo entre llegadas, jitter, throughput, pérdida, payload, P50/P95/P99), explicar la variabilidad en CI y los límites de experimentación, y describir Quality Gates. **No** resuelve la actividad 6.

## Objetivos
- Definir con precisión las métricas de rendimiento relevantes para pub/sub.
- Inspeccionar qué mide realmente el ejemplo 6 (sin resolverlo).
- Entender la variabilidad de CI y los límites de la experimentación.
- Comprender `notice`/`warning`/`error`, códigos de salida, umbrales configurables, `GITHUB_STEP_SUMMARY`, artefactos y políticas de protección.

## 1. Métricas

| Métrica | Definición | Unidad |
|---|---|---|
| **Latencia extremo a extremo** | Tiempo desde que el emisor publica hasta que el receptor recibe/observa el dato | ms / µs |
| **Intervalo entre llegadas** | Separación temporal entre mensajes sucesivos en el receptor (la "latencia relativa" que mide el ejemplo 6) | ms / µs |
| **Jitter** | Variabilidad del intervalo entre llegadas. **Definición explícita usada aquí:** desviación estándar muestral de los intervalos entre llegadas | ms / µs |
| **Throughput** | Mensajes procesados por unidad de tiempo | msg/s |
| **Pérdida** | Mensajes publicados que el receptor no observa (por muestreo o descarte) | % |
| **Payload** | Tamaño del dato publicado | bytes |
| **P50 / P95 / P99** | Percentiles de una distribución (aplicables a latencia **o** a intervalo entre llegadas): mediana y cola | ms / µs |
| **Dispersión** | Desviación típica, rango intercuartílico o min-max de una métrica | ms / µs |

> El ejemplo 6 **no** calcula percentiles; solo `mean` y `std_dev` (desviación estándar). Los percentiles se explican aquí como métricas aplicables, no como algo que el código ya calcule.

> **Jitter:** se define aquí como la **desviación estándar muestral** de los intervalos entre llegadas, para que sea medible y comparable. Otras definiciones (p. ej. diferencia media entre latencias consecutivas, RFC 3550) son posibles; conviene declararla siempre.

## 2. Qué mide realmente el ejemplo 6 (inspección, sin resolver)

El script `naoqi_pySketch/work/pubsub_payload.py`:
- Publica en **tres claves** (`example/payload/small`, `medium`, `large`) con strings de ~10, ~100 y ~1000 bytes de relleno.
- El suscriptor se suscribe con `subscribeToEvent` **pero la medición real proviene del bucle `getData`** (`time.sleep(0.02)`), que detecta cambios de valor; no hay callback que mida.
- Para cada clave mide el **intervalo entre llegadas** (`arrival_us - last_arrival`) y calcula `mean` y `std_dev` (jitter) por tamaño.
- **No** mide latencia extremo a extremo real (no hay timestamp del emisor que cruce el canal); mide **latencia relativa / intervalo entre llegadas**.
- **No** fija umbrales ni hace gates; es un ejemplo observacional.

> Este capítulo **no** implementa el workflow de CI del ejemplo 6, ni umbrales definitivos, ni evaluador, ni respuestas. Solo describe qué mide el código existente.

### Quality Gates genéricos (patrón)

```mermaid
flowchart TD
    M[Medir métrica] --> C{¿Supera umbral?}
    C -- Sí --> E[Anotación error + exit 1 → job FAIL]
    C -- No --> N[Anotación notice + GITHUB_STEP_SUMMARY + exit 0]
```

**Texto alternativo:** se mide la métrica; si supera el umbral se emite anotación de error y se termina con código 1 (job falla); si no, anotación notice, resumen y código 0.

## 3. Variabilidad en CI y límites de la experimentación

- **CPU compartida:** runners `ubuntu-latest` son máquinas compartidas; la contención afecta a las medidas.
- **Virtualización:** el NAO virtual corre en contenedores sobre un host virtualizado; hay overhead de red y de emulación (amd64 sobre host, buildx).
- **Red:** `--network host` reduce el aislamiento de red pero no elimina la variabilidad del host.
- **Falta de garantías de tiempo real:** ni Docker ni GitHub Actions ofrecen tiempo real; los intervalos de `time.sleep` no son exactos.
- **Consecuencia:** las medidas sirven para **comparar tendencias** dentro de una misma ejecución, no como valores absolutos reproducibles. Para conclusiones robustas harían falta repeticiones, percentiles y, idealmente, un runner autogestionado y hardware real (HIL).

## 4. Quality Gates: señales y control

- **Anotaciones:** GitHub permite emitir `notice`, `warning` y `error` en los logs. Son **informativas**: **una anotación no sustituye el estado de salida** del paso/job.
- **Códigos de salida:** el control real se basa en el **exit code**. Un `exit 1` (o un `grep -q` que falla) marca el paso como fallido; un `exit 0` lo marca como correcto.
- **Umbrales configurables:** un gate de rendimiento compara una métrica (p. ej. P95) con un umbral; si lo supera, el script debe terminar con código ≠ 0 para que el job falle.
- **`GITHUB_STEP_SUMMARY`:** permite escribir un resumen en Markdown visible en la página del job (útil para tablas de métricas). Es informativo, no un gate.
- **Artefactos:** permiten conservar logs/resultados (p. ej. CSV de muestras) para análisis posterior; este repo **no** los usa.
- **Políticas de protección:** reglas de rama/entorno que exigen que ciertos checks pasen antes de fusionar/desplegar.
- **Feedback:** el resultado (estado del workflow + anotaciones + resumen) llega al autor del cambio.

> Ejemplo genérico **no transferible** directamente a la actividad 6: un script que lee métricas, calcula un percentil y hace `sys.exit(1)` si supera un umbral. Se muestra solo como **patrón conceptual**; las cifras y umbrales deben definirse por el alumnado, no aquí.

```text
# Patrón genérico (NO es la solución de la actividad 6)
leer muestras → calcular p95 → si p95 > umbral: anotación error + exit 1
                             → si no: anotación notice + GITHUB_STEP_SUMMARY + exit 0
```

## 5. Baselines y regresiones

- **Baseline:** conjunto de medidas de referencia con una configuración conocida (versión, hardware, carga).
- **Regresión de rendimiento:** empeoramiento medible respecto al baseline.
- Como la CI es variable, la comparación debe hacerse con el **mismo entorno** y varias repeticiones; un único run no basta.

## Ideas clave
- Jitter debe definirse explícitamente (aquí: desviación estándar de intervalos).
- El ejemplo 6 mide intervalos entre llegadas, no latencia extremo a extremo.
- Una anotación no cambia el estado del job; el gate real es el código de salida.
- La CI no garantiza tiempo real; las medidas son relativas, no absolutas.

## Preguntas de reflexión (no evaluables)
- ¿Qué diferencia hay entre latencia extremo a extremo y latencia relativa por intervalos?
- ¿Por qué un único run de CI no es suficiente para detectar una regresión?
- ¿Cómo convertirías una anotación `warning` en un fallo real del job?

## Referencias
- [GitHub Actions — Workflow commands (notice/warning/error)](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions)
- [Job summaries](https://docs.github.com/actions/using-workflows/workflow-commands-for-github-actions#adding-a-job-summary)
- [Artifacts](https://docs.github.com/actions/using-workflows/storing-workflow-data-as-artifacts)
