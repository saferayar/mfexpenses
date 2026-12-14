# mfexpenses - Monolito Laravel vs Microfrontends Single-SPA

Repositorio principal con submódulos Git para demostrar la migración de un monolito PHP/Laravel hacia una arquitectura de microfrontends con **Single-SPA**, **Angular**, **React** y **Go** compartiendo **MySQL**.

## Submódulos incluidos

- `laravel-expenses-app` — Monolito Laravel + MySQL + Docker Compose
- `mftests/expenses-api` — API REST en Go (package-driven architecture)
- `mftests/mf-create-expense` — Microfrontend Angular (Ingresar Gasto)
- `mftests/mf-list-expenses` — Microfrontend React (Listado y Filtro por Fecha)
- `mftests/single-spa-root` — Shell base Single-SPA (SystemJS)

## Clonar con submódulos

```bash
git clone --recurse-submodules https://github.com/saferayar/mfexpenses.git
```

## Levantar con Docker Compose

```bash
cd laravel-expenses-app && docker compose up --build -d
cd ../mftests && docker compose up --build -d
```
