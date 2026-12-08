# Decisiones de diseño

Última actualización: 04/11/2026. Se cambian solo con acuerdo del responsable del proyecto.

## Alcance de la versión 1 (lo más simple)

- Sin pantalla de consentimiento. Se agrega en la versión definitiva (Ley 18.331, texto a validar con el área legal).
- El perfil muestra: radar con los promedios (sus tres zonas son los niveles, con una leyenda de una línea) y la lista de valores, una tarjeta por dimensión (nivel y promedio en el encabezado, devolución, recomendación) y el cierre. No muestra "Tu próximo paso". El radar también va en el PDF.
- Sin tablero externo. El equipo analiza las respuestas directamente en la Sheet.

## Formato de la página

- **Celular primero.** Lo más probable es que los docentes entren desde el celular escaneando un QR de una publicación enviada a los centros, en momentos distintos. Todo se diseña y se prueba primero para celular.
- **Formulario simple, muy parecido a Google Forms**, con la paleta de Ceibal. No se busca nada novedoso ni vistoso. Lo que Forms no tiene y se mantiene: validar la cédula, sugerir el correo, buscar el centro y mostrar el perfil.
- Tres páginas: datos, experiencia y afirmaciones (las 15 en una sola página, agrupadas por dimensión). La intro va arriba de la primera página.
- Cada sección es una tarjeta que contiene las tarjetas de sus preguntas. Subsistema, departamento y localidad son desplegables comunes.
- Sin pantalla de revisión antes de enviar: se corrige con "Atrás".
- La carga tarda unos 8 segundos en celular, y la página avisa mientras tanto. No se usa memoria temporal (`CacheService`): dura hasta 6 horas y es compartida, así que con entradas tan espaciadas casi nadie se beneficiaría.
- "Qué observa" va en el formulario, abajo del título de cada dimensión, no en el perfil.
- Ningún nivel se destaca con relleno: los tres se muestran iguales, con sus cuadraditos y su nombre.
- El avance se guarda solo en la pestaña del navegador (incluida la cédula) y se borra al enviar, al cerrarla o si tiene más de 6 horas, para no perder las respuestas si el celular recarga la página.
- El código de la página queda visible para quien abra las herramientas del navegador, y no se ofusca: no protege de verdad y complica arreglar errores. Por eso la página no lleva nada secreto. Se acepta que el catálogo de centros (con los Códigos Ceibal) quede visible.

## Solución

- Web app con Google Apps Script + Google Sheets.
- Dueña del proyecto y de la Sheet: la cuenta de Google dedicada al programa, en la unidad compartida del programa. Se publica desde esa cuenta.
- La web app es un script **vinculado** a la Sheet (creado desde la Sheet con *Extensiones → Apps Script*).
- Devolución inmediata en pantalla. Al final del perfil, un botón para descargarlo en PDF. **No se manda por mail (decidido el 19/11/2026).**
- El PDF se genera en el servidor.
- El servidor calcula puntajes y niveles. Los textos de devolución se leen de una pestaña de la Sheet, para editarlos sin tocar código.
- Cada respuesta guarda la versión del instrumento y la versión de la app.

## Datos que se piden (nominal)

- Nombre y apellido, cédula (validada con dígito verificador), correo electrónico (validado, con sugerencia ante errores de dominio como "gmial.com"), subsistema, departamento, localidad (salvo Montevideo) y centro educativo.
- El correo sigue siendo obligatorio **por ahora**, pero ya no se usa para mandar nada. **Pendiente de decidir:** sacar el campo (menos datos personales) o justificar para qué se guarda. Hoy el texto de ayuda del formulario dice "Te vamos a enviar tu perfil a este correo.", y eso ya no es cierto.
- No se muestran resultados anteriores por cédula, porque no hay inicio de sesión.
- Cada envío es una fila nueva, salvo un reintento o una cédula que ya llegó a su límite del día (ver "Mails y topes"). Un docente puede repetir el autodiagnóstico.

## Centros educativos

