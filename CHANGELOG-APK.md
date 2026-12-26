# 📋 Changelog de Versiones — APK PalomaGest

Historial de versiones publicadas del APK de Android.

---

## [5.0.1] — 2026-12-26

### 🔧 Corrección de la web tras el lanzamiento + actualizador verificado

- **Web tras el lanzamiento**: si tenías la pestaña del navegador abierta durante la
  publicación de la 5.0.0, la app podía quedar en «error de aplicación» con parpadeo
  al arrancar y al entrar a cada módulo (los archivos de la versión vieja ya no
  existían en el servidor). Ahora la app se recupera sola: detecta ese caso y
  recarga la pestaña una sola vez de forma automática. (Esto era específico de la
  pestaña web — la PWA y la APK nunca pasaron por ese bucle.)
- **Actualizador in-app auditado y verificado**: el mecanismo de actualización de la
  APK fue revisado de punta a punta y confirmado correcto — la huella de integridad
  (SHA-256) se exige en tres capas, la descarga solo viene de GitHub Releases, y la
  instalación queda confinada al almacenamiento privado de la app. Ahora además con
  pruebas automatizadas en el CI (10 casos nuevos).
- **Técnica**: suite completa de 1.496 pruebas en verde; ningún cambio de datos ni
  de contratos. Actualización in-app directa desde la 5.0.0 (misma firma v2, misma
  sesión).

## [5.0.0] — 2026-12-20

### 🚀 LANZAMIENTO 5.0.0 — Fase H «Telemetría e integraciones»: tu palomar estrena chip/RFID, pistas GPS, API v1 y exportación a Excel

> Nota: versiónCode **50000** (regla `major·10000 + minor·100 + patch`). Actualización in-app
> directa desde la 4.33.0 (misma firma v2, misma sesión — no requiere desinstalar nada).

- **Telemetría GPS (P7-2 — Capturas → pestaña Telemetría)**: importa la pista de tu reloj
  (GPX 1.1 o KML) y la app resume la suelta — distancia, duración y desnivel con la misma
  fórmula del servidor. El archivo original se guarda comprimido y puedes re-descargarlo
  byte a byte tal como entró. Plan Free: 2 pistas; Pro: ilimitadas. (Función online: la
  importación necesita conexión.)
- **API v1 para tus scripts (P7-1 — Configuración → Sistema → «API e integraciones», Pro)**:
  crea tokens de acceso personal y consulta tus palomas y capturas desde fuera de la app
  con `Authorization: Bearer`. El token se muestra una sola vez al crearlo; puedes
  revocarlo al instante. Guía completa en docs/API-V1.md del repo.
- **Exportar a Excel (P7-3 — Configuración → Sistema, Pro)**: descarga tus palomas (con
  anilla, chip, linaje y fenotipo) o tus capturas (con clima y velocidad m/min) en CSV
  que se abre limpio en Excel — separador «;» y UTF-8.
- **Chip/RFID en cada ejemplar (P7-4)**: campo opcional en el alta y el perfil del
  ejemplar — la búsqueda del palomar también encuentra por chip, y funciona sin conexión
  como el resto de la ficha.
- **Tour V5**: el tutorial de bienvenida estrena la lámina del Copiloto IA y cuenta los
  poderes V5 reales de cada módulo (ADN/COI, retirada, temporadas y velocidad, clubes y
  tabla en vivo, subastas y perfil público).
- **Landing del lanzamiento**: la portada pública presenta la transformación completa con
  las cifras reales del producto (155 endpoints, 62 modelos, 4 canales).
- **Técnica**: migración 100% aditiva y reversible (deriva CERO contra el esquema);
  suite de 1.477 pruebas verde; i18n ES/EN. Con esta versión cierran las ocho fases
  (A→H) del plan V5 — de gestor de registros a plataforma del deporte.

## [4.33.0] — 2026-12-14

### 🤖 Fase G de la V5 «Copiloto IA»: tu palomar ahora conversa

- **Copiloto IA (P5-1)**: asistente en español sobre los datos REALES de tu cuenta —
  pregunta «¿cómo va mi palomar?», «¿qué reproducciones tengo activas?», «¿cómo van
  las capturas?», «¿cuánto he gastado este año?» y responde con agregaciones trazables
  (nunca inventa). Disponible en la app (Dashboard → Copiloto IA) y en el bot de
  Telegram con texto libre (cualquier mensaje que no sea comando).
- **Informe semanal (P5-2)**: cada lunes a las 09:00 el bot te trae las tres señales
  accionables — tendencia de capturas, alerta de consanguinidad (COI real de tus
  parejas activas) y retiradas/botiquín por vencer.
- **Análisis de foto (P5-3)**: valoración educativa de la foto del ejemplar (nitidez,
  exposición, encuadre) con consejos para la ficha — la foto no se guarda ni sale del
  servidor.
- **Cruce explicado (P5-4)**: top-3 de parejas para un ejemplar con su COI y la
  explicación legible de cada una (motor del planificador de genética).
- **Pronóstico de temporada (P5-5)**: proyección estadística con intervalos, siempre
  etiquetada como estimación — nunca promesa.
- Plan Pro con 30 consultas/día (app y bot comparten el cuadro). Privacidad: la
  pregunta nunca se guarda; auditoría sin datos personales (docs/COPILOTO-PRIVACIDAD.md).

## [4.32.1] — 2026-12-12

### 🏪 Fase F de la V5 «Comunidad»: el mercado se vuelve una plaza de verdad

> Nota técnica: el pipeline de la 4.32.0 falló antes de firmar la APK (la nueva
> página pública del palomar no era exportable al bundle estático); esta 4.32.1
> es el primer release instalable de la Fase F — incluye el fix y, de propina,
> los enlaces públicos compartidos desde la APK apuntan siempre al dominio web.

- **Subastas temporales** (Compra-Venta → pestaña Comunidad): subasta con precio
  inicial y cierre temporal (1 h a 30 días); la primera puja vale desde inicial +
  incremento y cada puja en los últimos 2 minutos EXTIENDE el cierre otros 2 minutos
  — nadie dispara en la campana. Publicar es Pro; **pujar es gratis**.
