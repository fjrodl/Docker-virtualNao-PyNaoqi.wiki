# Arquitectura

> Los dos contenedores, su comunicación y los patrones de middleware (pub/sub, eventos, servicios remotos, concurrencia).

## Objetivos
- Describir los dos contenedores y su comunicación.
- Entender ALMemory, pub/sub, eventos y servicios remotos.
- Comparar la concurrencia NAOqi con ROS 2.

## 1. Dos contenedores

```mermaid
flowchart LR
    subgraph Host["Máquina anfitriona (amd64)"]
        V["Contenedor virtual_nao<br/>imagen nao<br/>NAOqi SDK 2.1.4.13<br/>escucha en :9559"]
        P["Contenedor naoqi_pySketch<br/>imagen pynaoqi<br/>Python 2.7 + pynaoqi<br/>scripts de work/"]
    end
    P -- "ALProxy / qi (tcp, puerto 9559)" --> V
```

**Texto alternativo:** dos contenedores; `virtual_nao` ejecuta el SDK NAOqi y escucha en el puerto 9559; `naoqi_pySketch` ejecuta Python 2.7 con pynaoqi y se conecta al NAO virtual.

| Componente | Carpeta | Imagen | Puerto | Rol |
|---|---|---|---|---|
| NAO virtual | `naoqi_virtual/` | `nao` | `9559` | Ejecuta el SDK NAOqi 2.1.4.13 (amd64) |
| Entorno de desarrollo | `naoqi_pySketch/` | `pynaoqi` | — | Python 2.7 + pynaoqi + PySketch/pck |

## 2. ALMemory y publish/subscribe

**ALMemory** es un almacén clave-valor distribuido. Los patrones:
- **Publicar:** `ALProxy("ALMemory", ip, 9559).insertData(clave, valor)`.
- **Suscribirse a eventos:** `subscribeToEvent(clave, modulo, metodo)` → NAOqi invoca el callback desde **sus propios hilos**.
- **Leer:** `getData(clave)`.
- **Disparar un evento:** `raiseEvent(clave, valor)` (en NAOqi 2.1, `insertData` no dispara eventos).

## 3. Servicios remotos (qi / ALBroker)

En NAOqi 2.1 el mecanismo vigente es el **servicio directorio de `qi`**:
- El broker crea `qi.Session()`, escucha (`listenStandalone`) en un puerto propio (p. ej. `55555`) y registra el objeto (`registerService`).
- Los métodos públicos quedan invocables desde otro proceso con `session.service("ModuloSaludo")`.

## 4. Concurrencia: NAOqi vs ROS 2

```mermaid
flowchart TD
    subgraph NQ["NAOqi (qi / ALBroker)"]
        AM["ALMemory :9559<br/>Evento"]
        HN1["Hilo NAOqi 1<br/>callback"]
        HN2["Hilo NAOqi 2<br/>callback"]
        Q["Queue.Queue"]
        W["Worker Python<br/>+ Lock"]
    end
    AM -.-> HN1
    AM -.-> HN2
    HN1 --> Q
    HN2 --> Q
    Q --> W
```

**Texto alternativo:** los callbacks de ALMemory llegan en hilos internos de NAOqi; se encolan en una `Queue` thread-safe; un worker de Python procesa la cola con un `Lock`. En ROS 2 el equivalente son *callback groups* y un *executor* multihilo.

**Puntos clave:**
- Los callbacks llegan en **hilos de NAOqi**, no en el hilo principal de Python.
- Python 2.7 tiene **GIL**, pero las operaciones no atómicas entre hilos requieren sincronización explícita (`Lock`, `Queue`).
- Recomendación: que el callback solo encole y que un worker procese.

## Ideas clave
- Dos contenedores comunicados por `9559`; servicios remotos por `55555`.
- Los eventos se disparan con `raiseEvent`, no con `insertData`.
- La concurrencia exige colas y locks; comparación con ROS 2.

## Preguntas de reflexión (no evaluables)
- ¿Por qué los callbacks llegan en hilos de NAOqi y no en el principal?
- ¿Qué diferencia hay entre `insertData` y `raiseEvent`?
- ¿Cómo mapearías `subscribeToEvent` a un callback group de ROS 2?

Continúa en **[Contenedores y reproducibilidad](Contenedores-y-reproducibilidad)**.
