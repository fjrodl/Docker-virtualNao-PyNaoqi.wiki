# Pruebas automatizadas

> Qué se prueba realmente en el repositorio y cuáles son los límites de validez.

## Objetivos
- Clasificar las pruebas del repositorio.
- Distinguir SIL/HIL/físico y sus límites.

## 1. Qué se prueba en CI

Los 5 workflows (ejemplos 1–5) hacen:
1. Checkout con LFS.
2. Build de `nao:test` y `pynaoqi:test` (amd64).
3. Arranque del NAO virtual y espera al puerto `9559`.
4. Ejecución del ejemplo.
5. **Verificación por `grep`** de cadenas esperadas en los logs.
6. Limpieza con `if: always()`.

## 2. Clasificación

| Tipo | ¿Existe? | Comentario |
|---|---|---|
| Smoke | Sí | Arranque del NAO virtual |
| Integración | Sí | Ambas imágenes + contenedores comunicándose |
| Funcionales | Sí | Verificación de salidas con `grep` |
| Sistema (e2e) | Parcial | Ejemplos completos en contenedores; sin robot físico |
| Regresión | No automatizada | Sin batería formal |
| Unitarias | No | Sin framework |
| Rendimiento | Observacional | Ejemplo 2 mide latencia/jitter; sin umbrales |
| Seguridad | No | Sin escaneo |

## 3. Límites de validez (SIL / HIL / físico)

- **SIL:** el NAO virtual (Docker) es software-in-the-loop.
- **HIL:** hardware-in-the-loop (no presente).
- **Físico:** el robot real (no usado por defecto).

Una prueba SIL satisfactoria valida la lógica del middleware y la comunicación, pero **no** garantiza tiempos reales ni comportamiento físico.

```mermaid
flowchart LR
    SIL[SIL<br/>NAO virtual en Docker] --> HIL[HIL<br/>hardware en banco]
    HIL --> FIS[Físico<br/>robot real :9559]
```

**Texto alternativo:** de SIL (NAO virtual) a HIL (hardware en banco) a físico (robot real); cada nivel añade realismo y riesgo.

## 4. Verificación por `grep`

Es una comprobación **funcional** sencilla: si falta la cadena esperada, el paso falla. No sustituye a aserciones estructuradas ni a pruebas unitarias; es honesto pero limitado.

## Ideas clave
- Hay smoke/integración/funcional; faltan unitarias y regresión formal.
- Todo es SIL; no HIL ni físico.
- `grep` es un gate simple.

## Preguntas de reflexión (no evaluables)
- ¿Qué pruebas añadirías para cubrir una regresión?
- ¿Qué valida y qué no valida una prueba SIL?

Continúa en **[Continuous Performance Testing](Performance-Testing)**.