- **Ganador notificado por el bot**: al vencer el cierre, la app cierra la subasta, fija
  la puja ganadora y el ganador recibe el aviso «Subasta ganada» por Telegram.
- **Reputación de verdad**: tras confirmar el pago, el ganador valora al vendedor y el
  vendedor al ganador (1-5 estrellas + comentario) — el promedio como vendedor se ve EN
  cada anuncio del mercado y en cada subasta. La subasta ganada y no pagada deja
  constancia y afecta la reputación del comprador.
- **Perfil público del palomar (Pro)**: tu página /loft/tu-palomar con portada, hasta 6
  ejemplares destacados, estadísticas de temporada (con el ranking de velocidad en m/min)
  e insignias — compártela por WhatsApp/Telegram con previsualización de enlace.
- **Insignias por hitos reales**: 5 categorías (Palomar, Capturas, Pedigrí, Salud,
  Competición) × 4 niveles bronce-diamante, desbloqueadas por USAR la app de verdad (10
  palomas, 10 capturas, 5 camadas…). Botón «Evaluar hitos», vitrina con progreso al
  próximo nivel y aviso del bot al desbloquear.
- **«Se busca» comunitario**: alerta de paloma perdida por zona (texto libre, jamás
  coordenadas), anillo o color y foto — visible para toda la comunidad; márcala
  «¡Apareció!» al recuperarla. Free mantiene 2 alertas activas.
- **Anuncios destacados del mercado (Pro)**: tu anuncio encabeza la tira «Destacados»
  durante 7 días y caduca solo.
- **Técnica**: migración 100% aditiva y reversible (deriva CERO contra el esquema);
  suite de 1.383 pruebas verde; actualización in-app directa con verificación de
  integridad (misma firma, misma sesión).

---

## [4.31.0] — 2026-12-12

### 🏛️ Fase E de la V5 «Liga digital y clubes»: el club completo dentro de la app

- **Clubes digitales** (Competiciones → pestaña Clubes): funda tu club con slug público
  (la dirección de su página pública), reglamento y localidad; los miembros entran por
  **código de invitación** de 8 caracteres (un solo uso, 7 días de vida).
- **Torneos de temporada**: puntuación configurable por posición (por defecto 1º=10 ·
  2º=6 · 3º=4), jornadas con fecha y punto de suelta (solo el nombre), cierre y carga
  de resultados por el organizador.
- **Tabla de posiciones EN VIVO**: se recalcula con cada carga de resultados — puntos,
  medallero de victorias y desempates deportivos; la misma tabla sirve la página pública
  del club para compartir.
- **La compuerta de retirada EN USO**: la inscripción de un ejemplar al torneo queda
  bloqueada durante su ventana de retirada, con el medicamento y la fecha exacta de
  liberación — la pieza que exige todo organizador de torneos.
- **Auditoría de resultados**: cada carga queda registrada (quién, cuándo, resumen) —
  la confianza del club es parte del contrato.

---

## [4.30.1] — 2026-12-11

### 🐛 Corrección: pestañas «Prevención» y «Stock» cargando indefinidamente

- **Reporte del dueño**: al abrir las pestañas Prevención (calendario sanitario) y Stock
  (botiquín) del módulo Tratamientos, la sección quedaba cargando para siempre y el botón
  «Nuevo plan / Nuevo lote» nunca se habilitaba — no se podía crear nada.
- **Causa**: un bucle infinito de peticiones en el sistema de idiomas (la función de
  traducción se recreaba en cada render y re-disparaba la carga). Corregido en la raíz:
  ahora la sección carga al primer intento, el botón «Nuevo» queda habilitado y el
  listado se pide una sola vez por visita.
- **Prueba de regresión dedicada** (4 casos) verificada contra el código del bug; suite
  completa 1.303 pruebas verde. Parche puro: sin cambios de datos ni migraciones.

---

## [4.30.0] — 2026-12-10

### ⚡ Fase D de la V5 «Capturas pro»: tus sueltas se organizan solas

- **Temporadas y Jornadas** (Capturas → pestaña Temporadas): crea tu temporada y abre
  jornadas con punto de suelta (solo el NOMBRE, jamás coordenadas — privacidad por
  defecto), distancia y hora de suelta. El ciclo completo temporada → jornada → captura →
  cierre funciona **sin conexión** y sincroniza al reconectar.
- **Ranking de Velocidad**: cada captura dentro de una jornada con distancia y horas
  computa su velocidad en **metros por minuto** — la app rankea tus seductores por
  promedio y mejor marca, en la temporada y en cada jornada, offline con la misma
  fórmula del servidor.
- **Correlación clima en Estadísticas**: cada condición climática con sus capturas y la
  velocidad promedio de las que tienen jornada, más viento por dirección y temperatura
  por captura — la respuesta a «¿con qué clima rinde mi palomar?» está en tus datos.
- **Rivalidades opt-in** en cada captura: marca el rival presente (texto libre) — tus
  enfrentamientos quedan en tu cuenta (privados) y las Estadísticas los agrupan.
- **Entrenamientos** (pestaña nueva): el diario de tus tiradas de preparación con el
  grupo de ejemplares que participó, distancia y duración — offline como el resto.
- **Compatibilidad total**: las capturas existentes caen en la «temporada por omisión»
  sin reescribir nada; borrar una jornada deja sus capturas intactas (sueltas).

---

## [4.29.0] — 2026-12-09

### 🗓️ Fase C de la V5 «Salud 2.0»: de tratar a prevenir y a competir limpio

- **Calendario Sanitario Anual** (Tratamientos → pestaña Prevención): planes preventivos
  recurrentes para todo el palomar o un grupo (vacunación paramixo anual, desparasitación
  pre-temporada, ciclos contra la tricomoniasis) con próxima cita visible, pausa/reanudación
  y **recordatorio automático por el bot de Telegram** — el mismo pipeline que ya te avisa
  las dosis, sin configurar nada.
