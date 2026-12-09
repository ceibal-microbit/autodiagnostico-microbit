# Estado del proyecto

Última actualización: 08/12/2026 · versión de la app: **0.4.0** · tags en GitHub: `v0.1.0` a `v0.4.0`.

Este archivo es el "pase de posta": resume dónde está el proyecto y qué se decidió conversando que todavía no figura en otro documento. Se actualiza al cerrar cada fase o cuando se toma una decisión nueva. Los documentos de referencia siguen siendo los de `CLAUDE.md`, en ese orden; si algo de acá contradice a `docs/DECISIONES.md`, manda `DECISIONES.md`.

## Dónde estamos

| Fase | Estado |
| --- | --- |
| 1 — Preparación (v0.1.0) | Cerrada. Verificada en Google. |
| 2 — Núcleo con tests (v0.2.0) | Cerrada. Mergeada. |
| 3 — Sheet y catálogo (v0.3.0) | Cerrada. Probada a mano con el Universo real en la Sheet de prueba. |
| 4 — Web app (v0.4.0) | Cerrada. Probada a mano en un Android y en la Sheet de prueba. Falta repetir la prueba en un iPhone (fase 6). |
| 5 — PDF (v0.5.0) | **En curso.** El botón "Descargar en PDF" está hecho y probado en un Android (falta un iPhone, fase 6). **Se decidió no mandar mails** y se sacó el permiso `script.send_mail`; el campo de correo y su ayuda quedan como están (decidido el 05/11/2026). Falta decidir cómo se entera el equipo del tope por hora. |
| 6 — Auditoría · 7 — Piloto | Pendientes. |

**Qué existe hoy**
- `src/nucleo.js`: puntajes y niveles, cédula, correo, protección contra fórmulas, normalización, limpieza del Universo, validación de envíos, macheo de texto libre. Tests en verde y CI de GitHub en verde.
- `src/Catalogo.js` y `src/textos.js`: menú **Autodiagnóstico** en la Sheet con "Preparar planilla" y "Actualizar catálogo". Probado con el Universo real: 4047 centros, 157 filas repetidas sacadas, 2 descartadas por no tener departamento, 7 con observaciones.
- `src/Codigo.js`, `src/index.html`, `src/app.html`, `src/buscador.html` y `src/estilos.html`: la web app (formulario, guardado, perfil en pantalla). `src/Correo.js`: genera el PDF del perfil. No hay ningún servicio de correo. El orden de columnas de Respuestas cambió el 19/11/2026 (ver `docs/ARQUITECTURA.md`).
- Rama `pagina-web` (aparte de `main`, sin historia en común): una página de prueba que muestra la app dentro de un iframe, apuntando al despliegue de prueba. Se adapta a la parte visible cuando aparece el teclado del celular.

## Decisiones tomadas después de `DECISIONES.md`

Cédula y correo
- La cédula se guarda siempre con **8 dígitos** (se rellena con ceros a la izquierda) y la columna lleva formato "Texto sin formato". Así "1234567" y "01234567" cuentan como la misma para el límite de 3 envíos por día.
- El correo se guarda **todo en minúsculas**.
- Se rechazan en los textos los caracteres invisibles o que invierten la dirección del texto.

Catálogo
- El **tipo de centro** (escuela, jardín, liceo, UTU…) sale del nombre; "Tipo dependencia" solo se usa si el nombre no alcanza.
- El número de escuelas y jardines públicos de DGEIP sale del código (`11` + departamento + 3 dígitos), solo si el centro es escuela o jardín.
- Los departamentos fuera de Uruguay quedan en Centros marcados en `observacion`. No se les muestran a los docentes, y un envío con ellos se rechaza.
- "Actualizar catálogo" escribe solo en Centros, usa el bloqueo del script, escribe primero y limpia después, y pide una **segunda confirmación si el catálogo baja más del 20%**.

Textos
- La app lee los textos de la pestaña **Textos** de la Sheet. `src/textos.js` es solo la carga inicial y se **genera** desde `docs/INSTRUMENTO.md` con `node tools/generar-textos.js` (un test avisa si están desfasados).
- "Preparar planilla" nunca pisa lo que el equipo editó. Si el equipo cambia un texto en la Sheet y quiere que quede definitivo, hay que actualizar también `INSTRUMENTO.md` y regenerar `textos.js`.
- Los textos de la pestaña Textos se tratan como **no confiables**: nunca se insertan como HTML.

Macheo
- En la versión 1, "No encuentro mi centro" guarda el texto libre como `pendiente de revisión`. El macheo automático es una ayuda para revisar esos casos y **no corre al enviar**. Confirmado.

