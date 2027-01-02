# Estrategia editorial y SEO: primera etapa

Vigente desde el 5 de noviembre de 2026 por instrucción explícita del titular. Complementa los requisitos originales y reemplaza la rotación mundial como prioridad inicial. El sitio sigue siendo internacional: no borrar, desindexar ni cambiar URLs de artículos sobre otros países.

## Prioridades y meta progresiva

Italia: 30 originales; Japón: 25; México: 25; Estados Unidos: 20. Cada original tiene versiones completas ES/EN. El inventario previo suma respectivamente 6, 7, 6 y 11 originales, incluidas intenciones estacionales diferenciadas: 30 originales, 60 versiones. Faltan 70 originales para la meta inicial conjunta. La auditoría y el último informe de publicación registran los resultados reales; no confundir candidatos con artículos publicados.

`editorial/seo-strategy.json` conserva la política y 70 necesidades candidatas distintas, incluidas las cinco de esta tanda. No ordena generar cien artículos ni permite rellenar una cuota. Cada candidato debe superar revisión de utilidad, solapamiento, fuentes e imágenes antes de pasar al plan y a una reserva. Si una intención resulta redundante o carece de fuentes suficientes, reemplazarla con justificación, sin producir contenido de relleno.

Los primeros grupos son Roma, Venecia, Florencia, Milán y Costa Amalfitana; Tokio, Kioto, Osaka, Nara y Monte Fuji; Cancún, Riviera Maya, Ciudad de México, Oaxaca y Los Cabos; Miami, Nueva York, Orlando, Las Vegas y Los Ángeles. Mantener también el contenido relevante ya publicado de otros destinos de estos países.

## Arquitectura existente y grupos temáticos

El sitio usa generación estática de Astro, JSON bilingüe, plan editorial, evidencia de investigación, manifiesto fotográfico y revisiones vinculadas al hash del artículo final. No requiere una reconstrucción, una base de datos ni servicios de pago.

Las páginas pilar utilizan las rutas ya existentes `/es/explorar/country-it/`, `country-jp`, `country-mx`, `country-us` y sus equivalentes `/en/explore/`. No crear un segundo índice que compita con esas URLs. `src/data/country-guides.ts` define sus textos localizados y agrupaciones; `CountryGuide.astro` muestra únicamente grupos con artículos publicados. Todos los artículos correspondientes tienen enlaces directos, con distinción de contenidos estacionales en los títulos. Los itinerarios enlazan a secciones reales de guías existentes. No enlazar al backlog ni crear páginas vacías para futuras categorías.

Los artículos de los cuatro países enlazan a su guía pilar desde la ruta de navegación y un enlace contextual. Se preservan sus enlaces relacionados. Las páginas pilar usan metadatos propios, CollectionPage/ItemList y BreadcrumbList; los artículos conservan Article y sus fechas, con breadcrumb de país cuando corresponde. El sitemap conserva las URLs y añade alternates de idioma para los países.

Para un artículo especializado nuevo, el tema tiene ID, intención, títulos y slugs propios y puede declarar `destinationId` con el ID de una ciudad ya existente. Su `placeCount` pertenece al tema. El destino compartido no genera otra ficha de ciudad; su página reúne todas sus guías. Las fotos se verifican contra el destino real. Los temas antiguos mantienen sus IDs y URLs: no migrarlos por conveniencia.

## Selección y publicación

La programación se conserva: dos originales nuevos al día a las 12:00 de Miami, America/New_York. Una tanda manual mayor solo se realiza por pedido explícito. Contar todos los temas nuevos únicos verificados en la fecha local, incluidos los manuales, y evitar repeticiones de una ejecución diaria. Conservar leases y archivos de reservas anteriores.

Antes de reservar, inventariar el país y la intención, revisar el backlog y añadir los temas elegidos al plan. `npm run editorial:batch -- 2` solo reserva y puede devolver un lote anterior: inspeccionarlo. La política de selección del repositorio prioriza los cuatro países, alterna según las publicaciones anteriores y favorece el progreso de los grupos. No modifica una tarea externa ni genera artículos automáticamente.

Variar listas útiles de cinco, siete, diez u otra cantidad de lugares, artículos especializados e itinerarios de tres, cinco, siete o diez días cuando su alcance los justifique. No usar siempre «en dos días». El número de una lista debe coincidir con los lugares realmente investigados y desarrollados, cada uno con fotografía propia pertinente.

## Calidad, alcance y SEO

No existe una cantidad fija de palabras que garantice el posicionamiento en Google. Elegir la profundidad según la consulta; omitir repeticiones y relleno. Un tema complejo puede necesitar 1.500–3.000 palabras o más y una pregunta concreta puede resolverse con menos. Conservar las comprobaciones de estructura, fuentes actuales, licencias, originalidad, traducciones completas y revisión editorial; la longitud por sí sola no acredita calidad.

Cada publicación debe tener intención distinta, keyword y términos relacionados naturales, títulos y metadescripciones únicos por idioma, un H1, encabezados organizados, slugs localizados, canonical, hreflang recíprocos, JSON-LD pertinente, índice si resulta útil, imágenes optimizadas con ALT y dimensiones, breadcrumbs y enlaces internos existentes y relevantes. No refrescar fechas de artículos anteriores sin cambios sustantivos.

Investigar fuentes oficiales y conservar HTTP, URL final, fecha, hashes, hechos y extractos leídos. Registrar fallos, no inventar precios, horarios, direcciones, visados, experiencia personal, volumen de búsquedas ni rankings. Identificar incertidumbre u omitir el dato. Comparar entradas y condiciones reales; no reutilizar precios antiguos por comodidad.

Solo fotografías documentales pertinentes con derechos comprobados, crédito y derivados optimizados. Una licencia de una foto no convierte una imagen en evidencia de un evento o condición actual. No usar imágenes generadas como documentación real.

## Automatización externa

La lectura del programador confirmó la tarea «Publicar 2 artículos de viajes» habilitada y con su horario de mediodía de Miami. Su prompt guardado todavía pide rotación mundial. No se modificaron la tarea, sus credenciales ni su horario. `docs/DAILY-PUBLISHING-PROMPT.md` contiene el texto para sustituir únicamente el prompt en la misma tarea externa. No crear otra automatización. El repositorio actualiza sus instrucciones y selector editorial, pero no administra el programador externo.