- **Período de Retirada** (la pieza que exige todo organizador): cada medicamento del
  vademécum trae sus días de retirada (orientativos: 10 para antimicrobianos, siguiendo la
  referencia del sector; ajustables a tu federación). Al registrar un tratamiento, la app
  marca la ventana en la que el ejemplar no compite: chip «⛔ Retirada hasta…» en la tarjeta,
  ficha con fecha de liberación y tarjeta «Salud» en el perfil con los días restantes.
- **La compuerta de competición queda montada y probada**: la inscripción a torneos
  (Fase E de la V5) usará esta ventana para avisar y bloquear — la regla ya está viva en
  el motor, con pruebas de bloqueo y liberación exacta al vencer.
- **Botiquín de medicamentos (plan Pro)**: frascos y sobres con fecha de vencimiento,
  avisos de «por vencer/vencido» y consumo que se descuenta solo al registrar tratamientos
  (un curso consume una unidad del lote más próximo a vencer).
- **Biblioteca médica ampliada**: las 9 fichas de enfermedades pasan a 14, cada una con
  prevención y guía por temporada (pre-temporada, cría u otoño), y el catálogo de
  medicamentos trae vía de administración y retirada.
- **Historia clínica consolidada** en la ficha de cada ejemplar: retirada activa,
  tratamientos activos y del historial, últimos episodios y próximas citas preventivas que
  le aplican — sobre el historial permanente de siempre, sin duplicar nada.
- **Técnica**: migración aditiva reversible validada en rama efímera de Neon; los
  tratamientos siguen offline-first (protocolos y botiquín son funciones online declaradas)
  y la suite de pruebas creció a 1.220 (antes 1.150).

---

## [4.28.0] — 2026-12-08

### 🧬 Fase B de la V5 «Genética»: tu palomar habla de números

- **COI de cada paloma**: coeficiente de consanguinidad calculado con el algoritmo
  tabular sobre 5 generaciones de tu genealogía — tarjeta «Genética» en el perfil con
  los ancestros comunes que lo causan y sección propia en el PDF exportado.
- **Planificador de cruces** (Reproducción → botón ADN): eliges la paloma ancla y la
  app evalúa TODAS las parejas posibles, las ordena de MENOS a MÁS consanguinidad y
  **explica cada recomendación** (ancestros compartidos, COI esperado de la camada,
  aviso de mismo linaje). Informa, nunca bloquea.
- **Pedigrí de 5 generaciones**: bisabuelos y tatarabuelos (31 posiciones) en el árbol
  del perfil como sección plegable «Profundidad de línea» y en el PDF certificado.
- **COI de la camada en el formulario de cría**: el número exacto junto al aviso de
  parentesco de siempre, antes de registrar el cruce.
- **Linaje y fenotipo**: linaje de cría, color de ojo y patrón de plumaje editables en
  el perfil de cada ejemplar (sincronizan offline como el resto).

---

## [4.27.0] — 2026-12-07

### 🌍 La app habla dos idiomas · 👥 y tu palomar puede tener equipo (Fase A de la V5)

- **Idioma / Language**: Configuración → Sistema → «Idioma / Language» — Español o
  English con **selección manual** (no el idioma del teléfono), el cambio se aplica
  **al instante** sin recargar la sesión y queda guardado en tu dispositivo. El menú,
  el dashboard y la Configuración ya están traducidos; las pantallas internas de los
  módulos se bilingüizan por bloques en las versiones siguientes.
- **Equipo del Palomar (Pro)**: invita a un cuidador con un **código de un solo uso**
  (vence en 7 días) — Configuración → Sistema → «Equipo del Palomar» → «Invitar
  cuidador» y comparte el código. El cuidador lo canjea en su propia cuenta
  («Unirse a un palomar») y **registra capturas en tu palomar desde su dispositivo**:
  tú las ves al instante y recibes una notificación cada vez que él registra.
- **El cuidador tiene permisos acotados**: lee tu palomar y registra capturas, PERO
  jamás ve tus finanzas ni borra nada; puedes **revocar su acceso cuando quieras** y el
  corte es inmediato. Su modo es online (el registro como cuidador necesita conexión) y
  sus datos offline propios siguen siendo suyos.
- Cimientos técnicos V5: esquema de datos extendido por adición (migración reversible
  que no toca ninguna tabla v4) y suite de pruebas ampliada a 1.119.

---

## [4.26.0] — 2026-12-06

### 🎓 Nuevo: tour de bienvenida al abrir la app por primera vez

- **Al entrar por primera vez** (después de la pantalla de presentación) ahora sale un tour
  que te explica la app módulo a módulo: cómo registrar una paloma, cómo funciona la
  reproducción, los tratamientos médicos, las capturas, las competiciones, la compra-venta,
  las estadísticas y la configuración — y al final queda en tu pantalla de inicio
- **Incluye la configuración inicial** del palomar que ya existía (colores, razas y datos
  base), ahora integrada al final del recorrido
- **Se muestra una sola vez** — vale para todas las cuentas, incluidas las que ya estaban
  registradas: al cerrarlo (por el final o por «Omitir») queda marcado como visto y no
  vuelve a salir solo
- **¿Lo quieres volver a ver?** Configuración → Sistema → «Tutorial de la App» →
  «Ver tutorial»: el repaso pasa por las mismas explicaciones (sin repetir la configuración
  ni duplicar tus datos) y te devuelve al inicio

## [4.25.2] — 2026-12-05

### 🤖 Arreglado: los botones del bot de Telegram no respondían

- **Síntoma**: al entrar con el código (patrón de WhatsApp Web), el mensaje del bot con el
  código llegaba bien, pero pulsar «✅ Conceder acceso» — una o muchas veces — no hacía
  NADA: el botón quedaba girando y la sesión nunca se abría
- **Causa**: el registro del bot en Telegram estaba desactualizado desde el 14 de
  noviembre: le faltaba declarar que quiere recibir las pulsaciones de botones, así que
  Telegram las descartaba en origen y el servidor nunca se enteraba de que tocaste el
  botón. Los botones de aprobar/rechazar licencias del administrador tenían exactamente
  el mismo problema
