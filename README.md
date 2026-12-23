# RutaSur Tracking

API de rastreo de envíos de **RutaSur Courier**, operador logístico de última milla con operación en Lima, Arequipa y Trujillo. Empresa, personas y datos son **ficticios**: es el caso común del curso *DevOps & Project Management Fundamentals* (DMC).

## Funciones disponibles

| Método y ruta | Qué devuelve |
|---|---|
| `GET /health` | `{"estado": "ok"}` si la API está arriba |
| `GET /envios/{codigo}` | El envío con su estado actual, su distrito de destino y su historial |
| `POST /envios/{codigo}/eventos` | Registra un cambio de estado con fecha y hora, y devuelve el envío actualizado |

Por elemento terminado:

- **RST-2:** un código inexistente responde 404 con un mensaje claro, y uno con formato inválido responde 400 con el formato esperado.
- **RST-10:** el código se acepta en mayúsculas o minúsculas.
- **RST-4:** el almacén registra los cambios de estado de un envío.
- **RST-6:** un cambio de estado que no sigue el flujo responde 409.

Los envíos de ejemplo están en `datos/envios.json`. Los códigos tienen el formato `LIM-48213`, `AQP-10577` o `TRU-20931` (prefijo de ciudad, guion y 5 dígitos). Estados: Registrado → En almacén → En ruta → Entregado. Desde En ruta se puede pasar a Incidencia, y desde Incidencia se vuelve a En ruta.

El backlog está en Jira, en el espacio **RutaSur Tracking** (clave `RST`).

## Convenciones (GitHub Flow)

1. Cada cambio sale de `main` en una rama con la clave de Jira en MAYÚSCULAS: `RST-4-registrar-evento`.
2. Cada commit empieza con la clave: `RST-4 Agrega POST /envios/{codigo}/eventos`.
3. El cambio entra a `main` solo por un pull request con la clave en el título (`RST-4 Registrar un cambio de estado del envío`), revisado y aprobado por otra persona del equipo.
4. Después del merge, se borra la rama.

Workflow, Definition of Done y métricas: [docs/acuerdos-de-trabajo.md](docs/acuerdos-de-trabajo.md).

Tests: se ejecutan en cada PR con GitHub Actions (workflow CI, job `tests`).

## Cómo correrlo en tu equipo (opcional)

Requiere **Python 3.11 o superior** (FastAPI 0.165 no funciona con versiones anteriores).

```bash
python -m venv .venv
source .venv/bin/activate        # en Windows (Git Bash): source .venv/Scripts/activate
pip install -r requirements.txt
pytest                           # corre los tests de la carpeta tests/
fastapi dev main.py              # levanta la API en http://127.0.0.1:8000 (documentación en /docs)
```

## Estructura

```text
main.py              la API (FastAPI)
datos/envios.json    envíos de ejemplo
tests/               tests con pytest y TestClient
docs/                acuerdos de trabajo
.github/workflows/   workflow de CI
requirements.txt     dependencias con versión fija
pyproject.toml       Python requerido y configuración de pytest
```
