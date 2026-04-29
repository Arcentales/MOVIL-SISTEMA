# 👥 Sistema de Registro de Clientes - Premium Edition

Este es un sistema moderno y elegante para la gestión de clientes, diseñado para ser rápido, seguro y visualmente impactante, combinando un esquema "Navy/Teal" y Glassmorphism para ofrecer una experiencia Enterprise.

## 🚀 Tecnologías Utilizadas

- **Framework**: [Astro 6+](https://astro.build/)
- **Estilos**: CSS Vanilla (Diseño Premium, Glassmorphism, UI Navy-Teal, Dark Mode)
- **Base de Datos & Auth**: [Supabase](https://supabase.com/) / `localStorage` (como fallback en desarrollo)
- **Tipado Fuerte**: **TypeScript** (Verificación estricta en todo el proyecto)
- **Iconografía**: SVG Vectoriales y Emojis Modernos

## ✨ Características Principales

- **Dashboard Interactivo y Analítico**: Tarjetas de estadísticas en tiempo real que calculan automáticamente el "Total de Clientes" y los clientes "Atendidos".
- **Sistema de Gestión de Detalles (Popup/Modal)**:
  - Botón **Ver Detalles** integrado en la tabla.
  - Al hacer clic, abre una ventana modal elegante con fondo difuminado (estilo cristal) que muestra el perfil completo del cliente: **Nombre, DNI, Teléfono de Contacto, Fecha de Registro y Estado**.
- **Gestión de Estados Inteligente**: 
  - ✅ **Atendido**: Cliente procesado con éxito.
  - ❌ **No quiere**: Cliente que declinó la campaña.
  - ⚠️ **Sin campaña**: Cliente pendiente de contacto.
- **Diseño Premium**: Interfaz fluida, tipografía moderna (`Outfit` e `Inter`), animaciones suaves (hover en botones y filas), e interacciones refinadas.
- **Buscador Inteligente**: Filtra clientes por DNI o Nombre al instante de teclear.

## 🛠️ Configuración Inicial

1. **Instalar Dependencias**:
   Asegúrate de contar con Node.js v22 o superior y ejecuta:
   ```bash
   npm install
   ```

2. **Configurar Variables de Entorno**:
   Renombra el archivo `.env.example` a `.env` y añade tus credenciales de Supabase:
   ```env
   SUPABASE_URL=https://tu-proyecto.supabase.co
   SUPABASE_ANON_KEY=tu-anon-key
   ```

3. **Iniciar en Desarrollo**:
   ```bash
   npm run dev
   ```
   *El servidor se abrirá típicamente en `http://localhost:4321` o `4322` si está ocupado.*

4. **Validación TypeScript**:
   Este proyecto implementa validación estricta de tipos. Para revisar que no haya errores de sintaxis o tipo, puedes correr:
   ```bash
   npx astro check
   ```

## 📁 Estructura del Proyecto

- `src/pages/`: Contiene las rutas del sistema (Dashboard: `index.astro`, Login: `login/index.astro`, Registro: `nuevo-cliente.astro`).
- `src/components/`: Componentes reutilizables con alta modularidad como el `StatusBadge`.
- `src/styles/global.css`: El corazón visual del sistema. Contiene el sistema de diseño global, variables premium Navy-Teal y efectos Glassmorphism.
- `src/lib/`: Configuración e inicialización de la conexión con Supabase.

---
Desarrollado con ❤️ para llevar tu gestión de clientes a un nivel empresarial superior.