- **Arreglo**: el registro se corrigió (ahora llega cada pulsación) y quedó bajado a un
  script dentro del repo, con un test en el CI que avisa si alguna vez vuelve a
  desincronizarse — esta rotura no puede volver a colarse en silencio
- **Nota**: la corrección principal es del servidor (la web ya funciona); la APK nueva
  acompaña la versión para mantener las tres plataformas sincronizadas

## [4.25.1] — 2026-12-05

### 🔐 Arreglado: el inicio de sesión de la APK estaba roto (Telegram y Google)

- **Causa**: la app llamaba a la API desde su propio origen interno y el servidor de
  producción le pedía en cada llamada una verificación previa (preflight) que rechazaba
  una cabecera que la app envía SIEMPRE — el WebView bloqueaba TODAS las llamadas al
  servidor y el login moría en «Error de conexión» en los dos métodos (pedir el código
  de Telegram, y la validación final de la sesión de Google tras el regreso del
  navegador)
- **Arreglo**: el servidor admite ahora esa cabecera; el inicio de sesión con Telegram
  (código confirmado en el bot) y con Google vuelven a funcionar dentro de la APK — y
  con ellos, toda la comunicación de la app con el servidor
- **Protección nueva**: un test de paridad en el CI obliga a que cualquier cabecera
  futura que la app envíe quede admitida por el servidor en el mismo cambio — esta
  clase de rotura (web bien, APK muerta) no puede volver a colarse en silencio

## [4.25.0] — 2026-12-04

### 🔒 Remediación de la auditoría + tus cambios offline ya no se pierden

- **Cerrar sesión ya no borra tus cambios sin sincronizar**: si tienes pendientes, la app te pregunta — sincronizar y salir, conservarlos en el dispositivo o descartarlos tú mismo
- **Dispositivo compartido**: los pendientes de cada cuenta quedan guardados aparte (nadie más los ve) y se restauran al volver a entrar con esa cuenta
- **Las ediciones hechas sin conexión ya no desaparecen de la pantalla** cuando la app trae datos del servidor: se guardan con su versión base y el conflicto se resuelve mostrando ambas
- **Cuotas del plan Free a prueba de trucos**: no se superan ni con toques dobles ni registrando 3 pichones con cupo para 1, y las operaciones fallidas ya no gastan cupo del resto del lote
- **Premiaciones de rankings a prueba de duplicados** y empates con regla clara (quien empata, comparte puesto y premio)
- **Seguridad de sesión**: el canje de la sesión antigua es de una sola vez por token y el servidor se niega a arrancar con secretos de ejemplo
- **Importar respaldo rechaza archivos demasiado grandes antes de procesarlos** y el ejemplo de configuración vuelve a coincidir con el precio real (500 CUP)

## [4.24.0] — 2026-12-02

### 💰 Plan Pro a 1 USD al año + tarjetas premium + correcciones de pantalla

- **El plan Pro baja a 1 USD al año**: 1 qUSD en QvaPay, 50 Stars en Telegram y 500 CUP en el pago manual — si tenías una factura abierta al precio anterior, sigue siendo válida durante 30 días
- **Tarjetas de tus palomas más premium**: anillo iridiscente en la foto, destello al tocar, color del rol siempre presente y edad y color en chips elegantes
- **Corregido**: redactar anuncios largos ya no desborda la pantalla del panel de administración (Enviar y Cancelar siempre visibles)
- **Corregido**: la campanita de notificaciones ya no se desborda — Cerrar y Limpiar siempre a la vista con la lista haciendo su propio scroll

---

## [4.23.0] — 2026-12-02

### 🧾 Post-lanzamiento QvaPay — la contabilidad de cada cobro queda fiel para siempre

- **Cada cobro queda registrado con su importe exacto en el momento del pago** (QvaPay 4 qUSD · Telegram Stars 200 ⭐): si el precio del plan Pro cambia algún día, el historial contable de los pagos nunca se recalcula con el precio nuevo — cada cobro dice lo que se cobró de verdad
- **El negocio se monitoriza solo**: resumen semanal directo al Telegram del dueño (usuarios por identidad, sesiones activas por plataforma, conversión Free→Pro, cobros con importe y salud del servicio) y el día 1 de cada mes se exporta el cierre contable en CSV, listo para conciliar con el panel de QvaPay
- **Soporte de la Conversación con QvaPay preparado**: lectura del hilo con el equipo de QvaPay, respuesta y verificación de que el modo de prueba quedó apagado al publicar — la mini-app ya está operativa con 30 cuentas registradas
- Sin cambios visibles en la interfaz: misma app, mismo flujo — esta versión protege el registro fiscal del negocio y el monitoreo del servicio que tú usas

---

## [4.22.2] — 2026-12-02

### 🔄 Gran salto de sincronización — 4.14.0 → 4.22.2: todas las plataformas en la misma versión

- **Conflictos de sincronización campo a campo** (4.15.0): si editaste el mismo registro en dos dispositivos (tu teléfono y la web), ya no tienes que elegir a ciegas — ves la diferencia **campo por campo** ("Tuya: …" vs "Servidor: …") y decides qué conservar de cada lado. Un aviso naranja "N sin resolver" en la cabecera te recuerda las decisiones pendientes, y cada decisión queda registrada con su fecha (qué se decidió y cuándo)
- **Fotos procesadas EN el teléfono antes de subir** (4.20.0): una foto de cámara de 12 MP / 5 MB viaja como ~0,3–0,4 MB (**≈10× menos datos móviles**). Los GIF animados y los PNG con transparencia suben intactos, y ante cualquier fallo del procesado la foto original sube tal cual — el flujo de subida nunca se rompe
- **Listados por páginas, misma experiencia** (4.18.0): capturas, transacciones, tratamientos, reproducción y competiciones cargan de 100 en 100 con el mismo "cargar más" de siempre — con un palomar grande, la app responde igual de rápida que el primer día
- **Servidor a la par de tu palomar crecido** (4.19.0): índices medidos con datos reales — la página 50 de tu historial cuesta lo mismo que la primera, y las estadísticas de ventas responden −94 % de tiempo
- **Aviso veterinario unificado con el contrato** (4.22.0): el disclaimer del formulario de tratamientos llega del servidor con la redacción exacta del contrato; sin conexión, el respaldo local garantiza que el aviso jamás desaparece
- **Cuotas de protección en los reportes pesados** (4.17.0): estadísticas, panel y resúmenes tienen un tope por usuario con aviso claro al alcanzarlo — el fondo común (la BD compartida) queda protegido para todos
- **Endurecimiento de fondo** (4.21.1 + 4.22.2): logs del servidor sin identificadores tuyos, imágenes con allowlist de esquemas, dependencias auditadas en cada build y 10 hallazgos de seguridad corregidos — el backend al que se conecta tu APK quedó blindado de punta a punta

