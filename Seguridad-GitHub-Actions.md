# Seguridad GitHub Actions

> Controles de seguridad de Actions. Amplía [Ciberseguridad](Security-CICD).

## Objetivos
- Identificar los controles de seguridad de Actions aplicables.
- Reconocer qué falta en el repo.

- **Mínimo privilegio:** declarar `permissions:` (p. ej. `contents: read`). *Observado:* no presentes en el repo.
- **`GITHUB_TOKEN`:** efímero; sus permisos por defecto dependen de la política de la organización.
- **OIDC:** federación sin secretos estáticos (no usado aquí).
- **Pin por SHA:** `uses: accion@<sha>` en lugar de tag. *Observado:* se usa `@v4`.
- **`pull_request` vs `pull_request_target`:** el repo usa `pull_request` (menor riesgo).
- **CODEOWNERS / revisión:** exigir revisión de `.github/workflows/`. *Observado:* no hay CODEOWNERS.
- **Aislamiento:** runners compartidos efímeros.
- **Entornos:** no usados.

## Riesgos observados
- Sin `permissions:` (R-01).
- `checkout@v4` por tag (R-02).
- Scripts del PR con `--network host` (R-05b).

## Ideas clave
- Mínimo privilegio y pin por SHA son las mejoras más directas.

## Preguntas de reflexión (no evaluables)
- ¿Qué riesgo implica `pull_request_target` frente a `pull_request`?
- ¿Cómo aplicarías mínimo privilegio a estos workflows?

Continúa en **[Seguridad contenedores](Seguridad-contenedores)**.
