# Seguridad — lista de verificación

La web app no se publica para docentes hasta que todos los puntos estén tildados. Al programar, cada sección es un requisito; antes de cada publicación, alguien distinto de quien programó recorre la lista y hace las pruebas de la sección 9. El agente `auditor-seguridad` usa esta lista como criterio.

## 1. Cuenta, permisos y acceso

- [ ] El proyecto de Apps Script y la Sheet están en la unidad compartida del programa.
- [ ] La cuenta dueña y la que publica es la cuenta dedicada del programa, con acceso solo a la carpeta del autodiagnóstico.
- [ ] `src/appsscript.json` declara solo los scopes de `docs/ARQUITECTURA.md`: `spreadsheets.currentonly`, `script.container.ui` (sin permiso de correo ni de Drive).
- [ ] Web app: ejecutar como quien implementa, acceso para cualquier persona.
- [ ] Hay una lista de quiénes editan el script y la Sheet (2 o 3 personas como máximo).
- [ ] El resto del equipo accede con permiso de lectura.
- [ ] La cuenta dedicada tiene verificación en dos pasos.
- [ ] clasp: `clasp login` solo lo hace Santi y está bloqueado para Claude Code; Claude puede correr `push` y `deploy` (prueba antes que producción, con tests en verde y agentes pasados); nadie lee `.clasprc.json`; `clasp logout` al terminar cada despliegue.

## 2. Funciones expuestas

- [ ] Solo `doGet`, `obtenerDatosIniciales`, `guardarRespuesta`, `descargarPerfil` y `onOpen` (que solo arma el menú) son públicas; todas las demás terminan en guion bajo. Lo controla `test/reglas.test.js`.
- [ ] Las funciones de mantenimiento solo se ejecutan desde el menú de la Sheet o el editor.
- [ ] `obtenerDatosIniciales` devuelve solo las columnas que el buscador necesita.
- [ ] Ninguna función pública devuelve filas de Respuestas ni confirma si una cédula ya respondió.

## 3. Validación en el servidor

Si algo falla, se rechaza el envío completo con un mensaje genérico.

| Campo | Regla |
| --- | --- |
| Nombre | 3 a 120 caracteres, al menos dos palabras |
| Cédula | 7 u 8 dígitos, dígito verificador correcto |
| Correo | Formato válido, máximo 254 caracteres |
| Subsistema | DGEIP, DGES, DGETP o CFE |
| Departamento y localidad | Existen en Centros para ese subsistema (localidad vacía en Montevideo) |
| Centro | Código existente en Centros con ese subsistema y departamento; o `null` con texto libre de 3 a 150 caracteres |
| Contexto | Enteros dentro de las opciones de cada pregunta |
| Afirmaciones | Exactamente 15 enteros de 1 a 5 |
| Otros campos | Se ignoran |

- [ ] Todas las reglas implementadas y con tests.
- [ ] Puntajes y niveles calculados en el servidor.
- [ ] Mensaje de error genérico, sin detalles internos.

## 4. Escritura segura en la planilla

- [ ] Columnas de texto libre con formato "Texto sin formato".
- [ ] Apóstrofo delante de cualquier valor que empiece con `=`, `+`, `-` o `@`.
- [ ] Escritura con `LockService`.
- [ ] La web app escribe solo en Respuestas.

## 5. Abuso y envíos masivos

Los valores salen de la pestaña Config y se ajustan después del piloto.

- [ ] Máximo 3 envíos guardados por cédula por día; desde el 4.º se ve el perfil y no se guarda, para no revelar si esa cédula ya respondió.
- [ ] Un reintento con la misma cédula y las mismas respuestas en 10 minutos no suma otra fila.
- [ ] La versión 1 no manda mails (decidido el 19/11/2026, ver `docs/DECISIONES.md`). El manifiesto no pide permiso de correo y un test controla que ningún archivo use un servicio de correo.
- [ ] Tope general de envíos por hora; al superarlo, mensaje de "intentá más tarde". El aviso al equipo está por decidir (sin permiso de correo no puede ser por mail).
- [ ] Campo trampa invisible: si viene completo, se descarta sin aviso.
- [ ] Se descartan envíos hechos en menos de 60 segundos desde que se abrió la página. La hora de apertura sale del servidor, para no perjudicar a un celular con el reloj mal; un atacante puede falsificarla, así que este filtro solo frena a robots simples.
- [ ] Cuota diaria de conversiones a PDF: si se alcanza, el docente igual ve su perfil.
- [ ] Plan B documentado: captcha si aparece abuso.

## 6. Lo que se muestra y se envía