> Nota: esta release engloba las Fases 3 (rendimiento) y 4 (endurecimiento) del plan maestro. El resto de plataformas (web, mini-app de Telegram y mini-app de QvaPay — ya operativa) corrían en 4.22.2; con esta APK, **las cuatro plataformas vuelven a quedar sincronizadas en la misma versión**. Las APKs 4.14.0+ se actualizan solas desde la propia app (diálogo de actualización con verificación de integridad).

---

## [4.14.0] — 2026-12-01

### 🧹 Endurecimiento final — ninguna credencial vuelve a viajar por una URL

- **Fin del modo dual** (`PG-05`/`PG-06`/`PG-10`, plan fase 1 B6): las credenciales antiguas (JWT de 30 días) ya NO autentican — solo sirven **una vez** para canjearse por la nueva sesión al actualizar la app. La migración transparente de v4.13.0 sigue viva: tu sesión actual se canjea sola en el primer arranque
- **Retorno del login por App Link verificado solamente**: el esquema interno `palomagest://` se RETIRA del manifiesto — ninguna app maliciosa puede registrar el esquema y suplantar el retorno (`PG-10`)
- **Datos de Telegram con caducidad de 24 horas** (antes 7 días): se presentan UNA sola vez al entrar y la sesión propia (7 días deslizantes) hace el resto — un dato copiado ya no sirve durante días (`PG-06`)
- **IMPORTANTE — APK 4.12.0 o superior**: para entrar con Google se requiere esta versión o mayor (el retorno del login entra solo por el App Link verificado de v4.12.0+). Las versiones anteriores se actualizan solas desde la propia app — la actualización no requiere sesión
- Sin cambios visibles en la interfaz: misma app, mismo login — solo el transporte de la credencial queda blindado de punta a punta

---

## [4.13.0] — 2026-11-30

### 🔐 Almacenamiento seguro: tu sesión vive cifrada en el Keystore del dispositivo

- **Sesión cifrada a nivel de hardware**: el token de sesión deja de vivir en el localStorage del WebView (legible por cualquier código con acceso al contenedor) y pasa al **almacenamiento seguro respaldado por el Keystore de Android** (cifrado con clave no exportable, exclusiva de la app — PG-05)
- **Migración invisible**: al actualizar desde una versión anterior, tu sesión actual se canjea sola por la nueva en el primer arranque — **no tienes que volver a iniciar sesión**; la credencial vieja (JWT de 30 días) se retira y se limpia del almacenamiento antiguo automáticamente
- **Rotación y revocación reales**: la nueva sesión es un token opaco rotatorio (7 días deslizantes, tope de 30) que el servidor puede revocar — el JWT antiguo de 30 días no revocable queda atrás
- **Offline sin pérdida**: si el canje no puede correr al arrancar (sin red), la sesión vieja sigue funcionando y la migración se reintenta sola en el próximo arranque
- Sin cambios visibles en la interfaz: misma app, mismo login con Google y Telegram — solo cambia dónde y cómo vive tu sesión

---

## [4.12.0] — 2026-11-29

### 🔗 App Links verificados — la sesión vuelve por un código, no por el token

- **Retorno del login verificado** (`PG-10`, plan fase 1 B4): al entrar con Google, la sesión vuelve a la app por un **App Link verificado** (`https://gestiondepalomares.cu/auth/complete`) — Android solo lo entrega a esta APK (huella del certificado publicada por el web en `assetlinks.json`), ninguna app maliciosa puede suplantar el retorno
- **Ni el JWT ni el token viajan por URL**: viaja un **código de un solo uso de 60 s** con eco de nonce, que la app canjea al vuelo por su propia sesión nativa
- **Manifiesto con `autoVerify`**: esta release activa la verificación de dominio en Android (patrón `https://gestiondepalomares.cu/auth`) — tras instalar, Android la valida solo en unos 1-2 minutos con red
- **Respaldo conservado**: el esquema interno `palomagest://auth` sigue activo 2 versiones (usuarios con APK viejas); el almacenamiento seguro del token nativo llega con B5 en la próxima release
- El **shell canjea** `code+nonce` en `/api/auth/exchange` y guarda la sesión opaca rotatoria (7 d deslizantes / 30 de tope, revocable) — la app deja de depender del JWT de 30 días tras el primer login nuevo

---

## [4.11.0] — 2026-11-29

### 🔁 Telegram con sesión propia — canje único de la initData

- **Canje initData → sesión** (`PG-06`, plan fase 1 B3): al abrir la mini-app de Telegram, sus datos firmados se canjean UNA sola vez por una sesión propia con cookie HttpOnly — la initData deja de viajar en cada petición y su ventana de reutilización de 7 días pasa a importar solo en el momento del canje
- **La vida de la sesión la controla el servidor**: rotación, TTL deslizante de 7 días con tope absoluto de 30 y revocación al cerrar sesión — el webview ya no depende de una initData envejecida
- **Cerrar sesión se respeta al 100%**: la initData sigue presente tras el logout, pero nunca se canjea en automático — se vuelve a entrar solo desde la pantalla de identidad
- **La APK sigue igual** (modo dual): autenticación Bearer con la misma sesión de siempre; su migración a token opaco en almacenamiento seguro llega en B4/B5 (App Links + Keystore)

