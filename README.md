# 02-political-parties

Cliente React de votación en tiempo real con gráficas.

## Stack

- Bun
- React 19.2.4
- Vite 8.0.1
- TypeScript 5.9.3
- Chart.js 4.5.1

## Arquitectura

- `WebSocketProvider` → `useParties` interpreta mensajes → UI (react-chartjs-2).
- React Compiler.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/context/` | WebSocketContext |
| `src/hooks/` | useParties |
| `src/pages/ · src/components/` | Home y PartyItem |
| `src/types/` | Mensajes |

## Puesta en marcha

```bash
bun install
bun run dev
```

## Scripts

| Comando | Ejecuta |
|---|---|
| `bun run dev` | `vite` |
| `bun run build` | `tsc -b && vite build` |
| `bun run lint` | `eslint .` |
| `bun run preview` | `vite preview` |

## Notas

- Requiere `Bun-Servers/02-political-parties` (`ws://localhost:3200`).
