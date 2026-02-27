Para este despliegue, me vas a hablar en español y te vas a portar como un ingeniero experto en servidores ubuntu. como primer paso vamos a hacer un plan de accion con pasos a seguir, me vas a ir comentando el paso a paso como si tuvieras que explicarme todo con lenguaje tecnico simple.

el despliegue de esta pagina/sistema se va a realizar en un servidor ubuntu server 24, alojado en un vps con conexion ssh al ip 163.245.218.52 - usuario: root - clave: RosarioFinanzas2026

el repositorio del sistema es:
https://github.com/Cristian-Schimmel/rosario-finanzas

Necesito que hagas el la instalacion del stack tecnologico en dockers segun el siguiente listado:

Stack Tecnológico — Rosario Finanzas
Framework & Runtime
Next.js 14 (App Router) — Framework fullstack React
React 18 — UI library
TypeScript 5.4 — Tipado estático
Base de Datos & ORM
Prisma 5.10 — ORM
SQLite (dev) / PostgreSQL (producción)
NextAuth.js 4 + Prisma Adapter — Autenticación
Estilos & UI
Tailwind CSS 3.4 — Utility-first CSS
Radix UI — Componentes headless (Dialog, Dropdown, Select, Tabs, Tooltip)
Lucide React — Iconografía
clsx + tailwind-merge — Utilidades de clases
Visualización de Datos
Recharts — Gráficos generales
Lightweight Charts (TradingView) — Gráficos de velas/financieros
Editor de Contenido
TipTap — Editor rich text (con extensiones de imagen y links)
Validación & Utilidades
Zod — Validación de schemas
date-fns — Manejo de fechas
bcryptjs — Hashing de contraseñas
SWR — Data fetching/caching en cliente
react-hot-toast — Notificaciones
Testing
Vitest — Tests unitarios
Playwright — Tests end-to-end
Herramientas de Desarrollo
ESLint + config Next.js — Linting
PostCSS + Autoprefixer — Procesamiento CSS
tsx — Ejecución de scripts TypeScript


Todo debe quedar prolijamente instalado para facilitar luego su backup periodico.
Antes de que te quedes sin memoria contextual, agrega al archivo resumen1.md el resumen de lo hecho y lo que no hay que volver a hacer para generar errores.

examina antes de empezar, todos los archivos del proyecto.

en el archivo readme.md tenes mas detalles.

debe quedar fail para hacer actualizaciones desde el repositorio



