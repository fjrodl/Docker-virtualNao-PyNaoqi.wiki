# Seguridad contenedores

> Controles de seguridad de contenedores. Amplía [Ciberseguridad](Security-CICD).

## Objetivos
- Identificar los controles de seguridad de contenedores.
- Reconocer los riesgos observados (root, EOL, red host).

- **Digests:** fijar imágenes por `@sha256:…`. *Observado:* build local, sin publicación por digest.
- **Imágenes obsoletas:** `python:2.7`/buster EOL (R-03).
- **Root:** `naoqi_virtual` usa `USER nao`; `naoqi_pySketch` **sin** `USER` → root (R-04).
- **Capabilities:** reducir con `--cap-drop` (no configurado).
- **Montajes:** montar solo lo necesario (`work:/app`).
- **Socket Docker:** **no** se monta (bueno).
- **Puertos:** `9559`, `55555`; `EXPOSE 9000/9001` no publicados.
- **Red:** `--network host` (R-05/R-05b).
- **Escáneres:** Trivy/Grype (no integrados).

## Riesgo residual
Vulnerabilidades de buster sin parchear, mitigadas por aislamiento (ver [DevSecOps](DevSecOps)).

## Ideas clave
- Ejecutar como no root y evitar `--network host` reducen la superficie.
- Fijar imágenes por digest mejora la reproducibilidad de seguridad.

## Preguntas de reflexión (no evaluables)
- ¿Qué impacto tiene correr `naoqi_pySketch` como root?
- ¿Cómo reducirías la superficie de red de los ejemplos?

Continúa en **[Cadena de suministro](Cadena-de-suministro)**.
