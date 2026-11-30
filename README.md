@'
# Gestor de Inventario Empresarial

API RESTful multi-tenant desarrollada con **FastAPI** para la gestión integral de inventarios empresariales, control de existencias por sucursal, traslados entre sedes, administración de usuarios por roles, reportes operativos y suscripciones mensuales integradas con la pasarela de pagos **Wompi**.

---

## Arquitectura del Proyecto

El sistema sigue una arquitectura en 4 capas con carga dinámica de rutas, respuestas JSON estandarizadas y manejo centralizado de excepciones:

```text
Gestor-de-Inventario-Empresarial/
├── app/
│   ├── api/
│   │   └── routers/         # Endpoints REST (/api/v1/...)
│   ├── core/                # Manejadores de errores, respuestas estándar y loader
│   ├── domain/
│   │   └── entities/        # Entidades de dominio y validaciones Pydantic
│   ├── repositories/        # Persistencia y acceso a datos en memoria / BD
│   └── services/            # Reglas de negocio y casos de uso
├── tests/                   # Suite de pruebas automatizadas (Pytest)
├── .env.example             # Plantilla de variables de entorno
├── main.py                  # Punto de entrada de la aplicación FastAPI
└── requirements.txt         # Dependencias del proyecto
```

---

## Módulos e Historias de Usuario Implementadas (HU-01 a HU-18)

| Módulo | Historias de Usuario | Endpoints Principales |
| :--- | :--- | :--- |
| **Empresas** | **HU-01** Registrar empresa<br>**HU-02** Consultar y actualizar perfil<br>**HU-03** Activar e inactivar empresa | `POST /api/v1/empresas`<br>`GET /api/v1/empresas`<br>`PUT /api/v1/empresas/{id}` |
| **Sucursales** | **HU-04** Registrar, consultar y actualizar sucursales<br>**HU-05** Activar e inactivar sucursal | `POST /api/v1/sucursales`<br>`GET /api/v1/sucursales`<br>`PUT /api/v1/sucursales/{id}` |
| **Productos** | **HU-06** Registrar y actualizar productos por sucursal<br>**HU-07** Consultar y retirar existencias | `POST /api/v1/productos`<br>`GET /api/v1/productos`<br>`PUT /api/v1/productos/{id}` |
| **Traslados** | **HU-08** Buscar stock en otras sucursales<br>**HU-09** Radicar solicitud de traslado<br>**HU-10** Gestionar traslados (aceptar/rechazar) | `GET /api/v1/traslados/disponibilidad`<br>`POST /api/v1/traslados`<br>`PATCH /api/v1/traslados/{id}` |
| **Usuarios** | **HU-11** Iniciar sesión<br>**HU-12** Crear usuario en sucursal<br>**HU-13** Administrar usuarios y roles | `POST /api/v1/usuarios/login`<br>`POST /api/v1/usuarios`<br>`GET /api/v1/usuarios` |
| **Reportes** | **HU-14** Generar reportes de inventario y traslados | `GET /api/v1/reportes/inventario`<br>`GET /api/v1/reportes/traslados` |
| **Suscripciones y Pagos** | **HU-15** Consultar estado de suscripción<br>**HU-16** Pagar suscripción con Wompi<br>**HU-17** Confirmación asíncrona vía webhook HMAC-SHA256<br>**HU-18** Consultar historial de pagos | `GET /api/v1/suscripciones/estado`<br>`POST /api/v1/pagos`<br>`POST /api/v1/webhooks/wompi`<br>`GET /api/v1/pagos` |

---

## Requisitos e Instalación Local

1. **Clonar el repositorio e ingresar al directorio:**
   ```bash
   git clone [https://github.com/Gestor-de-Inventario-Empresarial/Gestor-de-Inventario-Empresarial.git](https://github.com/Gestor-de-Inventario-Empresarial/Gestor-de-Inventario-Empresarial.git)
   cd Gestor-de-Inventario-Empresarial
   ```

2. **Crear y activar el entorno virtual (Python 3.12+):**
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Instalar las dependencias:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configurar variables de entorno:**
   Copia el archivo `.env.example` a `.env`:
   ```powershell
   Copy-Item .env.example .env
   ```

   Variables definidas en `.env.example`:
   ```env
   APP_NAME="Gestor de Inventario Empresarial"
   APP_ENV="development"
   APP_DEBUG="True"
   APP_PORT=8000
   DATABASE_URL="sqlite:///./dev.db"
   SECRET_KEY="cambia-este-valor-en-produccion"
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   ```

---

## Ejecución del Servidor y Documentación Interactiva

Inicia el servidor de desarrollo con **Uvicorn**:

```bash
uvicorn main:app --reload
```

* **API Base:** `http://127.0.0.1:8000`
* **Swagger UI (Documentación interactiva):** `http://127.0.0.1:8000/docs`
* **ReDoc:** `http://127.0.0.1:8000/redoc`

---

## Pruebas Automatizadas

El proyecto cuenta con una suite de **27 pruebas automatizadas** con `pytest` que validan todas las historias de usuario (**HU-01 a HU-18**):

```bash
pytest -v
```

---

## Flujo de Ramas (GitFlow)

* `main`: Código listo para producción.
* `staging`: Entorno de preproducción y validación final.
* `testing`: Integración de pruebas automatizadas y control de calidad.
* `development`: Integración continua de nuevas funcionalidades.
'@ | Set-Content -Path README.md -Encoding UTF8