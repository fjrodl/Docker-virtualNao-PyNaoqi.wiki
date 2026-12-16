# DevSecOps, cadena de suministro y software legado

> Capítulo de la Wiki. Objetivo: situar la seguridad en el ciclo de vida (Shift Left/Right), describir técnicas y herramientas de seguridad de la cadena de suministro y evaluar el software legado del repositorio. **No** se instalan ni ejecutan escáneres; las recomendaciones son propuestas, no cambios aplicados.

## Objetivos
- Explicar Shift Left / Shift Right y las técnicas SAST/DAST/IAST/RASP/SCA, SBOM, secret/container/IaC scanning, fuzzing y monitorización.
- Indicar para cada técnica su objeto, fase, herramientas, aplicabilidad y limitaciones.
- Describir SBOM (SPDX/CycloneDX), provenance, attestations, firmas, SLSA y dependencias transitivas.
- Valorar Dependabot, Trivy, Grype, Syft, OSV-Scanner, Gitleaks, Cosign, Semgrep y CodeQL sin presuponer compatibilidad con NAOqi.
- Analizar el software legado y la relación ciberseguridad/safety.

## 1. Shift Left y Shift Right

- **Shift Left:** mover los controles de seguridad **hacia fases tempranas** (diseño, código, PR): SAST, SCA, secret scanning, IaC scanning, revisión.
- **Shift Right:** controles **en producción/runtime**: monitorización, detección de anomalías, RASP, respuesta a incidentes.

```mermaid
flowchart LR
    D[Diseño] --> C[Código/PR]
    C --> B[Build]
    B --> T[Test]
    T --> R[Release]
    R --> P[Producción/runtime]
    subgraph Left["Shift Left"]
        C
        B
    end
    subgraph Right["Shift Right"]
        P
    end
```

**Texto alternativo:** el ciclo va de diseño a código/PR, build, test, release y producción; los controles Shift Left se aplican en código/PR y build; los Shift Right en producción/runtime.

## 2. Técnicas de seguridad

| Técnica | Objeto | Fase | Herramientas típicas | Aplicabilidad aquí | Limitación |
|---|---|---|---|---|---|
| **SAST** (análisis estático) | Código fuente | Código/PR | Semgrep, CodeQL | Parcial: Python 2.7 puede no ser soportado por analizadores modernos | Falsos positivos; lenguaje legado |
| **DAST** (análisis dinámico) | Aplicación en ejecución | Test/runtime | OWASP ZAP | Limitada: NAOqi no es una app web | Requiere entorno ejecutable |
| **IAST** (instrumentación) | App instrumentada | Test | Agentes IAST | No aplicable a NAOqi propietario | Requiere instrumentación |
| **RASP** (runtime protection) | App en producción | Runtime | Agentes RASP | No aplicable en este contexto docente | Overhead; propietario |
| **SCA** (dependencias) | Dependencias | Código/build | OSV-Scanner, Dependabot | Parcial: dependencias pip y git | Requiere manifiestos fiables |
| **SBOM** | Inventario de componentes | Build/release | Syft (SPDX/CycloneDX) | Sí: se puede generar del árbol de dependencias | Calidad depende de detección |
| **Secret scanning** | Secretos en código/historial | Código/PR | Gitleaks | Sí | Falsos positivos |
| **Container scanning** | Imágenes | Build/release | Trivy, Grype | Sí (imágenes amd64) | Base EOL genera ruido |
| **IaC scanning** | Dockerfiles/config | Código/PR | Trivy config, Checkov | Sí (Dockerfiles) | Reglas genéricas |
| **Fuzzing** | Entradas del programa | Test | AFL, libFuzzer | Limitada: scripts NAOqi sin arneses; binarios propietarios; Python 2.7 sin tooling moderno de fuzzing | Requiere arneses; poco práctico aquí |
| **Monitorización** | Runtime | Producción | Logs/métricas | Mínima aquí | Requiere despliegue |

> La columna «Aplicabilidad» es una **estimación** basada en el tipo de artefacto, **no verificada en ejecución** (no se ejecuta ningún escáner en este trabajo).

## 3. SBOM, provenance, firmas y SLSA

- **SBOM:** inventario de componentes y versiones.
  - **SPDX:** formato estándar (ISO/IEC 5962) con campos de licencia y relaciones.
  - **CycloneDX:** formato orientado a seguridad, con dependencias y vulnerabilidades.
  - Generación típica: **Syft** (`syft dir:.`/`syft image:…`).
- **Provenance (procedencia):** metadatos de **cómo** se construyó un artefacto (fuente, builder, pasos).
- **Attestations:** declaraciones firmadas sobre el artefacto (incluida la procedencia).
- **Firmas:** **Cosign** firma imágenes/artefactos (Sigstore).
- **SLSA:** niveles de garantía de la cadena de suministro (1→4); niveles altos exigen builds reproducibles y aislamiento.
- **Dependencias transitivas:** dependencias de las dependencias; su inventario es necesario para un SBOM útil.

