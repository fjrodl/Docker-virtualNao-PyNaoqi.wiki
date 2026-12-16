# Ciberseguridad de CI/CD y contenedores

> Capítulo de la Wiki. Objetivo: describir la superficie de ataque de un pipeline CI/CD y de los contenedores, aplicar un modelo STRIDE simplificado a los activos del repositorio, y diferenciar riesgos **observados** de riesgos **hipotéticos**. No se dan instrucciones de explotación ni se afirman CVE específicas sin evidencia.

## Objetivos
- Identificar activos, límites de confianza y superficie de ataque.
- Aplicar seguridad de GitHub Actions (mínimo privilegio, `GITHUB_TOKEN`, OIDC, pin por SHA, `pull_request` vs `pull_request_target`, CODEOWNERS, revisión, aislamiento, entornos).
- Aplicar seguridad de contenedores (digests, imágenes obsoletas, root, capabilities, montajes, socket Docker, puertos, red, escáneres).
- Describir riesgos con condición, impacto, evidencia, prevención, detección y riesgo residual.
- Distinguir riesgos **observados en este repo** de los **hipotéticos**.

## 1. Activos y límites de confianza

| Activo | Valor | Límite de confianza |
|---|---|---|
| Código del repositorio | Integridad del proyecto | Colaboradores/PR |
| Workflows (`.github/workflows/`) | Automatización y credenciales | Repositorio → GitHub Actions |
| `GITHUB_TOKEN` | Acceso a la API del repo | Runner ↔ GitHub |
| Imágenes Docker (`nao`, `pynaoqi`) | Entorno de ejecución | Build ↔ registro ↔ runtime |
| Tarballs del SDK (LFS) | Software propietario | Git LFS ↔ repo |
| Runner (`ubuntu-latest`) | Ejecuta el código | GitHub ↔ código del PR |
| Secretos (si existieran) | Credenciales | Configuración ↔ jobs |

**Superficie de ataque:** PR no confiable → workflow → runner → build de imágenes → ejecución de scripts → red del host (`--network host`) → NAO virtual. Los workflows también se disparan en `push` a `main` (código ya fusionado ejecutándose).

```mermaid
flowchart LR
    PR[PR no confiable] --> WF[Workflow]
    WF --> RUN[Runner compartido]
    RUN --> BUILD[Build imágenes]
    BUILD --> EXEC[Ejecución de scripts]
    EXEC --> NET[Red host --network host]
    NET --> NAO[NAO virtual :9559]
    PUSH[push a main] --> WF
```

**Texto alternativo:** el PR no confiable entra al workflow, que corre en el runner compartido, construye imágenes, ejecuta scripts y accede a la red del host hasta el NAO virtual; el evento push a main también dispara el workflow.

## 2. Modelo STRIDE simplificado

| Amenaza (STRIDE) | Activo afectado | Ejemplo aplicado al repo |
|---|---|---|
| **Spoofing** | Identidad del PR/commit | Suplantación de autor de un PR |
| **Tampering** | Workflows, imágenes, artefactos | Modificar un `.yml` o una capa de imagen |
| **Repudiation** | Trazabilidad | Falta de registro de quién ejecutó qué |
| **Information disclosure** | Secretos, logs | Volcar secretos en logs (`docker logs`, `tee`) |
| **Denial of service** | Runner, NAO virtual | Consumir el runner o bloquear el puerto 9559 |
| **Elevation of privilege** | Runner, contenedor | Ejecutar como root o acceder al socket Docker |

## 3. Seguridad de GitHub Actions

