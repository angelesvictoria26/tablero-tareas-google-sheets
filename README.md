# Portfolio · Angeles Barga

**[Ver el caso de estudio →](https://angelesvictoria26.github.io/tablero/)**  ·  [English version](https://angelesvictoria26.github.io/tablero/#en)

## Tablero de tareas · Barga y Asoc.

Sistema de gestión de tareas para Barga y Asoc., una inmobiliaria familiar con tres socios. El equipo estima con *story points*; el socio director ve días, fechas de entrega en rango y un semáforo. Los mismos datos, leídos de dos maneras.

**Rol:** Directora de Marketing y Operaciones · **Herramientas:** Google Sheets, Apps Script · **Año:** 2026

### Cómo funciona

1. **Tarea:** qué hay que hacer, quién, para cuándo y con qué prioridad.
2. **Puntos:** estimación con la escala de Fibonacci (½, 1, 2, 3, 5, 8, 13).
3. **Días:** puntos ÷ puntos por día ÷ dedicación de cada persona = días hábiles.
4. **Entrega:** rango de fechas, de lo más probable a lo más tarde (× 1,5).
5. **Semáforo:** atrasada, bloqueada, en riesgo o en tiempo, según la fecha límite.

El panel del director es una sola consulta `QUERY` sobre la hoja de tareas, ordenada por gravedad. Cada lunes, un script de Apps Script le manda al director un resumen por mail.

### Qué hay en este repositorio

| Archivo | Qué es |
|---|---|
| `tablero/index.html` | El caso de estudio, con una demo interactiva del panel (datos de ejemplo). |
| `index.html` | Portada que redirige al caso de estudio. |

La página es HTML, CSS y JavaScript sin dependencias. Los datos de la demo son de ejemplo y no salen del tablero real.

---

## Task board · Barga y Asoc. (English)

A task management system for Barga y Asoc., a family-run real estate firm with three partners. The team estimates in story points; the managing partner sees days, delivery ranges and a traffic light. Same data, read two ways. Built with Google Sheets and Apps Script, including an automatic weekly email digest for the director.

**[See the case study →](https://angelesvictoria26.github.io/tablero/#en)**