No inferir autonomía desatendida de `last_run_time`: la consulta no expone un registro de corrida ni un resultado atribuible a este chat. Verificar una ejecución real y ambos despliegues antes de afirmar publicación. Las URLs deben probarse por HTTPS con fotos, búsqueda, destinos, idiomas, metadatos, sitemap y redirección www. Un push y el estado local `published` no acreditan éxito público.

## Preservación y comprobación

Conservar artículos, fechas, fotos, URLs, categorías, buscador, menús, selector de idiomas, identidad y diseño 3D. Mantener íntegros Adsterra y AdSense, posiciones, códigos y dimensiones; Analytics y su consentimiento; popunder desactivado; ambos proyectos existentes de Cloudflare y DNS.

Ejecutar los controles del repositorio y `npm run build:release`, más pruebas de grupos temáticos, enlaces, metadatos, idiomas y móvil. Revisar todo el catálogo por desapariciones y conservar evidencia del commit servido por ambos proyectos. No prometer indexación rápida ni visitas. Search Console es la fuente para evaluar resultados cuando exista acceso real a sus datos; no contratar APIs ni servicios nuevos para sustituirlo.

## Resultado verificado de la primera implementación

El 5 de noviembre de 2026, la tanda manual de cinco añadió Milán, Costa Amalfitana, entorno del Fuji, Cancún y Orlando. Ambos proyectos de Cloudflare y las diez versiones se verificaron públicamente. El inventario prioritario queda en Italia: 8/30; Japón: 8/25; México: 7/25; Estados Unidos: 12/20. Son 35 originales y 70 versiones; faltan 65 originales. El catálogo internacional conserva 153 originales y 306 versiones. La auditoría inicial de 30/100 y sus 70 candidatos se conservan como punto de partida; cinco candidatos ahora están publicados y 65 pendientes de investigación. Ver `editorial/verification/2026-11-05-priority-five-publication.json` y `docs/STATUS.md`.

## Siete adicionales verificados el 5 de noviembre

Por pedido manual explícito se añadieron Verona, Pisa, Kanazawa, Riviera Maya, Oaxaca, Los Cabos y Los Ángeles, con catorce versiones completas y 39 lugares fotografiados. Los títulos responden a consultas de qué ver y listas de cinco/siete lugares; no son un ranking de demanda. La cobertura prioritaria sube a Italia 10/30, Japón 9/25, México 10/25 y Estados Unidos 13/20: 42/100, con 58 pendientes. El catálogo internacional conserva todo lo anterior y llega a 160 originales/320 versiones. Los candidatos sustituidos se conservan aplazados con su motivo; no se confunden con publicaciones. Ambos proyectos y las catorce URLs fueron comprobados. Evidencia: `editorial/verification/2026-11-05-seven-more-publication.json`. La tarea externa y la frecuencia diaria no cambiaron.

## Tres temas navideños adicionales verificados

El 5 de noviembre se publicaron Venecia, Osaka y Miami para Navidad, con seis versiones completas y nueve fotos documentales. Se usan las ciudades existentes y se preservan las consultas permanentes del backlog, sin marcarlas falsamente como resueltas por guías estacionales. La cobertura queda en Italia 11/30, Japón 10/25, México 10/25 y Estados Unidos 14/20: 45/100, con 55 originales para la meta. El catálogo global suma 163 originales y 326 versiones. Ambos proyectos y las seis URLs se verificaron. La frecuencia diaria permanece igual. Evidencia: `editorial/verification/2026-11-05-christmas-three-publication.json`.

## Tres ciudades nuevas verificadas

El 5 de noviembre se publicaron Guanajuato, Lucca y Nikko: tres guías con cinco lugares cada una y seis versiones completas ES/EN, 18 documentos oficiales y 15 fotos documentales. Cobertura: Italia 12/30, Japón 11/25, México 11/25 y Estados Unidos 14/20: 48/100, faltan 52. El backlog previo permanece íntegro. El catálogo suma 166 originales y 332 versiones. Ambos proyectos, seis URLs, fotos, descubrimiento interno y metadatos se verificaron. Frecuencia diaria sin cambios. Evidencia: `editorial/verification/2026-11-05-new-three-publication.json`.

## Dos temas verificados el 6 de noviembre

San Diego y San Miguel de Allende se publicaron con cuatro versiones completas y doce lugares fotografiados. La instrucción posterior de dos prevaleció sobre la reserva inicial de tres; Siena queda pendiente fuera de las páginas y activos públicos. Cobertura real: Italia 12/30, Japón 11/25, México 12/25 y Estados Unidos 15/20: 50/100, faltan 50. Se preservan los 73 candidatos previos y todos los contenidos publicados. Catálogo 168 originales/336 versiones. Ambos proyectos y las cuatro URLs se verificaron. La frecuencia diaria no cambió. Evidencia: `editorial/verification/2026-11-06-two-publication.json`.

## Cinco originales navideños adicionales, 6 de noviembre

Turín, Nápoles, Yokohama, Boston y San Francisco tienen diez versiones completas y quince lugares con fotografías documentales propias. Títulos, slugs y metadatos localizados, calendarios confirmados y diferencias prácticas de acceso. La solicitud manual expresa de cinco es adicional a los dos temas verificados antes; no cambia la frecuencia diaria. Cobertura real: Italia 14/30, Japón 12/25, México 12/25 y Estados Unidos 17/20: 55/100, faltan 45. Se preservan los 73 candidatos previos, las reservas y todo el contenido publicado. Catálogo: 173 originales/346 versiones; Navidad: 50 originales. Ambos proyectos y las diez URLs se verificaron. Evidencia: `editorial/verification/2026-11-06-christmas-five-publication.json`.

## Dos originales verificados el 7 de noviembre

Siena y el traslado Osaka–Nara tienen cuatro versiones completas y siete lugares/estaciones con fotografías documentales propias. Siena reutiliza su preparación conservada y Nara añade una consulta de transporte diferenciada de la guía de visitas. Las páginas y portadas de destinos previos se preservan. Censo inicial del día de Nueva York: cero; final: dos. Cobertura: Italia 15/30, Japón 13/25, México 12/25 y Estados Unidos 17/20: 57/100, faltan 43. Los 73 candidatos anteriores permanecen intactos; el alcance publicado de Osaka–Nara queda documentado sin dar por resueltas otras consultas de transporte. Catálogo: 175 originales/350 versiones. Ambos proyectos, cuatro URLs, sitemap, fotos y navegación verificados. Frecuencia y tarea externa sin cambios. Evidencia: `editorial/verification/2026-11-07-two-publication.json`.

