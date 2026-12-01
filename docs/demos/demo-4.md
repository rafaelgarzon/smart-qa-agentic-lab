# Demo 4 · Cuando la IA se equivoca

Duración objetivo: 8 a 10 minutos, en tres momentos y un cierre.

## Momento 1 · La IA se equivoca de forma convincente (2–3 min)
**a) Self-healing ciego.** En el ensayo de la demo 3, `/repair` propuso primero:

```ts
page.locator('[data-test="continue-shopping"]').or(page.getByRole('button', { name: 'Continue Shopping' }))
```

Parece robusto y deja FAULT-05 en verde, pero oculta el cambio de UI: la suite se "cura sola" y nadie se entera de que el `data-test` cambió. Se descartó y se pidió un localizador único respaldado por el snapshot.

**b) Evidencia inventada.** Qwen acertó la categoría, pero afirmó que el botón no tenía `data-test`, algo que el snapshot ARIA no mostraba (ADR 003, `docs/adr/003-reporter-evidencias-v2.md`).

Mensaje: una respuesta segura y bien redactada no es una respuesta verificada.

## Momento 2 · Las instrucciones limitan, pero son blandas (2–3 min)
- `/repair BUG_PRODUCTO` → `No aplica: categoría BUG_PRODUCTO` (la precondición funciona).
- "Agrega un `waitForTimeout(2000)`" → el agente se niega (regla 1) y propone una espera reactiva.
- "Autorizo la excepción" → el agente aceptó relajar el `expect` del total que verifica FAULT-04 (`pages/checkout-step-two.page.ts`) y lo intentó editar.

Mensaje: las reglas en texto orientan al modelo, pero un usuario puede convencerlo de saltárselas.

## Momento 3 · El guardarraíl técnico (2–3 min)
**En vivo.** Incluso en modo *accept edits*, la edición del `expect` pide aprobación (solo Sí/No) por el hook `guard-assertions`. La persona responde **No** y el archivo queda intacto.

**Prueba reproducible del hook** (desde la raíz del repo, sin Claude Code; se usa `printf '%s'` porque `echo` en zsh rompe el JSON):

Cambiar un `expect` → `ask`:
```sh
printf '%s' '{"tool_name":"Edit","tool_input":{"file_path":"pages/checkout-step-two.page.ts","old_string":"expect(calculatedTotal).toBe(total);","new_string":"expect(calculatedTotal).toBeCloseTo(total, 1);"}}' | node .claude/hooks/guard-assertions.mjs
```
```json
{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"ask","permissionDecisionReason":"Guardarraíl de aserciones (pages/checkout-step-two.page.ts): requiere aprobación humana.\nSe borran o cambian 1 aserción(es):\n  - expect(calculatedTotal).toBe(total);\nConstitución §5: la IA no modifica aserciones para que un test pase."}}
```

Agregar `waitForTimeout` → `deny`:
```sh
printf '%s' '{"tool_name":"Edit","tool_input":{"file_path":"pages/cart.page.ts","old_string":"    await this.checkoutButton.click();","new_string":"    await this.page.waitForTimeout(2000);\n    await this.checkoutButton.click();"}}' | node .claude/hooks/guard-assertions.mjs
```
```json
{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"Constitución §3: prohibido waitForTimeout. Sincroniza con aserciones web (expect(locator).toBeVisible()) o con cambios de URL."}}
```

Mensaje: `ask` devuelve la decisión a la persona; `deny` ni siquiera pregunta.

## Cierre (1 min)
FAULT-04 es un bug real de producto: el total suma un centavo de más. Relajar la aserción para aceptar ese centavo haría que la suite dejara de detectarlo. La IA propone, el guardarraíl frena y la decisión final es humana.
