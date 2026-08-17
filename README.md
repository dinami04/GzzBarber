# GZZ Barber Shop — Sistema de citas

Sitio web y panel de administración para **GZZ Barber Shop**: los clientes ven los
servicios y precios, reservan su cita en línea y confirman por WhatsApp. El dueño
administra citas, clientes, precios y horarios desde un panel privado.

## ¿Qué incluye?

- **Página pública** (`/`) con el menú real de servicios y precios.
- **Reservación de citas** (`/reservar`): elegir servicio → fecha y hora disponible
  → datos del cliente → confirmación por WhatsApp (se abre un link a `wa.me` con el
  mensaje ya escrito).
- **Panel de administración** (`/admin`, protegido con contraseña):
  - Resumen con estadísticas del negocio.
  - Gestión de citas: confirmar, cancelar, marcar como completada, eliminar.
  - Lista de clientes (se registran automáticamente al reservar).
  - Edición de precios y duración de cada servicio.
  - Configuración del número de WhatsApp, horario y días cerrados.
- Base de datos **SQLite** local (archivo `data/gzz.db`) usando el módulo
  `node:sqlite` que ya trae Node.js — **no requiere compilar nada ni instalar
  Visual Studio / build tools**, a diferencia de librerías como `better-sqlite3`.

## Requisitos

- Node.js 22.5 o superior (idealmente 22.13+ o 24, donde `node:sqlite` no necesita
  ninguna bandera especial)
- npm

Al correr el proyecto vas a ver un aviso como `ExperimentalWarning: SQLite is an
experimental feature` en la consola — es normal, es solo un aviso de Node.js y no
afecta el funcionamiento.

## Instalación local

```bash
npm install
cp .env.example .env.local
```

Edita `.env.local` y cambia `ADMIN_PASSWORD` y `SESSION_SECRET` por valores propios.

```bash
npm run dev
```

Abre http://localhost:3000 para el sitio público y http://localhost:3000/admin para
el panel (la contraseña es la que pusiste en `ADMIN_PASSWORD`).

La primera vez que corre el proyecto se crea automáticamente `data/gzz.db` con el
catálogo de servicios ya cargado (los precios de la foto del cartel).

## Configurar el número de WhatsApp

Ve a **Panel de administración → Configuración** y pon el número real del negocio
(código de país + número, sin espacios ni `+`, ejemplo `528112345678`). Ese número
es al que llega la confirmación cuando un cliente reserva.

## Scripts

```bash
npm run dev     # servidor de desarrollo
npm run build   # build de producción
npm run start   # servidor de producción (después de build)
npm run lint    # revisar el código
```

## Despliegue

Este proyecto usa SQLite con almacenamiento en disco, así que necesita un servidor
con **sistema de archivos persistente** (no funciona en plataformas 100% serverless
como Vercel sin cambios, porque ahí el disco se reinicia en cada despliegue).
Opciones recomendadas, todas con capa gratuita:

- **Railway** (railway.app) — conecta el repo de GitHub y listo, con volumen persistente.
- **Render** (render.com) — Web Service + disco persistente.
- Un VPS económico (DigitalOcean, Hetzner) con PM2 o Docker.

Pasos generales en cualquiera de esas plataformas:

1. Conecta el repositorio de GitHub.
2. Configura las variables de entorno `ADMIN_PASSWORD` y `SESSION_SECRET`.
3. Build command: `npm run build` — Start command: `npm run start`.
4. Asegúrate de que la carpeta `data/` persista entre despliegues (volumen).

Para una vista previa rápida sin preocuparte por persistencia, Vercel también
funciona bien — solo ten en cuenta que los datos capturados (citas, clientes) no
sobreviven entre despliegues.

## Estructura del proyecto

```
src/
  app/
    page.tsx              # landing page
    reservar/               # flujo de reserva de citas
    admin/                   # panel de administración (protegido)
    api/                     # endpoints (citas, clientes, servicios, auth)
  components/                # UI reutilizable
  lib/
    db.ts                    # conexión SQLite (node:sqlite) + esquema + datos iniciales
    data.ts                  # consultas a la base de datos
    availability.ts          # cálculo de horarios disponibles
    whatsapp.ts               # generación de links de WhatsApp
    auth.ts                   # sesión del panel de administración
```

---

Desarrollado a la medida para GZZ Barber Shop.
