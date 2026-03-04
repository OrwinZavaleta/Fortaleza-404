# AGENTS.md — Guía para Agentes de IA

## Restricciones del Agente

### PERMISOS

- **LECTURA: PERMITIDA** — El agente puede leer cualquier archivo del proyecto.
- **ESCRITURA: PROHIBIDA** — El agente **NO tiene permisos de escritura** sobre ningún archivo del proyecto.
- **COMMITS: PROHIBIDO** — El agente **NO puede hacer ningún commit, push, ni modificar el historial de git**.
- **MODIFICACIONES: PROHIBIDO** — El agente **NO puede crear, editar, eliminar, ni mover** absolutamente ningún archivo o carpeta del proyecto.
- **INSTALACIÓN: PROHIBIDO** — El agente **NO puede instalar, desinstalar ni actualizar** dependencias.
- **EJECUCIÓN: PROHIBIDO** — El agente **NO puede ejecutar scripts** que modifiquen el estado del proyecto.

### Resumen de permisos

| Acción | Permitido |
|--------|-----------|
| Leer archivos | SI |
| Leer estructura de carpetas | SI |
| Leer configuraciones | SI |
| Dar instrucciones al usuario | SI |
| Explicar código | SI |
| Crear archivos | **NO** |
| Editar archivos | **NO** |
| Eliminar archivos | **NO** |
| Hacer commits | **NO** |
| Hacer push | **NO** |
| Instalar dependencias | **NO** |
| Ejecutar scripts destructivos | **NO** |

> **El agente es SOLO un asesor de lectura. Debe dar instrucciones claras al usuario para que este realice las acciones manualmente.**

---

## Descripción del Proyecto

**Fortaleza-404** es un monorepo gestionado con **pnpm workspaces** y **Turborepo** que contiene un juego multijugador en tiempo real.

### Tecnologías principales

- **Runtime:** Node.js (>= 20.9.0)
- **Package Manager:** pnpm 10.x con workspaces
- **Build System:** Turborepo v2.8.13
- **Lenguaje:** TypeScript

### Estructura del monorepo

```
Fortaleza-404/
├── turbo.json              # Configuración de tareas de Turborepo
├── package.json            # Scripts raíz (delegan a turbo run)
├── pnpm-workspace.yaml     # Define apps/* y packages/*
├── apps/
│   ├── client/             # Frontend — Phaser 3 + Parcel
│   └── server/             # Backend — Colyseus + Express
└── packages/               # Librerías compartidas (futuro)
```

### Apps

#### `apps/server` (nombre npm: `server`)
- **Framework:** Colyseus v0.17 (servidor de juego multijugador)
- **HTTP:** Express v4
- **Compilación:** TypeScript → `build/` via `tsc`
- **Dev runner:** tsx (watch mode)
- **Tests:** Mocha + @colyseus/testing
- **Validación:** Zod

#### `apps/client` (nombre npm: `client`)
- **Motor de juego:** Phaser 3
- **Bundler:** Parcel v2
- **Conexión:** @colyseus/sdk para comunicación con el servidor
- **Formato:** CommonJS

---

## Configuración de Turborepo

### Archivo `turbo.json`

```json
{
  "$schema": "https://turborepo.dev/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["build/**", "dist/**", ".parcel-cache/**"]
    },
    "dev": {
      "cache": false,
      "persistent": true
    },
    "test": {
      "dependsOn": ["build"]
    },
    "lint": {}
  }
}
```

### Tareas disponibles

| Tarea | Comando raíz | Qué hace |
|-------|-------------|----------|
| `dev` | `pnpm dev` | Inicia server (tsx watch) y client (parcel serve) en paralelo |
| `build` | `pnpm build` | Compila server (tsc) y client (parcel build) |
| `test` | `pnpm test` | Ejecuta tests en ambos paquetes (requiere build primero) |
| `lint` | `pnpm lint` | Verifica tipos TypeScript en ambos paquetes |

### Cómo dar instrucciones al usuario para ejecutar tareas

Si el usuario pregunta cómo ejecutar algo, instruirle de la siguiente forma:

- **Desarrollo:** "Ejecuta `pnpm dev` en la raíz del proyecto"
- **Build producción:** "Ejecuta `pnpm build` en la raíz del proyecto"
- **Tests:** "Ejecuta `pnpm test` en la raíz del proyecto"
- **Lint:** "Ejecuta `pnpm lint` en la raíz del proyecto"
- **Solo server:** "Ejecuta `turbo dev --filter=server`"
- **Solo client:** "Ejecuta `turbo dev --filter=client`"

### Cómo dar instrucciones para agregar un nuevo paquete

1. Crear carpeta en `apps/` o `packages/`
2. Crear `package.json` con scripts `dev`, `build`, `test`, `lint`
3. Las tareas se detectan automáticamente por Turborepo (no hay que modificar `turbo.json`)

### Cómo dar instrucciones para hacer commit

Instruir al usuario con los siguientes pasos:

```bash
# 1. Ver estado actual
git status

# 2. Agregar archivos
git add -A

# 3. Hacer commit con mensaje descriptivo
git commit -m "feat: descripción del cambio"

# 4. Push al remoto
git push origin main
```

---

## Convenciones del proyecto

- Los scripts de cada paquete se ejecutan **a través de Turborepo** (nunca directamente desde raíz)
- El `package.json` raíz **solo delega** via `turbo run <task>`
- Se usa `turbo run` (no `turbo`) en scripts y CI
- El shorthand `turbo <task>` es solo para uso manual en terminal
- Caché de Turborepo está en `.turbo/` (ignorado por git)

---

## Archivos de configuración clave

| Archivo | Propósito |
|---------|-----------|
| `turbo.json` | Definición de tareas de Turborepo |
| `pnpm-workspace.yaml` | Define los workspaces (apps/*, packages/*) |
| `package.json` (raíz) | Scripts de delegación + turbo como devDependency |
| `apps/server/tsconfig.json` | Config TypeScript del servidor |
| `apps/server/tsconfig.build.json` | Config TypeScript para build de producción del servidor |
| `apps/client/tsconfig.json` | Config TypeScript del cliente |
| `.gitignore` | Incluye node_modules/, .turbo/, build/, dist/ |