## Cuatro guías permanentes y tres de Navidad, pedido manual adicional

El 7 de noviembre se verificaron Bolonia, Takayama, Puebla y Washington D. C., más Navidad en Verona, Fukuoka y Filadelfia: siete originales, catorce versiones y 29 lugares con foto documental. El pedido explícito es adicional a los dos originales diarios anteriores; no cambia frecuencia ni tarea externa. Cobertura: Italia 17/30, Japón 15/25, México 13/25 y Estados Unidos 19/20: 64/100, faltan 36. Se conservan los 73 candidatos y todos los artículos y fechas previos; las guías estacionales no dan por resueltas consultas permanentes ajenas. Catálogo: 182 originales/364 versiones; Navidad: 53 originales. Ambos proyectos, catorce URLs, fotos, descubrimiento interno y SEO verificados. Evidencia: `editorial/verification/2026-11-07-seven-publication.json`.

## Dos ciudades nuevas, 8 de noviembre de 2026

Verificadas Querétaro y Padua, dos originales diarios y cuatro versiones, con cinco lugares y foto documental individual por guía. Consultas nuevas de ciudades ausentes del catálogo; se conserva el backlog de 73 candidatos y todo el contenido anterior. Cobertura: Italia 18/30, Japón 15/25, México 14/25 y Estados Unidos 19/20: 66/100, faltan 34. Catálogo: 184 originales/368 versiones; Navidad: 53 originales anteriores conservados. Ambos proyectos, las cuatro URLs, imágenes, descubrimiento interno y SEO verificados. La tarea de dos originales a las 12:00 de Miami no cambia. Evidencia: `editorial/verification/2026-11-08-two-publication.json`.

## Dos originales manuales adicionales: Sapporo y Nueva Orleans

El 8 de noviembre se verificaron dos originales nuevos y cuatro versiones por el nuevo pedido directo posterior a la tanda diaria. No cambia la programación: se conserva el lote previo y se cuentan cuatro originales únicos del día de Nueva York. Diez lugares con foto documental propia, dieciséis documentos oficiales y veintinueve variantes optimizadas. Cobertura: Italia 18/30, Japón 16/25, México 14/25 y Estados Unidos 20/20: 68/100, faltan 32. Catálogo: 186 originales/372 versiones; los 53 de Navidad y el backlog de 73 candidatos se conservan. Ambos proyectos, las cuatro URLs, fotos y SEO verificados. Evidencia: `editorial/verification/2026-11-08-manual-two-publication.json`.

## Dos originales diarios verificados: 9 de noviembre de 2026

Morelia y Bérgamo añaden dos originales y cuatro versiones completas ES/EN. El censo inicial fue cero; el total único verificado del día de Nueva York queda en dos. Se conservan todos los lotes anteriores y la frecuencia de dos originales al mediodía de Miami. Diez lugares cuentan con fotos documentales propias, treinta variantes optimizadas y 17 documentos oficiales citados. Cobertura: Italia 19/30, Japón 16/25, México 15/25 y Estados Unidos 20/20: 70/100; faltan 30. Catálogo: 188 originales/376 versiones, con los 53 de Navidad y el backlog de 73 candidatos intactos. La auditoría técnica SEO ya publicada y sus correcciones se mantienen. Evidencia: `editorial/verification/2026-11-09-publication.json`.

## Tres originales manuales verificados: 10 de noviembre de 2026

Matsumoto, Pátzcuaro y Perugia añaden tres originales y seis versiones completas; 15 lugares tienen fotos propias, 51 WebP responsivos y 24 documentos oficiales citados. Cobertura: Italia 20/30, Japón 17/25, México 16/25 y Estados Unidos 20/20: 73/100; faltan 27. Catálogo 191/382, con 53 originales de Navidad intactos. Los 73 registros del backlog y los pedidos anteriores permanecen sin cambios; únicamente latestVerifiedCoverage se actualizó después de las pruebas públicas. Frecuencia diaria de dos al mediodía de Miami intacta. Evidencia: `editorial/verification/2026-11-10-manual-three-publication.json`.


## Dos ciudades nuevas verificadas: 11 de noviembre de 2026

León, Guanajuato, e Himeji añaden dos originales y cuatro versiones completas después de un censo diario inicial de cero. Diez lugares tienen fotos documentales individuales y se citan 23 documentos oficiales. Cobertura verificada: Italia 20/30, Japón 18/25, México 17/25 y Estados Unidos 20/20; 75/100 y 25 pendientes. El catálogo conserva 193 originales y 386 versiones. Los 73 registros previos del backlog, los lotes anteriores y la frecuencia siguen intactos. Ambos proyectos, las cuatro URLs nuevas y toda la indexabilidad técnica de las 910 URLs públicas del sitemap fueron comprobados. Las correcciones de títulos de países no implican una causa demostrada del descenso de impresiones ni una promesa de indexación. Evidencia: `editorial/verification/2026-11-11-publication.json` y `editorial/verification/2026-11-11-seo-audit.json`.


## Dos originales mundiales: 12 de noviembre de 2026

Dos guías nuevas verificadas: Braga (Portugal) y Fez (Marruecos), con cuatro versiones completas y 10 fotografías documentales individuales. Se aplica el límite vigente de dos originales sin modificar la estrategia general ni el horario. La cobertura prioritaria permanece en Italia 20/30, Japón 18/25, México 17/25 y Estados Unidos 20/20: 75/100 y 25 pendientes. Los 73 registros anteriores del backlog, las reservas e historiales se conservan. Las 918 URLs públicas del sitemap y las cuatro combinaciones de idioma/tamaño de pantalla se comprobaron sin afirmar indexación o tráfico de Google. George Town y los diez temas preparados de Año Nuevo permanecen privados y no se cuentan como publicados. Evidencia: `editorial/verification/2026-11-12-publication.json`.


## Cinco originales manuales de Año Nuevo: 12 de noviembre de 2026

Cinco necesidades estacionales distintas para Sídney, Singapur, Londres, Nueva York y Río. No se publican cifras de volumen ni rankings de Google sin medición. Las ciudades conservan sus destinos y URLs; las diez guías ES/EN se incorporan a los enlaces HTML, búsqueda y sitemap. La orden manual de cinco originales mantiene el horario diario de dos y conserva la tanda de Braga y Fez ya verificada.