---

## [4.10.0] — 2026-11-29

### 🍪 Sesión propia con cookie HttpOnly — el token ya no vive en el navegador

- **Núcleo de sesiones propias** (`PG-05`, plan fase 1): el login con Google, QvaPay y el código de Telegram emite una **sesión opaca rotatoria** — en la base de datos solo vive su hash; rotación con detección de robo (replay) y revocación por fila
- **En la web / PWA / mini-app QvaPay** la sesión viaja como **cookie `__Host-` HttpOnly** (Secure, SameSite=Lax): el JavaScript ya no puede leer la credencial — un ataque XSS ya no puede robarla ni suplantar al usuario
- **Auto-renovación transparente**: si una petición caduca (401), la app rota la sesión UNA vez y reintenta sola; cerrar sesión revoca también la sesión del servidor (cookie expirada + fila revocada)
- **Protección CSRF central**: toda petición que modifica datos autenticada por cookie exige un origen permitido (defensa en profundidad sobre SameSite=Lax)
- **La APK sigue funcionando igual** (modo dual): autenticación Bearer con la misma sesión de siempre y actualización in-app directa — su migración a token opaco en almacenamiento seguro llega en las próximas versiones

---


## [4.9.0] — 2026-11-28

### 🔒 Auditoría de seguridad aplicada — sync atómico, nada se pierde offline y APK siempre verificada

- **Sincronización atómica** (`PG-01/PG-03`): cada operación offline se aplica y registra en una única transacción con lock por usuario — imposible duplicar altas por reintentos o superar el límite Free con solicitudes concurrentes
- **Ningún cambio offline se pierde en silencio** (`PG-02/PG-04`): lo que el servidor rechaza (tras 3 intentos) o entra en conflicto queda en una **cola de revisión visible en Configuración → Sincronización**, con el motivo exacto y botones de reintentar/descartar — antes se borraba sin avisar
- **La APK solo se instala con integridad verificada** (`PG-15`): el SHA-256 del asset pasa a ser obligatorio en las tres capas (API, cliente y plugin nativo) — si GitHub no entrega el digest, la actualización se pospone en vez de instalarse a ciegas
- **Respaldo simétrico** (`PG-17`): restaurar un respaldo ahora SÍ recupera tratamientos, capturas, transacciones (bug latente corregido), pacientes de tratamientos, estadísticas mensuales e historial de perfil — con manifiesto de conteos
- **Borrado total con doble confirmación** (`PG-25`): palabra RESET + código de un solo uso (persistido en BD, funciona entre instancias)
- **Sesión más dura** (`PG-07/PG-08`): tokens JWT con expiración obligatoria validada estrictamente y secreto de sesión separable del de licencias
- **Privacidad de la ficha pública** (`PG-24`): las observaciones del ejemplar ya no se publican por defecto — el dueño decide con un interruptor
- **Rendimiento** (`PG-20`): las estadísticas se calculan en la base de datos — escalan con palomares grandes sin agotar la memoria
- Además: aviso veterinario en el catálogo médico, catálogo QvaPay-sim fuera de producción, rate limiting exacto entre instancias, subidas de imágenes rechazadas por tamaño antes de procesarse
- Actualización **in-app directa**: misma firma v2, misma sesión, con verificación SHA-256 del asset

---


## [4.8.3] — 2026-11-28

### 📇 Nombre completo en las tarjetas de Mi Palomar

- **Fix visual reportado por el dueño**: una paloma «Cenizo Colu» se mostraba como «CENIZO CO…» — el nombre estaba forzado a una sola línea con recorte
- El nombre ahora admite **hasta 2 líneas** (salto de palabra natural) y **todas las tarjetas reservan el mismo espacio**: la cuadrícula sigue perfectamente uniforme — mismo tamaño, misma organización
- Tooltip con el nombre completo al pasar el cursor para nombres extremadamente largos; el perfil siempre muestra el nombre entero
- **Sin cambios funcionales** — misma web, mismo backend; actualización in-app directa (misma firma, misma sesión)

---


## [4.8.2] — 2026-11-28

### 🤖 Releases 100% automáticas — publicada por CI, sin pasos manuales

- **Primera release compilada y publicada por el pipeline [`release-apk.yml`](./.github/workflows/release-apk.yml)**: al subir `VERSION`, GitHub Actions compila el bundle web, sincroniza Capacitor, firma con la keystore v2 (desde Secrets, nunca en el repo) y publica esta release — usando el `GITHUB_TOKEN` efímero de Actions, **sin tokens personales** (revocar PATs no afecta la automatización)
- **Verificaciones automáticas antes de publicar**: sincronía de versión con el repo principal, `versionCode` **40802** (regla `major·10000 + minor·100 + patch`), huella SHA-256 `2F:16:CA:…:7F:2A`, `apksigner` y `zipalign`
- **Sin cambios funcionales** respecto a la 4.8.1 — misma web, mismo backend. La actualización llega **in-app** con verificación SHA-256 del asset y **mantiene la sesión** (misma firma: no requiere desinstalar nada)


---


## [4.8.1] — 2026-11-28

### 🎁 Freemium real, Pro a 4 USD/año y firma renovada — sincronizada con la web hasta la 4.8.1

> ⚠️ **IMPORTANTE — FIRMA NUEVA, INSTALACIÓN LIMPIA**: esta versión se firma con una
> keystore nueva (huella SHA-256 `2F:16:CA:7B:56:53:0A:75:AF:6B:2C:5F:01:1F:04:FA:96:C5:D7:14:EB:F4:13:84:AE:E5:A0:04:92:EE:7F:2A`)
> porque la anterior quedó expuesta en el historial del repo y se trató como comprometida.
> Android no permite actualizar una app si la firma cambia: si tienes la 4.2.0 o anterior,
> **desinstálala primero** e instala esta como app nueva. Tus datos viven en la nube: al
> iniciar sesión con la misma cuenta (Telegram o Google) recuperas todo tu palomar.

