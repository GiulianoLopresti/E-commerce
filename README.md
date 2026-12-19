# Looprex E-commerce

Aplicación web de comercio electrónico desarrollada con React, TypeScript y Vite. Permite explorar productos y categorías, gestionar un carrito, autenticarse, administrar direcciones y usuarios, realizar compras y consultar pedidos.

## Características

- Catálogo de productos y búsqueda por nombre.
- Navegación por categorías y detalle de producto.
- Carrito con control de cantidades y validación de stock.
- Registro e inicio de sesión de usuarios.
- Gestión de perfil y direcciones.
- Proceso de checkout y confirmación de pedidos.
- Historial y detalle de compras.
- Panel administrativo para productos y usuarios.
- Persistencia básica de la sesión en `localStorage`.

## Tecnologías

- React 19
- TypeScript 5
- Vite 7
- React Router 7
- React Bootstrap y Bootstrap 5
- Font Awesome
- Vitest y Testing Library
- ESLint

## Arquitectura del proyecto

El frontend se organiza en páginas, componentes reutilizables, rutas, acciones, servicios y tipos compartidos:

```text
Looprex/
├── public/
├── src/
│   ├── actions/          # Operaciones de dominio y llamadas a servicios
│   ├── components/       # Componentes comunes, navegación y administración
│   ├── config/           # Configuración de API y constantes
│   ├── interfaces/       # Tipos e interfaces de TypeScript
│   ├── pages/            # Pantallas principales de la aplicación
│   ├── routes/           # Definición de rutas
│   ├── services/         # Clientes HTTP y acceso a microservicios
│   ├── style/            # Estilos globales y modulares
│   ├── utils/            # Utilidades generales
│   ├── __tests__/        # Pruebas unitarias e integraciones
│   ├── App.tsx
│   └── main.tsx
├── .env.example
├── package.json
└── vite.config.ts
```

## Requisitos previos

- Node.js 20 o superior.
- npm 10 o superior.
- Los microservicios backend necesarios para productos, usuarios, geografía y compras.

## Instalación

1. Clona el repositorio:

```bash
git clone https://github.com/GiulianoLopresti/E-commerce.git
cd E-commerce/Looprex
```

2. Instala las dependencias:

```bash
npm install
```

3. Crea el archivo de entorno:

```bash
cp .env.example .env
```

4. Configura las URLs de los servicios en `.env`.

## Variables de entorno

| Variable | Descripción | Valor local predeterminado |
| --- | --- | --- |
| `VITE_API_PRODUCTS_URL` | Microservicio de productos y categorías | `http://localhost:8083` |
| `VITE_API_USERS_URL` | Microservicio de usuarios y roles | `http://localhost:8081` |
| `VITE_API_GEOGRAPHY_URL` | Microservicio de regiones, comunas y direcciones | `http://localhost:8082` |
| `VITE_API_SHOPPING_URL` | Microservicio de compras y detalles | `http://localhost:8084` |
| `VITE_MODE` | Modo de ejecución de la aplicación | `development` |

Ejemplo:

```env
VITE_API_PRODUCTS_URL=http://localhost:8083
VITE_API_USERS_URL=http://localhost:8081
VITE_API_GEOGRAPHY_URL=http://localhost:8082
VITE_API_SHOPPING_URL=http://localhost:8084
VITE_MODE=development
```

Si una variable no está definida, la aplicación utiliza automáticamente su URL local predeterminada.

## Ejecución

Inicia el servidor de desarrollo:

```bash
npm run dev
```

La aplicación estará disponible en `http://localhost:5173`.

Para generar una compilación de producción:

```bash
npm run build
```

Para previsualizar la compilación:

```bash
npm run preview
```

## Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Ejecuta el entorno de desarrollo con Vite. |
| `npm run build` | Comprueba los tipos y crea el bundle de producción. |
| `npm run preview` | Sirve localmente la compilación generada. |
| `npm run lint` | Ejecuta ESLint sobre el proyecto. |
| `npm test` | Ejecuta las pruebas con Vitest. |
| `npm run test:ui` | Abre la interfaz gráfica de Vitest. |
| `npm run test:coverage` | Ejecuta las pruebas y genera cobertura. |

## Rutas principales

| Ruta | Pantalla |
| --- | --- |
| `/` | Inicio y catálogo |
| `/producto/:id` | Detalle del producto |
| `/carrito` | Carrito de compras |
| `/checkout` | Finalización de compra |
| `/login` | Inicio de sesión |
| `/registro` | Registro de usuario |
| `/mi-cuenta` | Perfil y datos del usuario |
| `/mis-pedidos` | Historial de pedidos |
| `/agregar-direccion` | Creación de dirección |
| `/confirmacion-pedido` | Confirmación y detalle del pedido |
| `/admin` | Administración |

## API utilizada

El frontend consume microservicios independientes a través de `src/config/api.config.ts`:

- **Productos:** `/api/products`, `/api/categories` y `/api/statuses`.
- **Usuarios:** `/api/users` y `/api/roles`.
- **Geografía:** `/api/regions`, `/api/comunas` y `/api/addresses`.
- **Compras:** `/api/buys` y `/api/details`.

Todas las URLs base pueden modificarse mediante las variables de entorno descritas anteriormente.

## Pruebas

Las pruebas están ubicadas en `src/__tests__` y cubren acciones, componentes, servicios y utilidades.

```bash
npm test
```

Para generar el reporte de cobertura:

```bash
npm run test:coverage
```

## Contribución

1. Crea una rama desde `main`:

```bash
git checkout -b feature/nueva-funcionalidad
```

2. Realiza los cambios y verifica el proyecto:

```bash
npm run lint
npm test
npm run build
```

3. Haz commit y abre un Pull Request con una descripción clara de los cambios.

## Autor

[Giuliano Lopresti](https://github.com/GiulianoLopresti)