Cobertura prioritaria: Italia 20/30, Japón 18/25, México 17/25 y Estados Unidos 21/20. Hay 76 originales en esos países; al limitar la contribución de cada país a su meta se cubren 75 de 100 objetivos y quedan 25 faltantes. La guía estadounidense adicional no sustituye una faltante italiana, japonesa o mexicana. Los 73 registros del backlog y las historias anteriores se conservan. Evidencia: `editorial/verification/2026-11-12-manual-new-year-five-publication.json`.


## Quince originales festivos publicados el 12 de noviembre de 2026: cierre de verificación el 13

Quince necesidades estacionales distintas: diez guías de Año Nuevo y cinco nuevas de Navidad. Se conserva cada destino existente y se incorporan treinta URLs ES/EN a enlaces HTML, búsqueda y sitemap. No se publican cifras de búsquedas ni rankings sin medición. La orden manual no cambia la frecuencia diaria ni las siete publicaciones previamente verificadas el 12 de noviembre. Las quince guías se publicaron el día 12; el cierre de verificación del día 13 no cuenta como quince originales nuevos de ese día.

Cobertura prioritaria: Italia 20/30, Japón 19/25, México 17/25 y Estados Unidos 23/20. Los 79 originales reales cubren 76 de 100 objetivos al limitar cada país a su meta; faltan 24 objetivos específicos y sobran tres en Estados Unidos. Esos tres excesos no sustituyen guías italianas, japonesas o mexicanas. Se conservan 73 registros del backlog e historias anteriores. Evidencia: `editorial/verification/2026-11-12-manual-holidays-fifteen-publication.json`.


## Cinco guías prácticas extensas: 13 de noviembre de 2026

Coliseo/Foro, Uffizi y vaporetto desarrollan tres consultas especializadas del backlog; Higashiyama y Chapultepec añaden itinerarios por zona con decisiones de tiempo, acceso y visitas. Se mantienen las guías generales y sus URLs. Cobertura verificada: Italia 23/30, Japón 20/25, México 18/25 y Estados Unidos 23/20; 84 originales prioritarios y cobertura limitada por país de 81/100, con 19 pendientes. Las cinco publicaciones manuales no alteran la reserva diaria ni la programación. Evidencia: `editorial/verification/2026-11-13-manual-seo-five-publication.json`.


## Dos ciudades nuevas verificadas: 14 de noviembre de 2026

San Luis Potosí y Nagasaki añaden dos originales y cuatro versiones completas, publicados por primera vez el 14 de noviembre. Se retomó la reserva real del lote 2026-11-13 después del fallo de conexión del ejecutor; su identificador, createdAt y base original se conservaron y no se creó otra reserva. 10 fotografías documentales, 45 archivos optimizados y 25 documentos oficiales citados, con nueva comprobación factual del 14 según la evidencia real. Catálogo: 222 originales y 444 versiones. Ambos proyectos de Cloudflare completaron el commit `c9d9dabbc2529d42c8ea4aca290d417b867de273`; CI verificó 1.083 pruebas, incluidas las 948 de producción, y la compilación obligatoria produjo 982 páginas. Los controles locales nuevos fueron 107 unitarias, 28 de navegación, 8 casos de las guías nuevas y 3 reproducciones de los fallos anteriores: 146 casos; no se afirma una suite completa local de 948. Se conservaron las pruebas anteriores fallidas y no se cambiaron aserciones ni esperas. Se comprobaron 976 URLs públicas y 444 guías en HTML, fotografías, búsqueda, destinos, idiomas, móvil, escritorio y www. Se preservaron los 220 originales anteriores, incluidos los cinco manuales del 13 de noviembre, sus fechas, imágenes, diseño 3D, anuncios, consentimiento de Analytics y frecuencia de dos originales al mediodía de Miami. Las publicaciones anteriores no añaden originales a este día. No se afirma indexación de Google ni atribución desatendida verificada. Evidencia: `editorial/verification/2026-11-14-publication.json`.

Cobertura prioritaria: Italia 23/30, Japón 21/25, México 19/25 y Estados Unidos 23/20. Son 86 originales reales, 83 plazas limitadas por objetivo, 17 pendientes y 3 excedentes estadounidenses que no sustituyen destinos de otros países. Los 73 candidatos anteriores y todo el historial se conservaron.


## Dos ciudades nuevas verificadas: 15 de noviembre de 2026

Ferrara y Kurashiki añaden dos originales y cuatro versiones completas, publicados por primera vez el 15 de noviembre después de un censo de cero originales nuevos del día en America/New_York. 10 fotografías documentales, 50 archivos optimizados y 23 documentos oficiales citados con evidencia real. Catálogo: 224 originales y 448 versiones. Ambos proyectos existentes de Cloudflare completaron el commit `2d7b4a0f6d06842256448e7b9f88ef04383c89b5`; la compilación obligatoria produjo 990 páginas. GitHub Actions verificó 1.091 pruebas, incluidas 956 de publicación; los controles locales fueron 107 unitarias, 28 de navegación y 8 casos nuevos de publicación, 143 en total, sin afirmar una suite completa local. Se comprobaron 984 URLs del sitemap y 448 guías completas en HTML, fotografías, búsqueda, destinos, idiomas, móvil, escritorio y www. Se preservaron los 222 originales anteriores, sus fechas, imágenes, diseño 3D, anuncios, consentimiento de Analytics y frecuencia de dos originales al mediodía de Miami. No se afirma indexación de Google ni atribución desatendida verificada. Evidencia: `editorial/verification/2026-11-15-publication.json`.

Cobertura prioritaria: Italia 24/30, Japón 22/25, México 19/25 y Estados Unidos 23/20. Son 88 originales reales, 85 plazas limitadas por objetivo, 15 pendientes y 3 excedentes estadounidenses. Los 73 candidatos y todo el historial se conservaron.


## Dos ciudades nuevas verificadas: 16 de noviembre de 2026