- Fuente: copia de la hoja "Universo 2026" (existe una Sheet maestra; por ahora se usa la copia).
- Si se quiere tomar el Universo de la Sheet maestra sin copiar y pegar: usar una fórmula `IMPORTRANGE` en la pestaña "Universo original" (anotado el 19/11/2026, **a probar en la Sheet de prueba**). "Actualizar catálogo" sigue leyendo esa pestaña igual y su confirmación y el aviso de baja de más del 20% protegen de cambios inesperados. **No** abrir la maestra desde el script (`openById`): exigiría un scope más amplio que `spreadsheets.currentonly` y contradice `docs/SEGURIDAD.md`. Si más adelante se quiere eso, hay que consultarlo y actualizar `docs/ARQUITECTURA.md`.
- Rubro = subsistema: DGEIP, DGES, DGETP, CFE.
- Se mantienen todas las dependencias, incluidas inspecciones y administrativas. En las sugerencias van primero escuelas, jardines, liceos, UTU, IFD/CERP; después anexos; después el resto.
- Montevideo: no se pide barrio; el centro se busca en todo el departamento.
- Resto del país: la localidad se elige de la lista del catálogo, filtrada por subsistema y departamento.
- Centro: campo de texto con sugerencias. Escuelas y jardines públicos con nombre propio se muestran con su número ("Escuela Nº 35 · República de…"). Opción "No encuentro mi centro": guarda el texto libre, marcado para revisión.
- Cada respuesta guarda `centro_texto`, `centro_codigo` (Código Ceibal) y `origen_macheo`.
- Macheo de respaldo para los textos libres: normalización, número, similitud de texto, detección de conflicto número/nombre, nivel de confianza; los dudosos van a revisión manual. No corre al enviar: "No encuentro mi centro" se guarda como `pendiente de revisión` y el macheo es una ayuda para revisarlos.
- El docente ve solo los departamentos que tienen centros del subsistema elegido, y nunca los de fuera de Uruguay.

## Limpieza del catálogo

- Una fila por Código Ceibal (la hoja real trae repetidos).
- Corregir localidades que Excel convirtió en fecha: "18 de Mayo", "25 de Mayo", "19 de Abril".
- Excluir filas sin departamento; marcar para revisión las de departamentos fuera de Uruguay (Asunción, Rio Grande do Sul).
- No usar "Tipo dependencia" como filtro estricto: hay inconsistencias (una escuela marcada como jardín).
- En escuelas y jardines públicos de DGEIP el código es `11` + departamento (2 dígitos) + número (3 dígitos): de ahí sale el número cuando no está en el nombre.

## Identidad visual

- Referencia: sitio micro:bit de Ceibal.
- Tipografía Ceibal Mozaic (pedir archivos a Comunicación; en el prototipo, Figtree como reemplazo).
- Colores: verde Ceibal `#00635D`, turquesa `#00A096`, verde micro:bit `#026902`, violeta `#5A2382`, fondo `#F9FAFB`, texto `#111111`.
- Un color por dimensión: azul `#2F7DD6`, rosa `#D17EB2`, amarillo `#F2E616`, verde `#4CAF50`, coral `#E6665D` (cambiados el 08/12/2026: el aqua y el celeste anteriores se confundían entre sí y con el fondo verde del radar). En el formulario es una franja fina arriba de la tarjeta de cada dimensión; en el perfil, el encabezado de cada tarjeta.
- Íconos de LEDs 5×5 por dimensión, solo en el perfil. Niveles con 1, 2 o 3 cuadraditos + texto, no solo color.
- Falta el logo oficial.

## Desarrollo

- Repo privado en la organización `ceibal-microbit`.
- El repo no lleva datos de Ceibal; los tests usan un catálogo sintético.
- Del repo a Apps Script: clasp, con `clasp login` de la cuenta dedicada del programa. Desde el 08/12/2026 Claude Code puede correr `clasp push` y `clasp deploy` (primero prueba, después producción); `clasp login` lo sigue haciendo Santi, y Claude nunca lee ni toca las credenciales. Los cambios van directo a `main` una vez pasados los agentes `revisor` y `auditor-seguridad`; solo los cambios muy grandes van por PR.
- Dos proyectos de Apps Script: prueba y producción, cada uno con su Sheet en la unidad compartida.
- Circuito: especificar, delegar, revisar y documentar; agentes revisor y auditor de seguridad; tests con `node:test` y CI.

## Pendientes fuera del código

- Legal (versión definitiva): texto de consentimiento, plazo de conservación, registro ante la URCDP.
- Comunicación: logo oficial y archivos de la tipografía Ceibal Mozaic.
- Links definitivos de la Guía y del Cuaderno de Actividades.

## Enmarcado de la página