- **Mínimo privilegio:** declarar `permissions:` explícitas (p. ej. `contents: read`). **Observado:** los 5 workflows del repo **no** declaran `permissions:` → se aplican los permisos por defecto del `GITHUB_TOKEN` (más amplios de lo necesario).
- **`GITHUB_TOKEN`:** token efímero por ejecución. Con permisos por defecto puede permitir escritura; conviene restringirlo.
- **OIDC:** permite federación con proveedores en la nube sin secretos estáticos. **No usado** en este repo (no hay despliegue a nube).
- **Pin por SHA:** usar `uses: accion@<sha>` en lugar de `@v4` evita que un tag comprometido introduzca código. **Observado:** el repo usa `actions/checkout@v4` (tag, no SHA).
- **`pull_request` vs `pull_request_target`:** `pull_request` ejecuta el workflow con el código del PR en un contexto más restringido; `pull_request_target` ejecuta con el contexto del repo base y **puede** dar acceso a secretos a código no confiable. **Observado:** el repo usa `pull_request` (no `pull_request_target`) → menor riesgo.
- **CODEOWNERS y revisión:** exigir revisión de los cambios en `.github/workflows/`. **Observado:** no hay `CODEOWNERS` ni reglas de protección visibles desde el repo.
- **Aislamiento:** los runners compartidos están aislados por ejecución; no persisten entre jobs por defecto.
- **Entornos (`environment`):** permiten aprobaciones y secretos acotados. **No usados** aquí.

## 4. Seguridad de contenedores

- **Digests:** referenciar imágenes por digest (`@sha256:…`) en lugar de tag evita cambios silenciosos. **Observado:** el repo construye localmente (`nao:test`, `pynaoqi:test`); no publica ni referencia por digest.
- **Imágenes obsoletas:** `python:2.7` sobre Debian buster (EOL) → sin parches de seguridad. **Observado** (según Dockerfiles/`PLAN.md`; pendiente de fuente primaria).
- **Root:** ejecutar como root amplía el impacto de una fuga. **Observado:** `naoqi_virtual/Dockerfile` usa `USER nao` (no root); `naoqi_pySketch/Dockerfile` **no** define `USER` (se ejecuta como root por defecto).
- **Capabilities:** reducir con `--cap-drop` y `--security-opt`. **No configurado** en los ejemplos (usan `--network host`).
- **Montajes:** montar solo lo necesario. **Observado:** los ejemplos montan `$(pwd)/naoqi_pySketch/work:/app`.
- **Socket Docker:** montar `/var/run/docker.sock` da control del host. **No se monta** en este repo (bueno).
- **Puertos:** `9559` (NAOqi) y `55555` (broker del ejemplo 4). `naoqi_pySketch/Dockerfile` declara además `EXPOSE 9000`/`9001` (no publicados en los workflows). Exponerlos públicamente amplía la superficie; en los ejemplos se usa `--network host` en el host de CI.
- **Red:** `--network host` elimina el aislamiento de red del contenedor → mayor superficie.
- **Escáneres:** Trivy/Grype (imágenes), Gitleaks (secretos), OSV-Scanner (dependencias). **No integrados** en CI (ver capítulo de cadena de suministro). No se ejecutan aquí.

## 5. Riesgos: observados vs hipotéticos