Guadalajara y Rávena añaden dos originales y cuatro versiones completas, publicados por primera vez el 16 de noviembre después de un censo de cero originales nuevos del día en America/New_York. 10 fotografías documentales, 50 archivos optimizados y 19 documentos oficiales citados con evidencia real. Catálogo: 226 originales y 452 versiones. Ambos proyectos existentes de Cloudflare completaron el commit `15650e0a791006c38fe9eec04d2e3d22d4993b6a`; la compilación obligatoria produjo 998 páginas. GitHub Actions verificó 1.099 pruebas, incluidas 964 de publicación; los controles locales fueron 107 unitarias, 28 de navegación y 8 casos nuevos de publicación, 143 en total, sin afirmar una suite completa local. Se comprobaron 992 URLs del sitemap y 452 guías completas en HTML, fotografías, búsqueda, destinos, idiomas, móvil, escritorio y www. Se preservaron los 224 originales anteriores, sus fechas, imágenes, diseño 3D, anuncios, consentimiento de Analytics y frecuencia de dos originales al mediodía de Miami. No se afirma indexación de Google ni atribución desatendida verificada. Evidencia: `editorial/verification/2026-11-16-publication.json`.

Cobertura prioritaria: Italia 25/30, Japón 22/25, México 20/25 y Estados Unidos 23/20. Son 90 originales reales, 87 plazas limitadas por objetivo, 13 pendientes y 3 excedentes estadounidenses. Los 73 candidatos y todo el historial se conservaron.


## Dos ciudades nuevas verificadas: 17 de noviembre de 2026

Kamakura y Zacatecas añaden dos originales y cuatro versiones completas, publicados por primera vez el 17 de noviembre después de un censo de cero originales nuevos del día en America/New_York. 10 fotografías documentales, 50 archivos optimizados y 19 documentos oficiales citados con evidencia real. Catálogo: 228 originales y 456 versiones. Ambos proyectos existentes de Cloudflare completaron el commit `fbe0e97d769c2976e69a18679f724e2d30d26e83`; la compilación obligatoria produjo 1006 páginas. GitHub Actions verificó 1.107 pruebas, incluidas 972 de publicación; los controles locales fueron 107 unitarias, 28 de navegación y 8 casos nuevos de publicación, 143 en total, sin afirmar una suite completa local. Se comprobaron 1000 URLs del sitemap y 456 guías completas en HTML, fotografías, búsqueda, destinos, idiomas, móvil, escritorio y www. Se preservaron los 226 originales anteriores, sus fechas, imágenes, diseño 3D, anuncios, consentimiento de Analytics y frecuencia de dos originales al mediodía de Miami. No se afirma indexación de Google ni atribución desatendida verificada. Evidencia: `editorial/verification/2026-11-17-publication.json`.

Cobertura prioritaria: Italia 25/30, Japón 23/25, México 21/25 y Estados Unidos 23/20. Son 92 originales reales, 89 plazas limitadas por objetivo, 11 pendientes y 3 excedentes estadounidenses. Los 73 candidatos y todo el historial se conservaron.


## Dos ciudades nuevas verificadas: 18 de noviembre de 2026

Mantua y Takamatsu añaden dos originales y cuatro versiones completas, publicados por primera vez el 18 de noviembre después de un censo de cero originales nuevos del día en America/New_York. 10 fotografías documentales, 50 archivos optimizados y 27 documentos oficiales citados con evidencia real. Catálogo: 230 originales y 460 versiones. Ambos proyectos existentes de Cloudflare completaron el commit `9267a5e47abd5ed0ebc4de7a227e8eff11a0cd27`; la compilación obligatoria produjo 1014 páginas. GitHub Actions verificó 1.115 pruebas, incluidas 980 de publicación; los controles locales fueron 107 unitarias, 28 de navegación y 8 casos nuevos de publicación, 143 en total, sin afirmar una suite completa local. Se comprobaron 1008 URLs del sitemap y 460 guías completas en HTML, fotografías, búsqueda, destinos, idiomas, móvil, escritorio y www. Se preservaron los 228 originales anteriores, sus fechas, imágenes, diseño 3D, anuncios, consentimiento de Analytics y frecuencia de dos originales al mediodía de Miami. No se afirma indexación de Google ni atribución desatendida verificada. Evidencia: `editorial/verification/2026-11-18-publication.json`.

Cobertura prioritaria: Italia 26/30, Japón 24/25, México 21/25 y Estados Unidos 23/20. Son 94 originales reales, 91 plazas limitadas por objetivo, 9 pendientes y 3 excedentes estadounidenses. Los 73 candidatos y todo el historial se conservaron.


## Dos ciudades nuevas verificadas: 21 de noviembre de 2026

Cuernavaca y Asís añaden dos originales y cuatro versiones completas, publicados por primera vez el 21 de noviembre tras retomar la reserva original del 19 de noviembre y después de un censo de cero originales nuevos del día en America/New_York. 10 fotografías documentales, 50 archivos optimizados y 21 documentos oficiales citados con evidencia real. Catálogo: 232 originales y 464 versiones. Ambos proyectos existentes de Cloudflare completaron el commit `a4c5490f66a8f08d124339d2c4a1579cee7bfe24`; la compilación obligatoria produjo 1022 páginas. GitHub Actions verificó 1.123 pruebas, incluidas 988 de publicación; los controles locales fueron 107 unitarias, 28 de navegación y 8 casos nuevos de publicación, 143 en total, sin afirmar una suite completa local. Se comprobaron 1016 URLs del sitemap y 464 guías completas en HTML, fotografías, búsqueda, destinos, idiomas, móvil, escritorio y www. Se preservaron los 230 originales anteriores, sus fechas, imágenes, diseño 3D, anuncios, consentimiento de Analytics y frecuencia de dos originales al mediodía de Miami. No se afirma indexación de Google ni atribución desatendida verificada. Evidencia: `editorial/verification/2026-11-21-publication.json`.

Cobertura prioritaria: Italia 27/30, Japón 24/25, México 22/25 y Estados Unidos 23/20. Son 96 originales reales, 93 plazas limitadas por objetivo, 7 pendientes y 3 excedentes estadounidenses. Los 73 candidatos y todo el historial se conservaron.


## Diez ciudades nuevas verificadas: 2026-11-21 — tanda manual adicional