> **Aplicabilidad:** se pueden generar SBOM y escanear imágenes del repo, pero **no** se ejecuta nada aquí. NAOqi es propietario y EOL, lo que limita SAST/IAST/RASP.

## 4. Herramientas: valoración sin presuponer compatibilidad

| Herramienta | Función | ¿Compatible con NAOqi/Python 2.7? | Nota |
|---|---|---|---|
| **Dependabot** | Actualiza dependencias | Parcial | No gestiona el SDK propietario; pip/git sí |
| **Trivy** | Imágenes, IaC, dependencias | Sí (imágenes) | Ruido por base EOL |
| **Grype** | Escaneo de vulnerabilidades | Sí (imágenes) | Complementa Trivy |
| **Syft** | SBOM (SPDX/CycloneDX) | Sí | Inventario de componentes |
| **OSV-Scanner** | Vulnerabilidades en dependencias | Parcial | Depende de manifiestos |
| **Gitleaks** | Secretos | Sí | Escanea historial |
| **Cosign** | Firmas (Sigstore) | Sí | Requiere flujo de publicación |
| **Semgrep** | SAST | Parcial | Soporte Python 2.7 limitado (*no verificado — CP08*) |
| **CodeQL** | SAST | Parcial | Soporte de Python 2.7 limitado (*no verificado — CP08*) |

> Ninguna de estas herramientas se instala ni ejecuta en este trabajo; la tabla es **evaluación**, no resultado.

## 5. Software legado

- **Versiones sin soporte:** NAOqi 2.1.4.13 y Python 2.7 están fuera de soporte (declarado por el propio repositorio); la imagen base `python:2.7` se apoya en Debian buster, **EOL inferido** de los Dockerfiles/`PLAN.md`, **pendiente de fuente primaria** (CP08).
- **SDK propietario:** solo binario (amd64); no hay fuente para auditar ni parchear. Riesgos asociados: R-03 (base EOL) y R-09 (dependencias de build sin pin).
- **Binarios/licencias:** SDK propietario (Aldebaran) y template `nao-publisher-template.py` bajo CC BY-NC-ND 4.0 (*licencia pendiente de verificación primaria — CP08*).
- **Parches:** al no haber soporte, los parches de seguridad no llegan; la mitigación es **aislamiento** (contenedor, sin hardware físico, sin exposición pública).
- **Mitigación residual:** mantener el contenedor aislado, no exponer puertos innecesarios, ejecutar como usuario no root (**no implementado:** `naoqi_pySketch` carece de `USER`, véase R-04), y usar red no-host cuando sea posible.
- **Riesgo residual concreto:** vulnerabilidades conocidas de la base Debian buster sin parchear (EOL), mitigadas **solo** por aislamiento y ausencia de exposición pública; **no cuantificado** sin un escáner de imágenes.

## 6. Ciberseguridad y safety en robótica

- Un compromiso de seguridad puede tener consecuencias de **safety** si afecta a la actuación del robot.
- Por eso los ejemplos se validan contra el NAO **virtual**, no contra el robot físico.
- El aislamiento (contenedor + usuario no root + sin hardware) reduce el riesgo residual de seguridad y de safety.

```mermaid
flowchart LR
    SEC[Compromiso de seguridad] --> ACT[Actuación del robot]
    ACT --> SAF[Consecuencia de safety]
    ISO[Aislamiento: contenedor, no root, sin hardware] --> SEC
```

**Texto alternativo:** un compromiso de seguridad puede afectar a la actuación del robot y producir una consecuencia de safety; el aislamiento reduce el riesgo.

## Ideas clave
- Shift Left (temprano) + Shift Right (runtime) cubren el ciclo.
- SBOM/provenance/firmas/SLSA dan trazabilidad de la cadena de suministro.
- El software legado limita SAST/IAST/RASP y obliga a mitigar por aislamiento.
- Ninguna herramienta se ejecuta aquí: son propuestas evaluadas.

## Preguntas de reflexión (no evaluables)
- ¿Qué SBOM generarías y con qué herramienta?
- ¿Qué controles Shift Left tienen sentido para Python 2.7?
- ¿Cómo reduce el aislamiento el riesgo residual del SDK propietario?

## Referencias
- [NIST SSDF (SP 800-218)](https://csrc.nist.gov/pubs/sp/800/218/final) · NIST SP 800-204D (*URL no confirmada; pendiente*)
- [SLSA](https://slsa.dev/) · [OpenSSF](https://openssf.org/) · [SPDX](https://spdx.dev/) · [CycloneDX](https://cyclonedx.org/)
- [OWASP CI/CD Security](https://cheatsheetseries.owasp.org/cheatsheets/CI_CD_Security_Cheat_Sheet.html)