| ID | Riesgo | Tipo | Condición | Impacto | Evidencia | Prevención | Detección | Riesgo residual |
|---|---|---|---|---|---|---|---|---|
| R-01 | Workflows sin `permissions:` explícitas | **Observado** | El `GITHUB_TOKEN` usa los permisos por defecto, que dependen de la política de la organización/repositorio (no se verifica aquí el valor exacto) | Acceso potencialmente mayor al necesario; si el token se filtra, mayor impacto según los permisos efectivos | `.github/workflows/*.yml` (sin `permissions`) | Añadir `permissions: contents: read` explícitas | Revisión de YAML; auditoría de permisos efectivos | Bajo si se restringe |
| R-02 | `actions/checkout@v4` por tag, no SHA | **Observado** | Tag reetiquetado por compromiso | Ejecución de código no confiable | workflows `uses: actions/checkout@v4` | Pin por SHA | Auditoría de `uses` | Bajo |
| R-03 | Base `python:2.7` EOL (buster) | **Observado** | Sin parches | Vulnerabilidades sin corregir | Dockerfiles; `PLAN.md` | Reconstruir/aislar; escáner | Trivy/Grype | Medio-alto (legado) |
| R-04 | `naoqi_pySketch` corre como root | **Observado** | Sin `USER` | Mayor impacto de fuga | `naoqi_pySketch/Dockerfile` | `USER` no privilegiado | Inspección de imagen | Medio |
| R-05 | `--network host` en CI | **Observado** | Comparte red del host | Superficie ampliada | workflows | Red bridge + puertos publicados | Configuración de red | Bajo-medio |
| R-05b | Scripts del PR ejecutados con `--network host` | **Observado** | Los workflows montan `work/` del PR y ejecutan `python2.7 /app/*.py` con `--network host` | El código del PR corre con acceso a la red del runner; combinado con R-05 amplía la superficie | `.github/workflows/*.yml` (montaje `work/` + `--network host`) | Red bridge; ejecutar con usuario no root; revisión de PR | Revisión de workflows/PR | Medio |
| R-06 | SDK propietario vía LFS no verificado | **Hipotético** | Tarball manipulado en LFS | Binario malicioso | `.gitattributes`; punteros LFS | Verificar hash/firma | Verificación de integridad | Bajo (origen LFS) |
| R-07 | PR no confiable ejecuta scripts | **Hipotético** | PR modifica `work/*.py` y se ejecuta | Ejecución en runner | workflows ejecutan scripts del PR | Revisión + protección de rama | CODEOWNERS, revisión | Bajo (runner efímero) |
| R-08 | Secretos volcados en logs | **Hipotético** | `docker logs`/`tee` con datos sensibles | Divulgación | workflows usan `tee /tmp/…` | No imprimir secretos; enmascarar | Revisión de logs | Bajo (no hay secretos) |
| R-09 | Dependencias de build sin pin (`pip install git+…`) | **Observado** | `naoqi_pySketch/Dockerfile` instala PySketch/pck desde `gitlab.com` sin SHA/versión, y se ejecuta como root (R-04) | Una dependencia comprometida o cambiada introduce código en la imagen | `naoqi_pySketch/Dockerfile:34-35` | Fijar por commit/SHA; revisar en CP06 | Revisión de Dockerfile; escáner de supply-chain | Medio |

> **Nota:** los riesgos R-01..R-05, R-05b y R-09 son **observados** (verificables en los archivos). R-06..R-08 son **hipotéticos** (no se ha observado explotación). No se afirma ninguna CVE específica: la imagen `python:2.7` está EOL, pero no se ha ejecutado un escáner que confirme CVEs concretas.

## 6. Relación seguridad ↔ safety

En robótica, un fallo de seguridad (p. ej. código no confiable ejecutado en el runner) puede tener consecuencias de **safety** si afectara a la actuación del robot. Por eso los ejemplos se ejecutan contra el NAO **virtual** y no contra hardware físico, y no se conecta por defecto a un robot real.

## Ideas clave
- Mínimo privilegio y pin por SHA son mejoras claras en Actions.
- `pull_request` (no `pull_request_target`) reduce el riesgo de PR no confiable.
- Imágenes EOL y ejecución como root son riesgos observados.
- Distinguir siempre riesgo observado (verificable) de hipotético.

## Preguntas de reflexión (no evaluables)
- ¿Qué permisos mínimos necesita cada workflow?
- ¿Qué cambia al ejecutar `naoqi_pySketch` como usuario no root?
- ¿Cómo afectaría un escáner de imágenes al tiempo de CI?

## Referencias
- [GitHub Actions security hardening](https://docs.github.com/actions/security-guides/security-hardening-for-github-actions)
- [Automatic token authentication / permissions](https://docs.github.com/actions/security-guides/automatic-token-authentication)
- [OWASP CI/CD Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/CI_CD_Security_Cheat_Sheet.html)
- [Docker security](https://docs.docker.com/engine/security/)