palermo, kobe, veracruz, trieste, san-cristobal-de-las-casas, parma, auckland, durango, nice, rotterdam: 10 originales y 20 versiones completas, 50 fotografías documentales y 250 recursos optimizados, con 59 fuentes oficiales actuales. Catálogo: 242 originales / 484 versiones. Ambos proyectos Cloudflare completaron `ef3d256e20edcd059ee3b861b5e5cbba17d7d3f4`. Compilación: 1062 páginas; sitemap: 1056 URLs; guías completas en HTML: 484. Controles locales: 175 (sólo 40 casos de publicación enfocados); CI exacto: 1163 (1028 de publicación). Navegación pública: 40 recorridos, 46 capturas revisadas. Tanda adicional autorizada: 2 originales anteriores del mismo día + 10 nuevos = 12. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-21-manual-ten-cities-publication.json`.

Cobertura prioritaria: it 30/30, jp 25/25, mx 25/25, us 23/20. 100 plazas cubiertas, 0 pendientes, 3 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-22 — tanda diaria

savannah, sendai: 2 originales y 4 versiones completas, 10 fotografías documentales y 50 recursos optimizados, con 18 fuentes oficiales actuales. Catálogo: 244 originales / 488 versiones. Ambos proyectos Cloudflare completaron `07f64e7d2401b2dcd20fa041fa753b6715e97204`. Compilación: 1070 páginas; sitemap: 1064 URLs; guías completas en HTML: 488. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1171 (1036 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-22-publication.json`.

Cobertura prioritaria: it 30/30, jp 26/25, mx 25/25, us 24/20. 100 plazas cubiertas, 0 pendientes, 5 excedentes. Historial y candidatos conservados.


## Tres guías navideñas nuevas verificadas: 2026-11-22 — tanda manual adicional

salerno, christmas-sapporo, san-antonio: 3 originales y 6 versiones completas, 9 fotografías documentales y 45 recursos optimizados, con 17 fuentes oficiales actuales. Catálogo: 247 originales / 494 versiones. Ambos proyectos Cloudflare completaron `e6833ae324d0367ebcd34f3595470d0a80efb688`. Compilación: 1080 páginas; sitemap: 1074 URLs; guías completas en HTML: 494. Controles locales: 147 (sólo 12 casos de publicación enfocados); CI exacto: 1183 (1048 de publicación). Navegación pública: 12 recorridos, 18 capturas revisadas. Tanda adicional autorizada: 2 originales anteriores del mismo día + 3 nuevos = 5. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-22-manual-christmas-three-publication.json`.

Cobertura prioritaria: it 31/30, jp 27/25, mx 25/25, us 25/20. 100 plazas cubiertas, 0 pendientes, 8 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-23 — tanda diaria

campeche, vicenza: 2 originales y 4 versiones completas, 10 fotografías documentales y 50 recursos optimizados, con 12 fuentes oficiales actuales. Catálogo: 249 originales / 498 versiones. Ambos proyectos Cloudflare completaron `bf9a8f3ee5059393c73976cfb023c8a423591b94`. Compilación: 1088 páginas; sitemap: 1082 URLs; guías completas en HTML: 498. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1191 (1056 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-23-publication.json`.

Cobertura prioritaria: it 32/30, jp 27/25, mx 26/25, us 25/20. 100 plazas cubiertas, 0 pendientes, 10 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-24 — tanda diaria