Config
- Mientras se prueba, los topes quedan al mínimo (ver `DECISIONES.md`, "Topes de envíos"). Si un tope está vacío o no es válido, el servidor usa el mínimo. Antes del piloto hay que subirlos en Config.

Enmarcado de la app (08/12/2026)
- `doGet` permite que otra página muestre la app dentro de un iframe (`ALLOWALL`). Dentro del iframe no aparece el cartel gris que Google les pone a quienes entran sin cuenta `@ceibal`. Detalle en `docs/DECISIONES.md`; el riesgo aceptado está en `docs/SEGURIDAD.md`.
- **Falta decidir** dónde va a vivir esa página (se probaron Google Sites y una página propia) y qué dirección se les da a los docentes. Mientras tanto vale la dirección directa de Apps Script, que sigue mostrando el cartel.

Radar y colores (08/12/2026)
- El radar muestra el nombre corto de cada dimensión en las puntas y no tiene sombreado.
- Cambiaron los colores de Autonomía y Cultura (ahora rosa `#D17EB2` y amarillo `#F2E616`) porque se confundían entre sí y con el fondo del radar.

Versiones
- `VERSION` sube a la nueva versión **al cerrar la fase**, después de la prueba real, no antes. El tag `vX.Y.Z` se crea después del merge.

## Qué sigue (fase 5)

La lista completa está en `docs/PLAN.md`. Para cerrar la fase 5 falta:
- Decidir cómo se entera el equipo de que se llegó al tope por hora (sin permiso de correo, hoy el aviso queda solo en *Ejecuciones*). Puede resolverse antes de publicar, en la fase 7.
- Avisarle al docente, junto al botón de PDF, que el perfil se pierde si recarga la página.
- Qué ve el docente si se agota la cuota diaria de conversiones a PDF.
- Al subir el nuevo orden de columnas: borrar la pestaña Respuestas de prueba y correr "Preparar planilla".

Decidido en la fase 4: en Respuestas van a la vez el formato "Texto sin formato" y el apóstrofo; en la celda se ve el texto limpio y el apóstrofo queda en la barra de fórmulas.

Pendiente de fases posteriores que no hay que perder: las cuatro pruebas manuales de la fase 3 que no se hicieron (están en la fase 6 del plan), subir los topes de prueba antes del piloto.

## Pendientes fuera del código
Legal (consentimiento, plazo de conservación, registro ante la URCDP) · logo oficial y tipografía Ceibal Mozaic · links definitivos de la Guía y del Cuaderno de Actividades.

Cuota de conversiones a PDF: Google tiene un límite diario y `descargarPerfil` no tiene tope propio (ver fase 6 del plan).

## Cómo trabajamos
1. Una rama por tarea o fase.
2. Antes de implementar una fase: Claude cuenta en español simple cómo piensa organizarla y **espera el OK** de Santi.
3. Se implementa con tests. Al terminar se pide revisión a los agentes `revisor` y `auditor-seguridad` (`.claude/agents/`) y se corrige lo crítico e importante.
4. Pasados los agentes, Claude mergea directo a `main` y lo sube a GitHub (CI en verde). Solo los cambios muy grandes van por PR; ahí Santi abre el PR (en la PC de trabajo no está instalado `gh`) y mergea.
5. Después del merge se crea el tag y, cuando corresponde, **Claude sube el código con clasp** (desde el 08/12/2026) siguiendo `docs/DESPLIEGUE.md`: siempre primero a prueba, y a producción solo si prueba salió bien. Las pruebas en el navegador las hace Santi.
6. `clasp login` lo hace Santi con la cuenta dedicada. Claude nunca lo ejecuta ni toca credenciales. Si PowerShell bloquea `npm` o `clasp`, usar `npm.cmd` y `clasp.cmd`.

## Qué NO está en el repositorio (hay que rehacerlo en cada PC)
- `.clasp.prueba.json` con el `scriptId` del proyecto de prueba (copiar `.clasp.prueba.example.json`; ver `docs/DESPLIEGUE.md`).
- El inicio de sesión de clasp (`clasp login`, con la cuenta dedicada del programa). **No copiar `.clasprc.json` entre computadoras.**
- La Sheet de prueba y el Universo real: viven solo en la unidad compartida del programa.

## Retomar en otra computadora
1. Instalar Git, Node (20 o más) y VS Code con la extensión de Claude Code; iniciar sesión.
2. `git clone https://github.com/ceibal-microbit/autodiagnostico-microbit.git` (la cuenta de GitHub tiene que tener acceso a la organización).
3. En la carpeta: `npm test` (no hay dependencias que instalar). Tienen que pasar todos los tests.
4. Abrir la carpeta en VS Code y decirle a Claude: *"Leé CLAUDE.md, los documentos de docs/ en el orden que indica y docs/ESTADO.md, y retomamos desde el punto en que estamos."*
