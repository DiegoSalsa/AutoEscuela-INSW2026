# AutoDrive Academy

Proyecto académico en equipo para coordinar una escuela de conducción con varias sedes. Reúne las reservas de clases, la disponibilidad de instructores y vehículos, el seguimiento de estudiantes y los indicadores de operación en un panel.

## Flujos principales

- Registrar y consultar reservas de clases desde una agenda operativa.
- Consultar el estado de estudiantes, instructores y vehículos.
- Seguir el progreso de los estudiantes y revisar indicadores por sede.
- Actualizar la interfaz mediante eventos de Socket.IO.

## Arquitectura

```mermaid
flowchart TD
    UI[Panel React y Vite] --> API[API Express]
    UI --> EVENTS[Actualizaciones Socket.IO]
    API --> DOMAIN[Servicios de reservas y operación]
    DOMAIN --> DATA[PostgreSQL a través de TypeORM]
    DOMAIN --> EVENTS
```

| Directorio | Responsabilidad |
| --- | --- |
| [`frontend/`](frontend/) | Calendario, paneles operativos y portal del instructor. |
| [`backend/`](backend/) | API, reglas de reservas, acceso a datos y eventos. |
| [`backend/entity/`](backend/entity/) | Modelo de sedes, reservas, usuarios y progreso. |

## Desarrollo local

Ambos directorios incluyen un archivo de bloqueo para npm. El backend necesita una instancia de PostgreSQL. Usa una base de desarrollo aislada, ya que TypeORM sincroniza el esquema al iniciar la aplicación.

Define `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD` y `JWT_SECRET` en el entorno local del backend. Los módulos de correo y archivos tienen variables propias cuando se utilizan esas integraciones.

En la primera terminal, desde el directorio raíz:

```bash
cd backend
npm ci
npm run dev
```

En otra terminal, desde el directorio raíz:

```bash
cd frontend
npm ci
npm start
```

La configuración actual de Vite escucha en el puerto 443 y reenvía `/api` al backend local en el puerto 80. Usa un entorno local con ambos puertos disponibles. Los scripts y la configuración del proyecto definen esta puesta en marcha.

## Alcance

El repositorio conserva la implementación académica del equipo. El frontend ofrece `npm run build` para generar sus archivos de distribución.