- **Freemium real (4.7.0)**: la app es **gratis para siempre** — 8 palomas, 2 reproducciones, 2 tratamientos, 2 capturas, 2 transacciones y 2 publicaciones del mercado sin caducidad; editar y borrar siempre libre
- **Pro anual (4.7.0 + 4.8.0)**: registros ilimitados, estadísticas avanzadas y respaldo completo — a **4 USD al año, al cambio en cada plataforma**: 4 qUSD en QvaPay · 200 Stars en Telegram · 1000 CUP por transferencia manual
- **Activación manual desde el bot (4.5.0–4.5.2)**: solicita la activación desde la app → el bot presenta la tarjeta bancaria y el precio real → envías la captura del pago → el dueño aprueba con `/activar` y el Pro se activa al instante; `/solicitudes` desbloquea solicitudes pendientes
- **Autenticación por plataforma (4.6.0)**: web/APK con **Telegram o Google**; mini-app de Telegram solo Telegram; mini-app de QvaPay solo QvaPay
- **FIX crítico (4.8.1)**: el login de Telegram en la mini-app volvió a funcionar para todas las cuentas (la validación devolvía vacío con firma correcta) — ventana de sesión ampliada a 7 días
- **Ficha pública compartible (4.4.0)**: enlace + QR con pedigree y estadísticas para WhatsApp/Telegram; perfil en PDF; madre y padre editables; dashboard honesto con actividad real y KPIs clicables (4.3.0)
- **Auditorías** de seguridad y UI en 3 bloques (4.3.1–4.3.19): anilla opcional, logo redondo sin deformación y mejoras de rendimiento
- **Técnico**: versionCode **40801** · versionName **4.8.1** · Android 7.0+ (API 24) · targetSdk 36 · Capacitor 8 · actualización in-app con verificación SHA-256 del asset (cadena `/api/release` → GitHub → DownloadManager)

---


## [4.1.0] — 2026-09-07

### 📴 Modo Offline para los contornos: catálogos, calendario, competiciones y mercado

- **Catálogos y perfil offline (Fase C1)**: colores, razas, clima, categorías y vademécum se consultan y editan sin conexión — se sincronizan al reconectar (operaciones idempotentes por usuario+lista+valor, sin duplicados)
- **Onboarding 100% offline**: una cuenta nueva sin datos móviles completa el asistente entero, incluidas las listas base del palomar (FIX: el wizard enviaba `listType` en vez de `type`)
- **Calendario de tratamientos offline (Fase C2)**: el calendario mensual de dosis se deriva del espejo local con la misma lógica del servidor — abre al instante sin conexión
- **Retirar paciente de un tratamiento (Fase C3)**: botón "Retirar paciente" en la ficha médica, con historial y réplica multi-dispositivo por sincronización (paridad con el DELETE REST)
- **Competiciones y Mercado en lectura offline (Fase C4)**: caché global de solo lectura con TTL de 24 h y aviso "Datos de hace Xh"; las escrituras siguen validándose en el servidor
- **Perfil del palomar editable sin conexión** (nombre, ubicación, logo), con aviso de guardado offline
- Los formularios de alta (paloma, captura, tratamiento, compra-venta) leen catálogos cache-first desde el primer uso
- 158 tests automáticos (+22); C5 (merge campo-a-campo) queda condicionada a demanda real

---


## [4.2.0] — 2026-09-07

### 🔐 Login simplificado + FIX del cuelgue de Google + auditoría completa

- **Solo Google y Telegram**: eliminado el registro/login por correo (básico y sin verificación). Si tu cuenta era de correo, entra con **Google usando el mismo correo** — tu palomar se vincula automáticamente
- **FIX Google colgado**: nuevo flujo de redirección completa (sin popups) — tras elegir tu cuenta y aceptar, la app vuelve sola; funciona en web, PWA y APK
- **APK**: tras el login con Google, la sesión vuelve automáticamente al shell nativo de la app (deep link interno) — antes quedabas atrapado en la versión web
- Auditoría exhaustiva (67 rutas API + motor offline + UI): 1 crítico + 9 bugs de alto impacto corregidos — informe completo en `docs/auditoria-v4.2.0.md` del repo
- FIX crítico: un usuario ya no puede borrar imágenes de otros usuarios (aislamiento por carpeta en Cloudinary)
- FIX crítico: el trabajo offline ya NO se pierde al expirar la sesión — la cola de sincronización sobrevive al re-login
- FIX catálogos offline (colores, razas, clima, categorías, vademécum): ahora se leen del espejo local correctamente tras el primer sync
- FIX calendario de tratamientos offline: los días coinciden exactamente con el servidor en cualquier zona horaria (incluida Cuba)
- FIX: tratamientos y reproducciones borrados sin conexión ya NO reaparecen en las vistas online
- FIX: máximo 3 pichones por reproducción también por la vía online; los puntos de premios ya no se duplican al corregir resultados
- MiniApp de Telegram: arranque corregido (expansión, tema y drawer desde el primer segundo)
- Pagos con Telegram Stars idempotentes: un reintento del webhook ya no extiende la licencia otro año
- 182 tests automáticos (+24 de regresión)

---

## [4.0.0] — 2026-09-06

### 🚀 Nueva generación: flujo Cuenta → Palomar y navegación renovada

- **NUEVO flujo de alta**: "Empezar Gratis" crea primero la **cuenta** (correo, Google o Telegram) y **después** se configura el palomar — fin del error "Acceso denegado, abre desde Telegram"
- **Logo del palomar elegido por el usuario**: se sube desde galería/cámara en el paso de configuración y en Configuración → Perfil (la foto de Telegram ya no lo sobrescribe)
- **Cerrar sesión** ahora existe en la UI (hoja "Más" en web/PWA)
- Landing renovado: icono oficial centrado sobre el badge de versión
- Configuración reorganizada: color e icono propios por lista (colores, razas, clima, categorías) con contador de ítems
- Administración también por correo (ADMIN_EMAIL) además del ID de Telegram
- Modo offline auditado y documentado por fases (docs/offline-fases-restantes.md)
- En la **APK se conserva el drawer** clásico junto a la barra inferior — el cambio de barra flotante aplica solo a web/PWA

