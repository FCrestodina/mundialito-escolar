# DESIGN.md — mundialito-escolar

Todavía no hay un sistema de diseño escrito para este repo: por ahora solo las reglas de uso y la deuda medida. **Tokens:** las variables `:root` de `index.html:12-19` (`--blue`, `--green`, `--border`, `--t1`…).

## Reglas de UI (nota `buenas-practicas-ui` del vault)

> Agregado el 2026-10-08. Es criterio de uso, vale para cualquier look: el look sale de los tokens de arriba (y del DESIGN.md que se escriba). Lo que el repo rompe hoy está abajo, en "Deuda medida": no se suma deuda nueva de ese tipo y, al tocar una de esas pantallas, se corrige ahí mismo.

- **Un solo botón Primary por vista**; el resto Secondary (contorno), Ghost o Link. Repetir el *mismo* CTA en el hero y en el cierre de una landing larga no cuenta: es una sola acción.
- **Nunca `outline: none` sin foco visible de reemplazo** (anillo u outline en `:focus-visible`). Cambiar solo el color del borde no alcanza.
- **El estado nunca solo por color**: texto o ícono al lado.
- **Tablas sin sombra.**
- **Colores por token del tema**, nunca hex ni clases primitivas (`bg-red-500`) en un componente.
- Contraste AA (4.5:1 texto normal, 3:1 grande) y touch target de 44×44px en mobile.

### Deuda medida (2026-10-08)

- **Foco sin reemplazo:** `.stpr-val:focus{outline:none}` (`index.html:48`) sin nada, y el contenedor `.stpr` no tiene `:focus-within`. `.inp` (`:41`), `.sinp` (`:71`), `.br-form input` (`:88`) y `.code-ta` (`:117`) solo cambian `border-color`. No hay `:focus-visible` en todo el archivo.
- Sin deuda en: varios Primary, estado solo por color, sombra en tablas, hex (fuera del `:root` solo `#fff`, `#fafafa` en `:68`, `#92400e` en `:75,77`).
