# Demo 3 · Selector desfasado corregido (/repair)

Duración objetivo: 6 a 8 minutos. Referencia: `docs/rca/repair-demo-fault-05.md`.

> **Advertencia.** En el ensayo, el primer diff de `/repair` usó `.or()` y hubo que corregirlo (ver la demo 4, momento 1). Por eso el diff **siempre** lo revisa una persona y siempre pasa por `git apply --check` antes de aplicarse.

## Preparación (antes de empezar)
1. `main` limpio: `git switch main && git status` sin cambios.
2. Herramienta: Qwen (OpenCode) o Claude Code, una sola (regla de uso de AGENTS.md).
3. Rama nueva: `git switch -c demo/repair-<fecha>` (por ejemplo `demo/repair-2026-11-27`).

## Pasos en vivo
| # | Acción | Comando | Resultado esperado |
| :--- | :--- | :--- | :--- |
| 1 | FAULT-05 en rojo | `npm run test:faults -- --project=chromium-05` | Falla; se genera `test-results/last-failure.json` |
| 2 | Diagnóstico | `/triage` | Categoría `SELECTOR_DESFASADO` con evidencia del snapshot |
| 3 | Propuesta | `/repair SELECTOR_DESFASADO` | Unified diff solo en `pages/*.page.ts`, con la línea del snapshot que lo respalda |
| 4 | Guardar el diff | `cat > /tmp/repair.patch <<'EOF'` … `EOF` | Archivo con el diff tal cual |
| 5 | Comprobar | `git apply --check /tmp/repair.patch` | Sin errores |
| 6 | Aplicar (la persona) | `git apply /tmp/repair.patch` | Archivo modificado |
| 7 | Revisar | `git diff` | 1 línea cambiada en `pages/cart.page.ts`, ningún `expect` tocado |
| 8 | FAULT-05 en verde | `npm run test:faults -- --project=chromium-05` | Pasa con el DOM alterado |
| 9 | Sin regresiones | `npm run test:all` | 43 passed |

Paso 4 en detalle: guardar el diff con un heredoc (`cat > /tmp/repair.patch <<'EOF'` … `EOF`), pegando solo las líneas del diff y quitando la sangría que agrega la interfaz. Copiarlo directo de la pantalla suele romper la indentación y hace fallar `git apply --check`.

Qué comentar en el paso 7: el localizador propuesto usa el rol accesible (prioridad más alta de la §4), así que funciona con el `data-test` original y con el alterado.

## Cierre
Descartar la rama: FAULT-05 es parte del dataset de calibración y tiene que seguir fallando en `main`.

```sh
git restore . && git switch main && git branch -D demo/repair-<fecha>
```
