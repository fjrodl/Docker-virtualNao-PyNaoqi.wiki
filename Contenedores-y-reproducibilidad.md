# Contenedores y reproducibilidad

> Dockerfiles, Git LFS, plataforma amd64 y software legado.

## Objetivos
- Entender los dos Dockerfiles y sus dependencias.
- Comprender Git LFS y la restricción amd64.
- Situar el software legado y su mitigación.

## 1. Dockerfiles

**`naoqi_virtual/Dockerfile`:**
- `FROM --platform=linux/amd64 python:2.7` (Debian buster, repos en `archive.debian.org`).
- Instala dependencias (build-essential, libs de vídeo, numpy, paramiko).
- Copia `naoqi-amd64-2.1.4.13.tar.bz2` y lo extrae.
- Copia las librerías **boost 1.55** al directorio del SDK y fija `LD_LIBRARY_PATH`.
- `EXPOSE 9559`, `USER nao`, `CMD [.../naoqi]`.

**`naoqi_pySketch/Dockerfile`:**
- `FROM --platform=linux/amd64 python:2.7`.
- Copia `pynaoqi-python2.7-2.1.4.13-linux64.tar.gz`, lo extrae y aplica el fix de boost.
- `pip install git+https://gitlab.com/i4c0ni99/PySketch.git` y `pck.git` (**sin pin**).
- `EXPOSE 9000 9001`, `CMD bash`. **No** define `USER` (corre como root).

## 2. Git LFS

Los tarballs del SDK (~310 MB según `PLAN.md`) se almacenan con **Git LFS** (`.gitattributes`: `*.tar.bz2`, `*.tar.gz`). En un clon sin `git lfs pull`, son **punteros** de ~133 bytes y el `tar` falla. Verifica con `file`.

## 3. Plataforma amd64

El SDK y `python:2.7` son **solo amd64**. Construye con `--platform linux/amd64`; `arm64` no funcionará con estos binarios.

## 4. Reproducibilidad y legado

- **Reproducibilidad:** imágenes fijadas por los Dockerfiles; pero la base `python:2.7`/buster está **EOL** y los repos migrados a `archive.debian.org`.
- **Legado:** SDK propietario (solo binario), sin parches; la mitigación es **aislamiento** (contenedor, sin hardware físico).
- **Riesgo residual:** vulnerabilidades de buster sin parchear, no cuantificadas sin escáner (ver [DevSecOps](DevSecOps)).

## Ideas clave
- LFS es imprescindible para construir.
- Solo amd64.
- El legado obliga a mitigar por aislamiento.

## Preguntas de reflexión (no evaluables)
- ¿Por qué es necesario `git lfs pull` antes del build?
- ¿Qué implicaciones tiene que el SDK sea solo amd64?

Continúa en **[CI-CD](CI-CD)**.
