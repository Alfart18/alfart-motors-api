# Alfart Motors API (`alfart-motors-api`)

Backend REST API en **Node.js + Express + PostgreSQL (Sequelize)** para la plataforma de gestión del concesionario automotriz **Concesionario Alfart** ([alfart-motors](https://github.com/Alfart18/alfart-motors)).

---

## Arquitectura y módulos

- **Autos, Accesorios y Repuestos:** `/api/v1/autos`, `/api/v1/accesorios`, `/api/v1/repuestos`
- **Cotizaciones y Clientes:** `/api/v1/cotizacion`, `/api/v1/cliente`
- **Post-Venta y Concesionario:** `/api/v1/postVenta`, `/api/v1/concesionario`
- **Usuarios y Administración:** `/api/v1/usuarios`, `/api/v1/administrador`
- **Validación y Manejo de Errores:** Schemas con **Joi** + errores HTTP estructurados con **`@hapi/boom`**.

---

## Inicio rápido

### 1. Configurar variables de entorno
```bash
cp .env.example .env
```

### 2. Levantar PostgreSQL con Docker
```bash
docker compose up -d
```

### 3. Instalar dependencias e iniciar la API
```bash
npm install
npm run dev
```

La API quedará escuchando en `http://localhost:3500`.
