# mftests - Arquitectura Microfrontends con Single-SPA + Go API

Este directorio contiene la evolución modular del monolito Laravel hacia microfrontends independientes compartiendo la misma base de datos MySQL (`expenses_db`):

1. **`expenses-api/`** (Go REST API - Puerto `8080`)
2. **`mf-create-expense/`** (Microfrontend Angular - Puerto `4201`)
3. **`mf-list-expenses/`** (Microfrontend React - Puerto `4202`)
4. **`single-spa-root/`** (Base Single-SPA - Puerto `9000`)

## Cómo levantar

1. Asegúrate de haber levantado primero el entorno base (`laravel-expenses-app`) para que MySQL y la red `expenses-shared-net` estén activos:
   ```bash
   cd ../laravel-expenses-app
   docker compose up --build -d
   ```
2. Levanta los microservicios y microfrontends de `mftests`:
   ```bash
   cd ../mftests
   docker compose up --build -d
   ```
3. Abre **http://localhost:9000** en tu navegador.
