# GitHub Actions

> Conceptos de GitHub Actions aplicados al repositorio. Amplía [CI-CD](CI-CD).

## Objetivos
- Identificar workflow/event/job/step/action/runner y los demás conceptos.
- Reconocer qué se usa y qué falta en el repo.

## Elementos
- **Workflow:** `.github/workflows/*.yml`.
- **Event:** `push`/`pull_request` a `main`.
- **Job:** `test` (uno por workflow).
- **Step:** `run` (comandos) o `uses` (acción).
- **Action:** `actions/checkout@v4` (con `lfs: true`).
- **Runner:** `runs-on: ubuntu-latest`.
- **Artifact / cache / environment / secret / variable / matrix / permissions:** ver tabla en [CI-CD](CI-CD#2-github-actions-conceptos).

## Observado en este repo
- Sin `permissions:` explícitas.
- `checkout@v4` por **tag**, no SHA.
- `pull_request` (no `pull_request_target`).
- Sin artifacts, cache, matrix, environments ni secretos.
- `env: DOCKER_BUILDKIT: "1"` (contexto `env`, no `vars`).

## Patrón de un workflow (esquema, no del repo)
```yaml
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@<sha>
      - run: echo "verificación"
```

> El esquema anterior es **ilustrativo** (con `permissions` y pin por SHA como mejora propuesta); los workflows reales no los incluyen.

## Ideas clave
- Cada ejemplo con CI tiene su workflow.
- Faltan permisos mínimos y pin por SHA (mejoras propuestas).

## Preguntas de reflexión (no evaluables)
- ¿Qué permisos mínimos necesita cada workflow?
- ¿Qué riesgo evita fijar las acciones por SHA?

Continúa en **[Seguridad GitHub Actions](Seguridad-GitHub-Actions)**.