nagoya, charleston: 2 originales y 4 versiones completas, 10 fotografías documentales y 50 recursos optimizados, con 16 fuentes oficiales actuales. Catálogo: 251 originales / 502 versiones. Ambos proyectos Cloudflare completaron `e18743836a229aa20b28d171fb890a7bb19dc20b`. Compilación: 1096 páginas; sitemap: 1090 URLs; guías completas en HTML: 502. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1199 (1064 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-24-publication.json`.

Cobertura prioritaria: it 32/30, jp 28/25, mx 26/25, us 26/20. 100 plazas cubiertas, 0 pendientes, 12 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-25 — tanda diaria

aguascalientes, trento: 2 originales y 4 versiones completas, 10 fotografías documentales y 49 recursos optimizados, con 16 fuentes oficiales actuales. Catálogo: 253 originales / 506 versiones. Ambos proyectos Cloudflare completaron `5664f2f7b9c371f91bb72edcb2728475cb905c20`. Compilación: 1104 páginas; sitemap: 1098 URLs; guías completas en HTML: 506. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1207 (1072 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-25-publication.json`.

Cobertura prioritaria: it 33/30, jp 28/25, mx 27/25, us 26/20. 100 plazas cubiertas, 0 pendientes, 14 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-26 — tanda diaria

okayama, nelson: 2 originales y 4 versiones completas, 10 fotografías documentales y 50 recursos optimizados, con 17 fuentes oficiales actuales. Catálogo: 255 originales / 510 versiones. Ambos proyectos Cloudflare completaron `aa6067c7ee749c3f6e3740950b913c726bbd02ed`. Compilación: 1112 páginas; sitemap: 1106 URLs; guías completas en HTML: 510. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1215 (1080 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-26-publication.json`.

Cobertura prioritaria: it 33/30, jp 29/25, mx 27/25, us 26/20. 100 plazas cubiertas, 0 pendientes, 15 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-27 — tanda diaria

brescia, stellenbosch: 2 originales y 4 versiones completas, 10 fotografías documentales y 50 recursos optimizados, con 14 fuentes oficiales actuales. Catálogo: 257 originales / 514 versiones. Ambos proyectos Cloudflare completaron `78f89689cfb98181cfbb427d63952c30e33f9ea1`. Compilación: 1120 páginas; sitemap: 1114 URLs; guías completas en HTML: 514. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1223 (1088 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-27-publication.json`.

Cobertura prioritaria: it 34/30, jp 29/25, mx 27/25, us 26/20. 100 plazas cubiertas, 0 pendientes, 16 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-28 — tanda diaria

valladolid-yucatan, matsue: 2 originales y 4 versiones completas, 10 fotografías documentales y 50 recursos optimizados, con 13 fuentes oficiales actuales. Catálogo: 259 originales / 518 versiones. Ambos proyectos Cloudflare completaron `951dc12f1bc15bc40cc10f69509a6ad454df213c`. Compilación: 1128 páginas; sitemap: 1122 URLs; guías completas en HTML: 518. Controles locales: 143 (sólo 8 casos de publicación enfocados); CI exacto: 1231 (1096 de publicación). Navegación pública: 8 recorridos, 14 capturas revisadas. Censo del día de Nueva York: 0 originales previamente verificados + 2 nuevos = 2. Se conservan todos los originales previos, fechas, recursos, diseño, anuncios, Analytics/consentimiento y programación diaria de dos. No se afirma indexación, viralidad, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-28-publication.json`.

Cobertura prioritaria: it 34/30, jp 30/25, mx 28/25, us 26/20. 100 plazas cubiertas, 0 pendientes, 18 excedentes. Historial y candidatos conservados.


## Dos guías nuevas verificadas: 2026-11-29 — tanda diaria

St. Augustine y Lecce: dos originales y cuatro versiones completas, con 14 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 261 originales y 522 versiones. Ambos proyectos Cloudflare completaron `2bf243c87cbff61b806f5ffd431d68e5afd9fed3`. Sitemap: 1130 URLs. Guías completas en HTML: 522. CI: 1239 pruebas (1104 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-29-publication.json`.


## Dos guías nuevas verificadas: 2026-11-30 — tanda diaria

Taxco y Kumamoto: dos originales y cuatro versiones completas, con 17 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 263 originales y 526 versiones. Ambos proyectos Cloudflare completaron `23598b1d0d97384ab50819e4ff91e1ca1a7534eb`. Sitemap: 1138 URLs. Guías completas en HTML: 526. CI: 1247 pruebas (1112 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-11-30-publication.json`.


## Dos guías nuevas verificadas: 2026-12-01 — tanda diaria

Arezzo y Pittsburgh: dos originales y cuatro versiones completas, con 18 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 265 originales y 530 versiones. Ambos proyectos Cloudflare completaron `34070e3db637977f9c79ce889536652e8a52a8fb`. Sitemap: 1146 URLs. Guías completas en HTML: 530. CI: 1255 pruebas (1120 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-01-publication.json`.


## Dos guías nuevas verificadas: 2026-12-02 — tanda diaria

Izamal y Matsuyama: dos originales y cuatro versiones completas, con 20 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 267 originales y 534 versiones. Ambos proyectos Cloudflare completaron `f14ff322852186a080e971a9c417cecddd12b948`. Sitemap: 1154 URLs. Guías completas en HTML: 534. CI: 1263 pruebas (1128 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-02-publication.json`.


## Dos guías nuevas verificadas: 2026-12-03 — tanda diaria

Orvieto y Providence: dos originales y cuatro versiones completas, con 21 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 269 originales y 538 versiones. Ambos proyectos Cloudflare completaron `c528dbfbad283a91cda15bbbb22bd642ec11be4b`. Sitemap: 1162 URLs. Guías completas en HTML: 538. CI: 1271 pruebas (1136 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-03-publication.json`.


## Dos guías nuevas verificadas: 2026-12-04 — tanda diaria

Cholula y Uji: dos originales y cuatro versiones completas, con 19 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 271 originales y 542 versiones. Ambos proyectos Cloudflare completaron `8b7aefd3f33c2a2d5a630483feb8803fb59bb08e`. Sitemap: 1170 URLs. Guías completas en HTML: 542. CI: 1279 pruebas (1144 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-04-publication.json`.


## Dos guías nuevas verificadas: 2026-12-05 — tanda diaria

Viterbo y Santa Fe, Nuevo México: dos originales y cuatro versiones completas, con 17 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 273 originales y 546 versiones. Ambos proyectos Cloudflare completaron `3f36be95f325019759151e46ae30d490f214810b`. Sitemap: 1178 URLs. Guías completas en HTML: 546. CI: 1287 pruebas (1152 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-05-publication.json`.


## Dos guías nuevas verificadas: 2026-12-07 — tanda diaria

Tlaxcala y Hagi: dos originales y cuatro versiones completas, con 21 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 275 originales y 550 versiones. Ambos proyectos Cloudflare completaron `fc7d52e3a51eeba8d44eaaf7386f9973856d0959`. Sitemap: 1186 URLs. Guías completas en HTML: 550. CI: 1295 pruebas (1160 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-07-publication.json`.


## Dos guías nuevas verificadas: 2026-12-10 — tanda diaria

Spoleto y Portland, Maine: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 277 originales y 554 versiones. Ambos proyectos Cloudflare completaron `5dfe8a7368e2d8b68af97a5fa9763c0a8a2b18a3`. Sitemap: 1194 URLs. Guías completas en HTML: 554. CI: 1303 pruebas (1168 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-10-publication.json`.


## Dos guías nuevas verificadas: 2026-12-11 — tanda diaria

Xalapa y Ise: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 279 originales y 558 versiones. Ambos proyectos Cloudflare completaron `c48df8c146a6ad15ab6c71f0169a03ce2bc64fbf`. Sitemap: 1202 URLs. Guías completas en HTML: 558. CI: 1311 pruebas (1176 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-11-publication.json`.


## Dos guías nuevas verificadas: 2026-12-12 — tanda diaria

Módena y Richmond, Virginia: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 281 originales y 562 versiones. Ambos proyectos Cloudflare completaron `b0fe6f11b051f26531d3099dcfb08a9658ac8d8f`. Sitemap: 1210 URLs. Guías completas en HTML: 562. CI: 1319 pruebas (1184 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-12-publication.json`.


## Dos guías nuevas verificadas: 2026-12-13 — tanda diaria

Monterrey y Kagoshima: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 283 originales y 566 versiones. Ambos proyectos Cloudflare completaron `21890e727d27fa4d0c1a6f248219f3cea509564b`. Sitemap: 1218 URLs. Guías completas en HTML: 566. CI: 1327 pruebas (1192 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-13-publication.json`.


## Dos guías nuevas verificadas: 2026-12-14 — tanda diaria

Treviso y Raleigh: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 285 originales y 570 versiones. Ambos proyectos Cloudflare completaron `55a3f104410063417562c273412b53d4c51215bc`. Sitemap: 1226 URLs. Guías completas en HTML: 570. CI: 1335 pruebas (1200 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-14-publication.json`.


## Dos guías nuevas verificadas: 2026-12-15 — tanda diaria

Orizaba y Toyama: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 287 originales y 574 versiones. Ambos proyectos Cloudflare completaron `dca174ac710ee55f205ab912dc806822e1b3c7b7`. Sitemap: 1234 URLs. Guías completas en HTML: 574. CI: 1343 pruebas (1208 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-15-publication.json`.


## Dos guías nuevas verificadas: 2026-12-17 — tanda diaria

Cremona y Tucson: dos originales y cuatro versiones completas, con 18 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 289 originales y 578 versiones. Ambos proyectos Cloudflare completaron `a1f4be26dda137e22ec6642d8a84ea3616426d64`. Sitemap: 1242 URLs. Guías completas en HTML: 578. CI: 1351 pruebas (1216 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-17-publication.json`.


## Dos guías nuevas verificadas: 2026-12-18 — tanda diaria

Colima y Ōtsu: dos originales y cuatro versiones completas, con 18 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 291 originales y 582 versiones. Ambos proyectos Cloudflare completaron `cbecc46a54d5d161e9d09f43a8d66f6a9cf7e94c`. Sitemap: 1250 URLs. Guías completas en HTML: 582. CI: 1359 pruebas (1224 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-18-publication.json`.


## Dos guías nuevas verificadas: 2026-12-19 — tanda diaria

Pavía y Annapolis: dos originales y cuatro versiones completas, con 19 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 293 originales y 586 versiones. Ambos proyectos Cloudflare completaron `09d48915dbfec1d1443725776093a35e7bc6c014`. Sitemap: 1258 URLs. Guías completas en HTML: 586. CI: 1367 pruebas (1232 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-19-publication.json`.


## Dos guías nuevas verificadas: 2026-12-20 — tanda diaria

Saltillo y Fukui: dos originales y cuatro versiones completas, con 15 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 295 originales y 590 versiones. Ambos proyectos Cloudflare completaron `140aa2bb4c860ef8e5d0e8b3298ae0b1c7232529`. Sitemap: 1266 URLs. Guías completas en HTML: 590. CI: 1375 pruebas (1240 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-20-publication.json`.


## Dos guías nuevas verificadas: 2026-12-21 — tanda diaria

Gubbio y Tacoma: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 297 originales y 594 versiones. Ambos proyectos Cloudflare completaron `9a7208863e8edcff4afe189b78672b263c198fd0`. Sitemap: 1274 URLs. Guías completas en HTML: 594. CI: 1383 pruebas (1248 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-21-publication.json`.


## Dos guías nuevas verificadas: 2026-12-22 — tanda diaria

Pachuca y Nagano: dos originales y cuatro versiones completas, con 17 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 299 originales y 598 versiones. Ambos proyectos Cloudflare completaron `c866780e8311e029cc933bf3c106b055f62ab35e`. Sitemap: 1282 URLs. Guías completas en HTML: 598. CI: 1391 pruebas (1256 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-22-publication.json`.


## Dos guías nuevas verificadas: 2026-12-23 — tanda diaria

Genoa y Baltimore: dos originales y cuatro versiones completas, con 17 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 301 originales y 602 versiones. Ambos proyectos Cloudflare completaron `3433a212c1df4bf211f0d0c2905761c660403eae`. Sitemap: 1290 URLs. Guías completas en HTML: 602. CI: 1399 pruebas (1264 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-23-publication.json`.


## Dos guías nuevas verificadas: 2026-12-25 — tanda diaria

Tepic y Yokosuka: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 303 originales y 606 versiones. Ambos proyectos Cloudflare completaron `b93b01a99e7d501721aee4778227aaa167351df3`. Sitemap: 1298 URLs. Guías completas en HTML: 606. CI: 1407 pruebas (1272 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-25-publication.json`.


## Dos guías nuevas verificadas: 2026-12-26 — tanda diaria

Rimini y St. Louis: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 305 originales y 610 versiones. Ambos proyectos Cloudflare completaron `8ca45154ad66eeddb813b1dc6ea01ce30a6ab6d9`. Sitemap: 1306 URLs. Guías completas en HTML: 610. CI: 1415 pruebas (1280 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-26-publication.json`.


## Dos guías nuevas verificadas: 2026-12-27 — tanda diaria

Toluca y Morioka: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 307 originales y 614 versiones. Ambos proyectos Cloudflare completaron `53bf7653653ae958bcc0bb772206ca636059a8f0`. Sitemap: 1314 URLs. Guías completas en HTML: 614. CI: 1423 pruebas (1288 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-27-publication.json`.


## Dos guías nuevas verificadas: 2026-12-28 — tanda diaria

Cagliari y Sacramento: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 309 originales y 618 versiones. Ambos proyectos Cloudflare completaron `aa4676d644fc5852a7369842b3693df3794ea2d0`. Sitemap: 1322 URLs. Guías completas en HTML: 618. CI: 1431 pruebas (1296 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-28-publication.json`.


## Dos guías nuevas verificadas: 2026-12-29 — tanda diaria

Mazatlán y Niigata: dos originales y cuatro versiones completas, con 18 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 311 originales y 622 versiones. Ambos proyectos Cloudflare completaron `9fd74148d96a8c6f1769eed9602e2eb81f7e22c0`. Sitemap: 1330 URLs. Guías completas en HTML: 622. CI: 1439 pruebas (1304 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-29-publication.json`.


## Dos guías nuevas verificadas: 2026-12-30 — tanda diaria

Siracusa y Cincinnati: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 313 originales y 626 versiones. Ambos proyectos Cloudflare completaron `85ef126c27773db62dff0c37ed0d9d1ab36a2332`. Sitemap: 1338 URLs. Guías completas en HTML: 626. CI: 1447 pruebas (1312 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-30-publication.json`.


## Dos guías nuevas verificadas: 2026-12-31 — tanda diaria

Chihuahua y Kochi: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 315 originales y 630 versiones. Ambos proyectos Cloudflare completaron `14b123ae3a5cd56dddb81b0c602189f66040fdc1`. Sitemap: 1346 URLs. Guías completas en HTML: 630. CI: 1455 pruebas (1320 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2026-12-31-publication.json`.


## Dos guías nuevas verificadas: 2027-01-01 — tanda diaria

Prato y Milwaukee: dos originales y cuatro versiones completas, con 17 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 317 originales y 634 versiones. Ambos proyectos Cloudflare completaron `c2c9533c9ee08466a785587c046d1e77cb929cda`. Sitemap: 1354 URLs. Guías completas en HTML: 634. CI: 1463 pruebas (1328 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2027-01-01-publication.json`.


## Dos guías nuevas verificadas: 2027-01-02 — tanda diaria

Villahermosa y Onomichi: dos originales y cuatro versiones completas, con 16 fuentes oficiales y 10 fotos documentales/50 archivos optimizados. Catálogo: 319 originales y 638 versiones. Ambos proyectos Cloudflare completaron `975b72b83ceeb7328ff9ef9ce00d7cfc28a86f9b`. Sitemap: 1362 URLs. Guías completas en HTML: 638. CI: 1471 pruebas (1336 de publicación); navegación pública: 8 recorridos y 14 capturas revisadas. Contenido, fechas, diseño, anuncios, Analytics/consentimiento y programación diaria de dos conservados. No se afirma indexación, demanda, posiciones, ingresos ni autonomía desatendida. Evidencia: `editorial/verification/2027-01-02-publication.json`.