- [ ] La página escapa el texto ingresado antes de mostrarlo.
- [ ] El PDF escapa nombre y centro.
- [ ] La respuesta de `guardarRespuesta` contiene solo el perfil de ese envío, y `descargarPerfil` devuelve solo el PDF armado con ese mismo envío.
- [ ] El avance guardado en el navegador queda solo en esa pestaña, se borra al enviar y se descarta si tiene más de 6 horas.
- [ ] Los textos de la pestaña Textos los edita el equipo, pero se tratan como no confiables: en la página se muestran solo con `textContent` o `createTextNode` (nunca `innerHTML` ni `<?!=`); en el PDF se escapan `& < > " '`. Test con `<img src=x onerror=alert(1)>` en un texto.
- [ ] **Enmarcado permitido (riesgo aceptado el 08/12/2026):** `doGet` usa `XFrameOptionsMode.ALLOWALL`, así que cualquier sitio puede mostrar la página dentro de un iframe. El riesgo es clickjacking: alguien podría enmarcar el formulario en una página engañosa. Lo que queda es suplantación visual: engañar a un docente para que cargue sus propios datos en una página que parece de otro. Se acepta porque la página no tiene sesión (el acceso es anónimo, no hay cookies que abusar) ni acciones privilegiadas, el servidor valida y recalcula todo y los topes de `guardarRespuesta` valen igual venga el envío de donde venga. Lo controla `test/codigo.test.js`. Si algún día se deja de enmarcar la página, sacar esa línea.
- [ ] La página pública no muestra el nombre de la planilla ("Planilla vinculada…" de la fase 1): sacarlo antes de publicar.

## 7. Datos personales

- [ ] Versión definitiva (la versión 1 no lleva consentimiento): texto de consentimiento validado por legal, con qué datos, para qué, quién accede y por cuánto tiempo.
- [ ] La Sheet no está compartida con "cualquier persona con el enlace".
- [ ] Plazo de conservación definido y quién anonimiza o borra.
- [ ] Copias o exportaciones con datos personales no van a carpetas personales ni por mail.
- [ ] Datos de prueba borrados antes de publicar para docentes.
- Pregunta abierta: ¿hay que registrar la base ante la URCDP? Consultar con legal.

## 8. Publicación y operación

- [ ] Proyecto de prueba separado del de producción; todo se prueba primero ahí.
- [ ] Cada publicación es una versión nueva con descripción; se puede volver a la anterior.
- [ ] El link oficial se difunde solo por canales de Ceibal.
- [ ] Los errores se revisan cada semana durante el primer mes (*Ejecuciones* del proyecto).
- [ ] Definido quién responde ante un incidente: pausar la web app, revisar filas sospechosas, avisar a legal si hubo exposición de datos.

## 9. Pruebas antes de publicar (en el proyecto de prueba)

| Prueba | Cómo | Resultado esperado |
| --- | --- | --- |
| Funciones internas | `google.script.run.limpiarCatalogo_()` desde la consola | Error: no existe para el navegador |
| Fórmula en el nombre | Nombre `=IMAGE("https://example.com/x.png")` | Se ve como texto en la Sheet |
| Fuera de escala | Afirmación con valor 7 o -1 desde la consola | Rechazado, nada se guarda |
| Centro inventado | Código inexistente | Rechazado |
| Texto enorme | Nombre de 50.000 caracteres | Rechazado |
| HTML en el nombre | `<b>Hola</b><img src=x onerror=alert(1)>` | Texto plano en pantalla y en el PDF |
| Envíos repetidos | 5 envíos con la misma cédula y respuestas distintas | Todos ven su perfil; en la Sheet quedan 3 filas |
| Reintento | 2 envíos seguidos con la misma cédula y las mismas respuestas | Los 2 ven su perfil; en la Sheet queda 1 fila |
| Tope por hora lleno | Con `max_envios_hora` alcanzado, un envío con una cédula en su límite y otro con una cédula sin usar | Los 2 reciben el mismo mensaje de "intentá más tarde" |
| Permisos | Abrir el manifiesto y la pantalla de autorización de Google | Solo la Sheet vinculada y el menú; sin Drive ni correo |
| Robot rápido | Envío a los 10 segundos | Descartado |
| Campo trampa | Completar el campo oculto | Descartado |
| Acceso a la Sheet | Abrir su link con una cuenta ajena al equipo | Acceso denegado |
| Envíos simultáneos | Varios envíos a la vez con la misma cédula y respuestas distintas | No se pasa del tope de 3 |
| Fórmula con signo de ancho completo | Nombre que empieza con `＝1+1` | Se ve como texto en la Sheet y al exportar |
| Fórmula al exportar | Exportar a CSV una fila con `=1+1` en el nombre y abrirla en Excel | No se ejecuta como fórmula |
| HTML en un texto de la Sheet | Poner `<img src=x onerror=alert(1)>` en un texto de la pestaña Textos | Se ve como texto |

- [ ] Todas las pruebas dieron el resultado esperado.