---

## [3.10.0] — 2026-09-06

### 🔐 Cuentas con Google + edición de capturas sin conexión

- **"Continuar con Google"** en el login: crea tu cuenta o entra con un toque, sin contraseñas
- Si ya tenías cuenta con email, Google se **vincula automáticamente** (conservas tu contraseña: ambos accesos funcionan)
- Login verificado 100% en servidor (firma, audiencia y email verificado) con las mismas sesiones revocables de siempre
- **Edita capturas sin conexión**: corrige nombre, anilla, color, sexo, raza, fecha, hora, clima y observaciones en campo
- **Elimina capturas offline** con confirmación — el borrado se sincroniza y se propaga a tus otros dispositivos
- El historial de éxitos por palomo abre **instantáneo** desde la copia local (estadísticas y gráfico mensual incluidos)
- Mantiene todo el modo offline de v3.8/v3.9: las 5 entidades consultan, crean, editan y sincronizan sin datos

---

## [3.9.0] — 2026-09-06

### 📴 Modo Offline completo: Tratamientos, Reproducción y Compra/Venta

- **Registra tratamientos en el campo sin conexión** (con vademécum y frecuencias guardados en el equipo)
- Consulta y búsqueda de tratamientos offline; cierre de tratamiento offline (se marca terminado y recalcula duración)
- **Registra cruces sin conexión**: elige padres y corredores desde la copia local del palomar
- Evolución de fase del cruce, marcar cruce fallido y **registrar pichones offline** — todo sin datos
- **Compra/venta de palomas sin conexión**: la compra crea la paloma y la transacción en una sola operación; la venta registra la baja y la venta juntas
- Transacciones de artículos (accesorios, granos, medicina) también offline
- Resumen de compras/ventas calculado en local cuando no hay red
- Reglas de negocio centralizadas en el servidor: la cola offline nunca produce datos inconsistentes (fechas imposibles, cruces duplicados, ventas ajenas)

---

## [3.8.0] — 2026-09-06

### 📴 Modo Offline: tus datos sin conexión + sync automática

- Consulta palomas y capturas sin datos móviles (copia local en el dispositivo, siempre disponible)
- **Registra capturas en el campo sin conexión** — se sincronizan solas al reconectar
- Alta de palomas, edición de perfil y baja también funcionan offline
- Sincronización bidireccional automática: al abrir la app, al recuperar la red y al volver a primer plano
- Panel de sincronización en Configuración: estado, cambios pendientes y botón "Sincronizar ahora"
- Operaciones idempotentes: si la conexión se corta a mitad de sync, nada se duplica
- Base de datos migrada a índices de sincronización por usuario (Prisma 7 + soft deletes)

---

## [3.7.0] — 2026-09-05

### 🔒 Auditoría de seguridad completa (5 fases) + estabilidad y rendimiento

- Todas las rutas API exigen sesión válida: cerrados los accesos sin autenticación y los accesos cruzados entre usuarios
- Protección anti fuerza bruta en el login + límite global de 300 peticiones/minuto
- Sesiones revocables: los tokens se invalidan al cambiar la contraseña o cerrar sesión
- 8 cabeceras de seguridad y aislamiento cross-origin (CSP, HSTS, COOP/CORP)
- Monitorización de errores con Sentry: los fallos se detectan y corrigen antes
- **FIX MiniApp de Telegram**: desbloqueados recursos web que degradaban la app (expansión, tema y datos nativos)
- Base de datos migrada a Prisma 7 (motor liviano sin Rust): consultas más rápidas
- 26 correcciones de renderizado y estado de React: interfaz más fluida
- Dependencias actualizadas y auditadas: 0 vulnerabilidades conocidas en producción

## [3.6.2] — 2026-09-01

### ↩️ Botón de retroceso de Android

- El botón de retroceso del sistema ya no cierra la app — retrocede a la pantalla anterior (palomas, capturas, tratamientos, reproducción, formularios)
- Si el menú lateral está abierto, el botón de retroceso lo cierra primero
- En la pantalla principal, doble pulsación para salir (con aviso)

## [3.6.1] — 2026-09-01

### 🎯 Fixes Android: capturas, perfil de paloma e icono unificado

- FIX: "Registro no encontrado" al abrir el detalle de capturas por palomo (la petición no enviaba el JWT)
- FIX: chips de rol/estado ya no se recortan en el perfil de la paloma
- Icono oficial de la APK unificado en web, PWA y Telegram

## [3.6.0] — 2026-08-31

### 🔄 Auto-actualización de la APK desde GitHub Releases

- La app comprueba GitHub Releases al iniciar y detecta versiones nuevas
- Dialog de actualización: "Actualizar ahora" o "Después" (se ofrece de nuevo al reiniciar)
- Descarga del APK con barra de progreso + instalación nativa de Android
- Gestión del permiso "Instalar apps desconocidas" (Android 8+)

---
## [3.5.3] — 2026-08-30

### 🎨 Nuevo icono de la app
- Paloma en vuelo con gradiente neón magenta→cian sobre azul marino profundo
- Rediseño completo en todas las densidades (adaptivo, legacy y redondo) + splash screen a juego

### 📱 FIX barras del sistema (edge-to-edge)
- **El encabezado ya no invade la barra de estado superior**
- **La barra de navegación inferior ya no invade la barra de gestos**
- El cristal del header y del bottom-nav se extiende elegantemente BAJO las barras del sistema
- Ajuste también en el menú lateral (drawer) y las hojas inferiores (notificaciones)
- Iconos claros en la barra de estado, coherentes con el tema oscuro Aurora

### 🆕 Mejoras
- Landing con botón de descarga directa del APK (hero + footer)
- Migraciones de base de datos formales (`migrate deploy` en cada deploy, sin sincronización destructiva)
- Cuentas de email verificadas tras el primer login exitoso

---

## [3.5.2] — 2026-08-30
