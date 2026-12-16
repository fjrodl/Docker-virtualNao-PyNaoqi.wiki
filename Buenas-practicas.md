# Buenas prácticas

> Recomendaciones **propuestas** (no aplicadas) para CI/CD, pruebas, rendimiento y seguridad. Ninguna modifica el repositorio.

## CI/CD
- Diferenciar CI (verificar) de Delivery (listo para desplegar) y Deployment (desplegar automáticamente).
- Verificar con aserciones estructuradas además de `grep`.
- Usar `timeout` y limpieza `if: always()` (ya presente).
- Considerar `concurrency` para cancelar ejecuciones redundantes.

## Pruebas
- Añadir pruebas unitarias cuando sea posible.
- Repetir ejecuciones para distinguir variabilidad de regresiones.
- Declarar explícitamente el entorno (SIL/HIL/físico).

## Rendimiento
- Definir métricas y **jitter** de forma explícita.
- Usar percentiles (P50/P95/P99) y varias repeticiones.
- No presentar un único run como conclusión.

## Seguridad (propuestas)
- Declarar `permissions:` mínimas en los workflows.
- Fijar acciones por **SHA** en lugar de tag.
- Ejecutar `naoqi_pySketch` como usuario **no root** (`USER`).
- Fijar dependencias `pip install git+…` por commit/SHA.
- Añadir escáneres (Trivy/Grype, Gitleaks, OSV-Scanner) y SBOM (Syft) en CI.
- Evitar `--network host` cuando sea posible; usar red bridge.

> Estas acciones **no** se han aplicado: modificar workflows/Dockerfiles está fuera del alcance de esta documentación.

Continúa en **[Glosario](Glosario)**.
