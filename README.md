# Habilidades de GetInes

Habilidades de operaciones para Inés, la empleada con IA de GetInes. Están pensadas para cualquier pyme y escritas en
español.

| Habilidad | Pídele, por ejemplo |
| --- | --- |
| [Facturas de proveedores](skills/facturas-de-proveedores) | «Apunta las facturas que han llegado esta semana» |
| [Gastos y tickets](skills/gastos-y-tickets) | «Pasa estos tickets a la hoja de gastos» |
| [Lo que necesita la gestoría](skills/lo-que-necesita-la-gestoria) | «Prepárame lo del trimestre para la gestoría» |
| [Quién nos debe](skills/quien-nos-debe) | «¿Quién nos debe y desde cuándo?» |
| [Sacar los datos de un documento](skills/sacar-datos-de-un-documento) | «Saca los datos de este contrato» |
| [Contratos y renovaciones](skills/contratos-y-renovaciones) | «¿Qué contratos vencen este trimestre?» |

Cada habilidad es una carpeta con un `SKILL.md` en el formato estándar de Agent Skills: una cabecera con `name` y
`description` y, debajo, el método de trabajo. Todas siguen las mismas reglas: no inventan datos, enseñan lo que van a
escribir o enviar y esperan el «sí», y no pagan, no presentan impuestos ni dan consejo legal o fiscal.

## Cómo se añaden en GetInes

En **Habilidades › Explorar**, abre la habilidad y pulsa **Añadir a mi empresa**. También puedes pedírselo a Inés con la
dirección de la carpeta:

> Añade la habilidad «Quién nos debe» (https://github.com/angulosoft/habilidades-getines/tree/main/skills/quien-nos-debe)

Entra en borrador. Inés te explica qué hace, la prueba contigo y, cuando un administrador dice que sí, la publica para
todo el equipo.

## Licencia

[MIT](LICENSE).
