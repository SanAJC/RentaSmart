# 🏠 RentaSmart

**RentaSmart** es una plataforma web completa para la gestión de arrendamientos inmobiliarios, diseñada para conectar arrendadores, arrendatarios y prestadores de servicios en un ecosistema digital integral.

![Version](https://img.shields.io/badge/version-0.0.0-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![React](https://img.shields.io/badge/React-19.1.0-61DAFB?logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8.3-3178C6?logo=typescript)
![Vite](https://img.shields.io/badge/Vite-6.3.5-646CFF?logo=vite)

---

## 📋 Tabla de Contenidos

- [Características Principales](#-características-principales)
- [Tecnologías Utilizadas](#-tecnologías-utilizadas)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación](#-instalación)
- [Configuración](#-configuración)
- [Scripts Disponibles](#-scripts-disponibles)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Arquitectura](#-arquitectura)
- [Módulos y Funcionalidades](#-módulos-y-funcionalidades)
- [Tipos de Usuario](#-tipos-de-usuario)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)

---

## ✨ Características Principales

### 🏘️ Gestión de Inmuebles
- **Publicación de propiedades**: Apartamentos, casas y habitaciones
- **Búsqueda avanzada**: Filtros por ciudad, tipo, precio, habitaciones y más
- **Multimedia rica**: Imágenes, videos y tours 360°
- **Geolocalización**: Integración con Google Maps para ubicación precisa
- **Sistema de favoritos**: Guarda tus publicaciones preferidas

### 📝 Sistema de Contratos
- **Gestión digital de contratos**: Creación, edición y visualización de contratos
- **Firmas digitales**: Para arrendadores y arrendatarios
- **Seguimiento de estados**: Pendiente, activo, finalizado o cancelado
- **Almacenamiento seguro**: Documentos PDF en Supabase Storage
- **Términos personalizables**: Cláusulas especiales y condiciones específicas

### 💬 Comunicación
- **Sistema de mensajería**: Chat en tiempo real entre usuarios
- **Notificaciones**: Alertas para pagos, contratos, servicios y mensajes
- **Gestión de chats**: Estados activo, archivado y bloqueado

### 💰 Control Financiero
- **Registro de pagos**: Arriendo, depósitos, servicios y mantenimiento
- **Múltiples métodos de pago**: Efectivo, transferencia, tarjeta, PayPal
- **Comprobantes digitales**: Almacenamiento de recibos
- **Reportes financieros**: Análisis de ingresos, egresos y balance

### 🛠️ Servicios Adicionales
- **Marketplace de servicios**: Limpieza, mantenimiento, plomería, electricidad, etc.
- **Solicitud de servicios**: Programación y seguimiento de trabajos
- **Calificaciones**: Sistema de reseñas para servicios y propiedades
- **Reportes de mantenimiento**: Gestión de incidencias y reparaciones

### 👨‍💼 Panel de Administración
- **Dashboard analítico**: Con gráficas y estadísticas (MUI Charts)
- **Gestión de usuarios**: Control de roles y permisos
- **Gestión de publicaciones**: Moderación y administración de contenido
- **Gestión de contratos**: Supervisión de contratos activos
- **Gestión de servicios**: Administración de prestadores y solicitudes
- **Sistema de mensajes**: Monitoreo de comunicaciones

---

## 🛠️ Tecnologías Utilizadas

### Frontend Core
- **React 19.1.0** - Biblioteca principal para UI
- **TypeScript 5.8.3** - Tipado estático
- **Vite 6.3.5** - Build tool y dev server ultra-rápido

### UI Framework & Styling
- **Material-UI (MUI) 7.2.0** - Componentes UI profesionales
  - `@mui/material` - Componentes base
  - `@mui/icons-material` - Iconografía
  - `@mui/x-charts` - Gráficas y visualizaciones
- **Tailwind CSS 4.1.11** - Utility-first CSS framework
- **Styled Components 6.1.19** - CSS-in-JS
- **Emotion** - Librería de estilos para MUI

### Routing & State
- **React Router DOM 7.6.3** - Navegación y enrutamiento
- **Context API** - Gestión de estado global

### Backend & Database
- **Supabase 2.90.0** - Backend as a Service
  - Autenticación
  - Base de datos PostgreSQL
  - Storage para archivos
  - Real-time subscriptions

### Maps & Geolocation
- **Google Maps API (@react-google-maps/api 2.20.8)** - Mapas interactivos y geolocalización

### Utilities
- **Axios 1.13.2** - Cliente HTTP
- **js-cookie 3.0.5** - Gestión de cookies
- **Lucide React 0.525.0** - Librería de iconos moderna
- **Embla Carousel 8.6.0** - Carrusel responsive
- **clsx & tailwind-merge** - Utilidades para clases CSS
- **class-variance-authority** - Variantes de componentes

### Development Tools
- **ESLint 9.25.0** - Linter de código
- **TypeScript ESLint** - Reglas de linting para TypeScript
- **Vite Plugin React SWC** - Compilación ultra-rápida

---

## 📦 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Node.js** >= 18.0.0
- **npm** >= 9.0.0 o **yarn** >= 1.22.0
- **Git** para control de versiones

Servicios externos necesarios:
- Cuenta en **Supabase** (para backend y storage)
- API Key de **Google Maps** (para geolocalización)

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/tu-usuario/RentaSmart.git
cd RentaSmart
```

### 2. Instalar dependencias

```bash
npm install
```

O con yarn:

```bash
yarn install
```

---

## ⚙️ Configuración

### Variables de Entorno

Crea un archivo `.env` en la raíz del proyecto con las siguientes variables:

```env
# Supabase Configuration
VITE_SUPABASE_URL=tu_supabase_project_url
VITE_SUPABASE_ANON_KEY=tu_supabase_anon_key

# Google Maps API
VITE_GOOGLE_MAPS_API_KEY=tu_google_maps_api_key

# Backend API (si aplica)
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

### Configuración de Supabase

1. Crea un proyecto en [Supabase](https://supabase.com)
2. Configura las tablas según el esquema en `src/types/entities.ts`
3. Configura las políticas de seguridad (RLS)
4. Crea un bucket de storage para documentos y multimedia

---

## 📜 Scripts Disponibles

```bash
# Servidor de desarrollo
npm run dev

# Compilar para producción
npm run build

# Previsualizar build de producción
npm run preview

# Ejecutar linter
npm run lint
```

---

## 📁 Estructura del Proyecto

```
RentaSmart/
├── public/                # Archivos estáticos
├── src/
│   ├── admin/            # Módulo de administración
│   │   ├── components/   # Componentes del admin
│   │   ├── hooks/        # Hooks personalizados del admin
│   │   └── pages/        # Páginas del panel admin
│   │       ├── HomeDash.tsx
│   │       ├── PublicationDash.tsx
│   │       ├── ContratoDash.tsx
│   │       ├── MensajesDash.tsx
│   │       ├── ServiciosDash.tsx
│   │       ├── UsuarioDash.tsx
│   │       └── ServiciosAdminDash.tsx
│   ├── assets/           # Recursos (imágenes, fuentes, etc.)
│   ├── components/       # Componentes reutilizables
│   │   └── ProtectedRoute.tsx
│   ├── context/          # Contextos de React
│   ├── hooks/            # Hooks personalizados
│   ├── lib/              # Utilidades y configuraciones
│   ├── pages/            # Páginas públicas
│   │   ├── Home.tsx
│   │   ├── Publications.tsx
│   │   └── Publication.tsx
│   ├── routes/           # Configuración de rutas
│   │   └── AppsRouter.tsx
│   ├── types/            # Definiciones de TypeScript
│   │   ├── entities.ts   # Entidades del dominio
│   │   └── index.ts
│   ├── App.tsx           # Componente raíz
│   ├── main.tsx          # Punto de entrada
│   └── index.css         # Estilos globales
├── .env                  # Variables de entorno (no versionado)
├── .gitignore
├── components.json       # Configuración de componentes
├── eslint.config.js      # Configuración de ESLint
├── index.html
├── package.json
├── tsconfig.json         # Configuración de TypeScript
├── vite.config.ts        # Configuración de Vite
└── README.md
```

---

## 🏗️ Arquitectura

### Patrón de Diseño

El proyecto sigue una arquitectura **Component-Based** con **separación de responsabilidades**:

- **Components**: Componentes UI reutilizables y presentacionales
- **Pages**: Componentes de nivel superior que representan rutas
- **Hooks**: Lógica de negocio y estado reutilizable
- **Context**: Estado global compartido entre componentes
- **Types**: Definiciones de tipos TypeScript para type-safety
- **Routes**: Configuración centralizada de rutas y protección