- **`doGet` permite que otra página muestre la app dentro de un iframe (`ALLOWALL`), decidido el 08/12/2026.** Se probó sin ese permiso (versión de prueba 15) y el iframe no funciona: Apps Script se niega a aparecer adentro de otro sitio.
- **Por qué:** Google pone un cartel gris arriba de las web apps (el aviso "esta aplicación fue creada por un usuario de Google Apps Script") a quienes entran sin una cuenta del dominio `@ceibal`. Dentro de un iframe el cartel no aparece (probado en computadora y en Chrome de Android, con la versión de prueba). Google no documenta ese comportamiento y puede cambiarlo.
- **Riesgo aceptado:** clickjacking (ver `docs/SEGURIDAD.md`, sección 6).
- **Cómo se va a usar el enmarcado todavía no está decidido.** Se probaron Google Sites y una página propia con un iframe, pero no se eligió ninguna ni una dirección para los docentes. Mientras no se decida, la dirección directa de Apps Script sigue siendo la válida y sigue mostrando el cartel. Plan B si el iframe deja de servir: página estática con Apps Script solo como API (3 a 6 días de trabajo aproximados; cambiaría la regla 4 de `CLAUDE.md`).

## Topes de envíos (los mails quedaron sin efecto)

- **La versión 1 no manda mails (decidido el 19/11/2026).** Se saca el permiso `script.send_mail` del manifiesto: el script solo puede leer y escribir su propia Sheet, sin Drive ni correo. El docente descarga su perfil en PDF. Lo de más abajo sobre mails, `modo_mail` y topes de mails queda **sin efecto** hasta que se decida volver a mandar mails; sigue escrito como referencia. Falta decidir qué hacer con el campo de correo (hoy obligatorio) y limpiar `docs/PLAN.md`, `docs/SEGURIDAD.md` y `docs/ESTADO.md`.

- **Pasado el límite de 3 envíos por cédula por día, el docente ve su perfil y no se guarda nada.** Un rechazo revelaría si esa cédula ya respondió hoy. Quien repita más de 3 veces en un día no se entera de que esa vez no se guardó. Riesgo aceptado: alguien que conozca una cédula puede cargar 3 envíos con ella y la respuesta real de ese día no se guardaría, sin aviso. Al revisar las respuestas, conviene mirar las cédulas con filas de nombres o correos distintos.
- **Un reintento no suma otra fila:** si en los últimos 10 minutos ya hay una fila con la misma cédula y las mismas respuestas, el docente ve su perfil y no se guarda otra. Pasa cuando se guardó, pero con mala señal el aviso no llegó al celular. Solo compara cédula y respuestas: si alguien corrige su centro o su nombre y repite lo mismo en esos 10 minutos, queda la primera fila.
- *(Sin efecto desde el 19/11/2026, ver arriba.)* **Ningún mail puede salir durante las pruebas.** En la fase 4 el código no usa ningún servicio de correo.
- *(Sin efecto.)* Un mail solo sale si hay una fila guardada hoy con esa cédula y ese correo, y como máximo uno por día a cada dirección. El aviso al docente es siempre el mismo, para que nadie pueda averiguar si una dirección ya recibió algo o si el envío fue descartado.
- *(Sin efecto.)* Desde la fase 5, una llave `modo_mail` en Config decide: `apagado` (o vacío o cualquier valor no reconocido) no manda nada; `solo_lista` manda solo a `correos_de_prueba`; `activo` manda a los docentes y se usa recién en el piloto.
- **Corregir un correo mal escrito (decidido el 05/11/2026; la parte del mail quedó sin efecto):** si el reintento idéntico trae un correo distinto, se guarda igual como fila nueva (cuenta contra el límite de 3 por cédula por día). Así hay una fila con el correo nuevo y el mail puede salir.
- **Sin alertas al equipo por ahora (05/11/2026):** no se programa el aviso por mail al superar el tope por hora. Sigue siendo obligatorio antes de publicar (fase 7); mientras tanto, el aviso queda en *Ejecuciones*.
- **Ayuda del campo de correo (05/11/2026; ya no es cierta, ver arriba):** sigue diciendo "Te vamos a enviar tu perfil a este correo." Se deja la decisión de cambiarla para más adelante.
- Tope mínimo mientras se prueba: 20 envíos por hora. Se sube en Config antes del piloto; la referencia para entonces es 300 (los topes de mails quedaron sin efecto).
