# AGENTS.md · Taller-Backend

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

Sesión 2 del Taller Proyecto Web: la API en Express que consume el front-end.

Documentación para alumnos: https://taller-threepoints-docs.netlify.app/docs/api/intro

## Estructura

- `api/`: API en Express + TypeScript (`src/components`, `src/routes`, `src/config`; contrato en `swagger.json`)
- `ui/`: cliente en React + Vite + styled-components, con i18n (`src/locales`)

## Comandos

```bash
cd api
npm ci
npm run dev
npm run lint
npm run build
```

```bash
cd ui
npm ci
npm run dev
npm run lint
npm run build
```

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- `main` es el punto de partida de los alumnos y `final_version`, la solución. No mezcles la solución en `main`; los `TODO` son enunciados, no tareas pendientes.
- Los `.env` de este repo están versionados porque son parte del ejercicio: solo pueden llevar valores ficticios. Una credencial real (Atlas, Firebase, tokens) nunca se sube.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
