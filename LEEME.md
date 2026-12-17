# Radar de Ofertas · plantilla

Panel para seguir una búsqueda de empleo: una tarea automática añade ofertas cada día y tú decides desde el panel (guardar, postular, descartar), comparas cada oferta con tu CV y preparas candidaturas.

Esta plantilla no lleva datos: ni ofertas, ni CV, ni notas. Solo la estructura.

## Qué hay en el paquete

- `radar-de-ofertas-plantilla.html`: el panel completo (diseño, filtros, calendario de plazos, comparación con el CV, borradores de candidatura y lectura del boletín de Épica).
- `LEEME.md`: este archivo.

## Cómo ponerlo en marcha

1. Abre `radar-de-ofertas-plantilla.html` y edita el bloque `CONFIG` del principio del script: nombre, ciudad, carpeta y criterios de búsqueda.
2. Pide a Claude: "Publica este HTML como artefacto con base de datos". El panel usa la base de datos de los artefactos de Claude (`window.claude.use("db")`), así que fuera de Claude se abre pero no muestra datos.
3. Sube tu CV desde el propio panel ("Añadir o editar CV").
4. Crea una tarea programada diaria que busque ofertas y las escriba en la colección `ofertas` (abajo tienes un prompt base).

## Estructura de datos

| Ruta | Para qué sirve |
|---|---|
| `ofertas/<id>` | Una oferta por documento |
| `perfiles/<id>` | CV en texto, para puntuar ofertas: `{nombre, texto, actualizado}` |
| `meta/ultima` | Última búsqueda: `{fecha: "DD/MM/AAAA", resumen: "N nuevas"}` |
| `meta/avisos` | Control de la tarea: `{fecha, en_curso, avisadas[], no_leidas[]}` |
| `meta/cv_base` | CV maestro estructurado para generar candidaturas: `{experiencias: [{id, bullets: []}], perfil_banco: [], perfil_lead_base, datos_extra_para_cartas}` |
| `epica/<fecha>` | Ediciones leídas del boletín de Épica |

Campos de una oferta:

- `titulo`, `organizacion`, `ubicacion`, `modalidad`
- `ambito`: `espana`, `remoto` o `mundo`
- `plazo` y `detectada`: `AAAA-MM-DD`. Si la nota dice "plazo estimado", el panel lo marca con ≈.
- `enlace`, `fuente`, `nota`
- `encaje`: `alto`, `medio` o `bajo`
- `estado`: `nueva`, `guardada`, `postulada` o `descartada`
- Opcionales: `postulada_el`, `etapa` (`enviada`, `entrevista`, `prueba`, `oferta`, `rechazada`), `descripcion`, `mis_notas`, `motivo_descarte`, `carta`, `candidatura`, `cmp_<perfil>` (puntuación 0–100 frente a cada CV)

## Prompt base para la tarea diaria

Adáptalo a tu perfil y a tus fuentes:

> Tarea diaria: buscar ofertas de empleo nuevas y registrarlas en mi panel "Radar de Ofertas" (artefacto `<URL del panel>`, colección `ofertas`).
>
> 1. Lee `meta/avisos`. Si su `fecha` es hoy, termina. Lista la colección `ofertas` para no duplicar nada (incluidas las descartadas).
> 2. Perfil: `<tu perfil en 3 o 4 líneas: formación, años de experiencia, idiomas>`. Roles objetivo: `<lista>`. Solo puestos en `<ciudad o región>` o en remoto desde `<país>`.
> 3. Busca en la web y en estos portales: `<lista de portales y páginas de empleo de organizaciones>`. Abre siempre el anuncio concreto y comprueba que sigue abierto.
> 4. Registra solo ofertas con plazo posterior a hoy (o publicadas en los últimos 14 días si no hay plazo). Sin plazo publicado: publicación + 30 días y "plazo estimado" en la nota.
> 5. Rellena todos los campos con `estado: "nueva"` y `detectada: hoy`. Encaje "alto" solo si cumple los requisitos imprescindibles y está en tu zona.
> 6. Avísame si hay ofertas de encaje alto o plazos en los próximos 3 días. Actualiza `meta/avisos` y `meta/ultima`.
> 7. No envíes candidaturas ni mensajes, no borres nada y no introduzcas credenciales.

## Funciones opcionales

- **Comparar con mi CV** y **Generar candidatura** usan la función de IA de los artefactos de Claude; piden permiso la primera vez.
- **Preparar versión final** dispara una segunda tarea programada (pon su id en `CONFIG.trigger_candidaturas`). Sin ella, la candidatura queda en cola y la ejecutas a mano.
- **Subir El Radar de Épica**: lee el PDF del boletín semanal de ÉPICA LATimpact Europe y añade las fichas que encajan. Si no lo usas, puedes quitar el botón.
