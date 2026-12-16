# Cadena de suministro

> SBOM, procedencia, firmas y SLSA. Amplía [DevSecOps](DevSecOps).

## Objetivos
- Entender SBOM, provenance, attestations, firmas y SLSA.
- Identificar el riesgo de dependencias sin pin.

- **SBOM:** SPDX / CycloneDX; generación típica con **Syft**.
- **Provenance / attestations:** metadatos firmados del build.
- **Firmas:** **Cosign** (Sigstore).
- **SLSA:** niveles 1→4 de garantía.
- **Dependencias transitivas:** necesario inventariarlas para un SBOM útil.
- **Riesgo observado:** `pip install git+…` sin pin en `naoqi_pySketch` (R-09).

```mermaid
flowchart LR
    SRC[Código fuente] --> DEPS[Dependencias pip/git]
    DEPS --> BUILD[Build imagen]
    BUILD --> ART[Artefacto/imagen]
    ART --> SBOM[SBOM SPDX/CycloneDX]
    ART --> SIGN[Firma Cosign]
    ART --> PROV[Provenance/attestation]
    SBOM --> SLSA[Nivel SLSA]
    SIGN --> SLSA
    PROV --> SLSA
```

**Texto alternativo:** el código y las dependencias alimentan el build; el artefacto produce SBOM, firma y provenance, que sustentan el nivel SLSA.

> No se genera SBOM ni se firma en este trabajo; son propuestas.

## Ideas clave
- Un SBOM útil requiere inventariar dependencias transitivas.
- Fijar dependencias por SHA reduce el riesgo de supply-chain.

## Preguntas de reflexión (no evaluables)
- ¿Qué formato de SBOM elegirías y por qué?
- ¿Qué aporta una firma (Cosign) frente a un tag?

Continúa en **[DevSecOps en robótica](DevSecOps)**.
