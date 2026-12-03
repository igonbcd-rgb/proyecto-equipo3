## 1. Componentes del proyecto

1. Repositorio en **GitHub** (código, `render.yaml`, `Dockerfile`, workflows).
2. **GitHub Actions** (CI: ejecuta `pytest` en cada push) y **GHCR** (registro de imágenes, si se publica ahí).
3. **Imagen Docker** (`python:3.12-slim` + API + modelo entrenado al construir).
4. **Servicio web en Render** (contenedor, plan free, HTTPS, `healthCheckPath: /health`).
5. **API FastAPI** (`/predict`, `/health`, `/docs`, `/`).
6. **Modelo** `modelo.joblib` (artefacto serializado).
7. **Variables de entorno / secretos** (`API_KEY`, `MOSTRAR_DOCS`, `PORT`).
8. **Dependencias** (`requirements.txt`: fastapi, uvicorn, scikit-learn, joblib).
9. **Página web** (`index.html`) que llama a `/predict`.
10. **Despliegue local en Kubernetes (kind)** (`app.yaml`: Deployment + Service).
11. **Datos** (dataset Breast Cancer Wisconsin, vía scikit-learn).

---

## 2. Tabla de responsabilidad compartida

| # | Componente | Qué asegura el proveedor | Qué nos toca a nosotros | Estado |
|---|---|---|---|---|
| 1 | **GitHub (repositorio)** | Disponibilidad, seguridad física, cifrado en tránsito y en reposo de la plataforma, autenticación de la cuenta. | Que no haya secretos en el código; activar **2FA** en las cuentas del equipo; proteger la rama `main` (revisión obligatoria); dar permisos solo a quien los necesita. | 🔴 2FA y protección de rama sin confirmar |
| 2 | **GitHub Actions / GHCR** | Infraestructura de los *runners*, aislamiento entre ejecuciones, disponibilidad del registro. | Guardar credenciales como *Secrets* (nunca en el YAML); limitar el `GITHUB_TOKEN` a los permisos mínimos; fijar versiones de las acciones; decidir si las imágenes son públicas o privadas. | 🔴 Permisos del token y versiones fijas sin revisar |
| 3 | **Imagen Docker** | La imagen base `python:3.12-slim` es mantenida por terceros (parches del SO no automáticos). | Usuario **no root** (`appuser`) ✅; reconstruir la imagen periódicamente para recibir parches; fijar la versión/*digest* de la imagen base; añadir `.dockerignore`; escanear vulnerabilidades. | ✅ no root · 🔴 base sin fijar, sin escaneo, sin `.dockerignore` |
| 4 | **Render (servicio web)** | Hardware, red, aislamiento de contenedores, **terminación TLS (HTTPS)**, redirección HTTP→HTTPS, parches del host. | Que solo se exponga lo necesario (80/443 ✅); configuración correcta (`render.yaml`); secretos como variables de entorno del panel; control de acceso a la cuenta de Render (2FA); no depender del plan free para producción real. | ✅ perímetro mínimo · 🔴 2FA en Render sin confirmar |
| 5 | **API FastAPI** | Nada: el código es 100 % nuestro. | **Autenticación** con `x-api-key` (implementada, comparación en tiempo constante) ✅; validación de entrada con Pydantic (30 valores, 0–10000) ✅; ocultar `/docs` con `MOSTRAR_DOCS=0`; **límite de peticiones (rate limiting)**; registro de logs sin datos sensibles; no exponer detalles de errores. | ✅ llave y validación · 🔴 `/docs` visible, sin rate limiting |
| 6 | **Modelo (`modelo.joblib`)** | Nada. | `joblib` usa *pickle*: **cargar solo archivos propios y de confianza** (riesgo de ejecución de código si se reemplaza); fijar la versión de scikit-learn (el Dockerfile reentrena al construir ✅); versionar y documentar el modelo; vigilar sesgo y límites del modelo (no sustituye a un médico). | ✅ reentrenado al construir · 🔴 sin integridad/verificación del artefacto |
| 7 | **Secretos (`API_KEY`, variables)** | Render almacena variables de entorno de forma cifrada y no las muestra en repositorios. | Generar una llave **larga y aleatoria**; configurarla solo en Render; **rotarla** si se filtra o cambia el equipo; no escribirla en el código ni en el chat; `index.html` no la guarda ✅. | ✅ no está en el código · 🔴 sin política de rotación |
| 8 | **Dependencias** | PyPI aloja los paquetes; no garantiza que sean seguros. | Los `requirements` usan `>=` (versiones **sin fijar**): fijar versiones exactas; revisar con `pip-audit`/Dependabot; mantener actualizado. | 🔴 versiones sin fijar, sin auditoría |
| 9 | **Página web (`index.html`)** | Entrega por HTTPS desde Render. | Mismo origen que la API (sin CORS ✅); la llave se escribe en un campo `password` y no se almacena ✅; añadir cabeceras de seguridad (CSP, `X-Content-Type-Options`); aviso de que **no es diagnóstico médico**. | ✅ sin CORS/llave guardada · 🔴 sin cabeceras de seguridad |
| 10 | **Kubernetes (kind, local)** | Nada (entorno local, sin proveedor). | Límites de CPU/memoria ✅; sondas *readiness/liveness* ✅; falta `securityContext` (`runAsNonRoot`, `readOnlyRootFilesystem`), `Secret` para `API_KEY` y *NetworkPolicy*. | ✅ límites y sondas · 🔴 sin `securityContext` ni Secret |
| 11 | **Datos de entrada / privacidad** | Render cifra el tráfico (HTTPS) y el disco de la plataforma. | Los datos de entrenamiento son públicos (UCI); pero en `/predict` llegan medidas de tumores: **no guardarlas ni registrarlas**; informar al usuario; no enviar datos reales de pacientes (proyecto educativo). | 🔴 sin política explícita de datos/logs |

---

## 3. Pendientes (en rojo) y principio de seguridad asociado

| 🔴 Pendiente | Principio | Por qué |
|---|---|---|
| Ocultar `/docs` y `/openapi.json` (`MOSTRAR_DOCS=0`) | **Reducir la superficie de ataque / mínima exposición** | Menos información para un atacante sobre la estructura de la API. |
| Rate limiting en `/predict` | **Defensa en profundidad** | Si la llave se filtra o hay abuso, otra capa limita el daño y los costos. |
| 2FA en GitHub y Render; protección de `main` | **Defensa en profundidad / autenticación fuerte** | Una contraseña robada no basta para comprometer el despliegue. |
| Permisos mínimos del `GITHUB_TOKEN` y de los colaboradores | **Mínimo privilegio** | Cada persona o proceso solo puede hacer lo que necesita. |
| Fijar versión/*digest* de la imagen base y de las dependencias; auditar (`pip-audit`, escaneo de imagen) | **Seguridad de la cadena de suministro / defensa en profundidad** | Evita que una actualización maliciosa o vulnerable entre sin revisión. |
| `.dockerignore` (excluir `.git`, `.env`, pruebas) | **Mínimo privilegio / mínima exposición** | La imagen no debe contener archivos que no necesita. |
| Rotación de `API_KEY` y llave larga aleatoria | **Gestión de secretos / mínimo privilegio** | Limita el tiempo de validez de una llave filtrada. |
| Verificar integridad de `modelo.joblib` (cargar solo el propio, hash) | **Confianza cero / defensa en profundidad** | Un *pickle* manipulado puede ejecutar código. |
| `securityContext` y `Secret` en Kubernetes | **Mínimo privilegio** | El contenedor no necesita escribir en disco ni ser root. |
| Cabeceras de seguridad en la web (CSP, etc.) | **Defensa en profundidad** | Capa extra contra inyección de contenido en el navegador. |
| Política de no registrar datos de entrada; aviso médico | **Privacidad por diseño / minimización de datos** | Son datos de salud; recoger y conservar lo mínimo. |

---

## 4. Conclusión

El proveedor (Render, GitHub) asegura la **infraestructura**: red, hardware, HTTPS y aislamiento. A nosotros nos corresponde todo lo que va **encima**: el código, la configuración, los secretos, las dependencias, los accesos y los datos. Ya cubrimos varias bases (usuario no root, API key con comparación en tiempo constante, validación de entrada, perímetro 80/443, límites en Kubernetes). Lo más urgente para el Hito 4 es **ocultar `/docs`, fijar dependencias, activar 2FA, añadir rate limiting y proteger los secretos**.