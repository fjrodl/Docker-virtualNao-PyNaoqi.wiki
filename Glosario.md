# Glosario

| Término | Definición breve |
|---|---|
| **NAOqi** | Middleware del robot NAO (Aldebaran/SoftBank), Python 2.7, puerto 9559 |
| **pynaoqi** | SDK de Python para NAOqi |
| **ALMemory** | Almacén clave-valor distribuido de NAOqi |
| **ALProxy** | Proxy para invocar servicios NAOqi de forma remota |
| **subscribeToEvent** | Registra un callback que NAOqi invoca al cambiar una clave |
| **raiseEvent** | Dispara un evento en ALMemory (en 2.1, `insertData` no lo hace) |
| **qi** | Framework de servicios; servicio directorio para exponer módulos |
| **ALBroker** | Mecanismo clásico de broker (compatibilidad); el ejemplo usa `qi` |
| **CI** | Integración continua: verificar cada cambio |
| **Delivery** | Entrega continua: artefacto listo para desplegar (despliegue manual) |
| **Deployment** | Despliegue continuo: despliegue automático |
| **Workflow** | Automatización de GitHub Actions (`.github/workflows/`) |
| **Runner** | Máquina que ejecuta un job |
| **Artifact** | Archivo conservado de un job |
| **Latencia extremo a extremo** | Tiempo de publicación a recepción |
| **Intervalo entre llegadas** | Separación temporal entre mensajes sucesivos (latencia relativa) |
| **Jitter** | Variabilidad de los intervalos (aquí: desviación estándar) |
| **P50/P95/P99** | Percentiles de una distribución |
| **Quality Gate** | Control que puede hacer fallar un paso según un umbral; el control efectivo es el **código de salida** (una anotación no cambia el estado) |
| **SBOM** | Inventario de componentes (SPDX/CycloneDX) |
| **SLSA** | Niveles de garantía de la cadena de suministro |
| **SIL / HIL** | Software-in-the-Loop / Hardware-in-the-Loop |
| **STRIDE** | Modelo de amenazas (Spoofing, Tampering, Repudiation, Information disclosure, DoS, Elevation) |

Continúa en **[Referencias](Referencias)**.
