# Laboratorio 7 · Respuestas · E004

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
   Con 1 sesión saqué **3,93 llamadas/s** y **p95 = 286,5 ms** (`docs/bitacora/lab7/evidencia/casos/20261130T161235Z_C01_provocar.txt`). Con 2 sesiones subió a **6,95 llamadas/s** y **p95 = 370,4 ms** (`20261130T161329Z_C01_solucionar.txt` y `20261130T161332Z_C01_validar.txt`), pero con 8 sesiones cayó a **6,44 llamadas/s** y el p95 se fue a **2240,3 ms** (6× peor). Me quedo con **2 sesiones** porque coincide con `CPU_COUNT = 2`, aprovecha ambos núcleos al máximo y evita colas de CPU.
2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
   Domina **`resmgr:cpu quantum`** con **206 muestras (68,9 %)** frente a 93 (31,1 %) en `ON CPU` (`20261130T161242Z_C01_diagnosticar.txt`). Como Oracle Free limita la instancia a **2 CPU**, este evento indica que las 8 sesiones están haciendo cola esperando turno de CPU sin producir más trabajo útil.
3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
   - Con 1 sesión (`C01_N1`): N = 3,93 × 0,3397 s ≈ 1,34 sesiones activas (AAS en ASH = `0,7`, `20261130T161242Z_C01_diagnosticar.txt`).
   - Con 2 sesiones (`C01_N2`): N = 6,95 × 0,2961 s ≈ 2,06 ≈ 2 sesiones activas (`20261130T161329Z_C01_solucionar.txt`).
   - Con 8 sesiones (`C01_N8`): N = 6,44 × 1,2268 s ≈ 7,90 ≈ 8 sesiones activas (AAS en ASH = `6,5`), confirmando que al saturar CPU subir N solo dispara el tiempo de respuesta R.

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
   Para 5 000 consultas: con literales hubo **5062 hard parses** y **15 880 ms** totales (3,18 ms/ficha, 76 % analizando; `20261130T161514Z_C03_provocar.txt` y `20261130T161518Z_C03_diagnosticar.txt`). Con variables de enlace (`BIND`) bajó a **28 hard parses** y **560 ms** (0,112 ms/ficha; `20261130T161523Z_C03_solucionar.txt`). Con `CURSOR_SHARING = FORCE` también dio **28 hard parses** y **560 ms** (`20261130T161610Z_C03_observar.txt`).
2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
   `FORCE` es un parche temporal porque sustituye todos los literales por variables del sistema, incluso en columnas con sesgo/histogramas donde el optimizador necesita el valor real, y tapa el fallo en el código (`20261130T161610Z_C03_observar.txt`). En `V$SQL` se caza agrupando por **`FORCE_MATCHING_SIGNATURE`**: aparecieron **1722 `SQL_ID` distintos con 1 ejecución** bajo la misma firma `14573098645096361820` (`20261130T161518Z_C03_diagnosticar.txt`), mientras que con `FORCE` el SQL muestra `:"SYS_B_0"`.

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
   Antes tardó **10 240 ms**, tiró de **5456 bloques de TEMP** (43,0 MB) e hizo la ordenación en **`1 PASS`** usando solo 1016 KB frente a los 48,0 MB óptimos (`20261130T161624Z_C04_provocar.txt` y `20261130T161627Z_C04_diagnosticar.txt`). Al borrar el trigger y volver a PGA automática, el informe bajó a **2750 ms** y **0 bloques de TEMP** (`OPTIMAL`), y `AUTO_TOP100` tardó **170 ms** con **0 bloques de TEMP** (`20261130T161633Z_C04_solucionar.txt` y `20261130T161634Z_C04_validar.txt`). El disparador `T6.C04_LEGADO` (`AFTER LOGON ON T6_INF.SCHEMA`) ponía `workarea_size_policy = MANUAL` y `sort_area_size = 1048576` (1 MB).
2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
   Porque con `SORT_AREA_SIZE = 1 MB` ordenar 1 000 000 de filas pide **48,0 MB** (`MB_OPTIMO`) y desborda a disco (`20261130T161627Z_C04_diagnosticar.txt`). En cambio, el `TOP 100` aplica parada temprana (`SORT ORDER BY STOPKEY`) guardando solo las 100 mejores filas (`MB_OPTIMO = 0,0 MB`, unos KB), así que cabe de sobra en memoria (`OPTIMAL`, `20261130T161719Z_C04_observar.txt`).

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
   El predicado es **`2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)`** (`20261130T161753Z_C07_diagnosticar.txt`). Sale de una conversión implícita: `CODIGO_POSTAL` es `VARCHAR2`, pero `APP.BUSCAR_CP_V1` le pasa `:B1` como `NUMBER` (`:B1 (NUMBER): 30038`), obligando a Oracle a aplicar `TO_NUMBER()` fila a fila e inutilizando el índice `IX_T6_PED_CP`.
2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
   V1 (`TABLE ACCESS FULL`) gastaba **5227 lecturas** y **p95 = 89,6 ms**; V2 (`INDEX RANGE SCAN` pasando bind `VARCHAR2`) bajó a **95 lecturas** y **p95 = 2,9 ms** (`20261130T161755Z_C07_solucionar.txt` y `20261130T161758Z_C07_validar.txt`). `EXPLAIN PLAN` no lo detecta porque no ejecuta la consulta ni hace *bind peeking*, asumiendo por defecto que `:B1` es `VARCHAR2` (`20261130T161854Z_C07_observar.txt`).

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?
   Antes estimaba **E-Rows = 3** clientes frente a **A-Rows = 56** reales (`20261130T161805Z_C08_diagnosticar.txt`). Tras crear la estadística extendida `(CIUDAD, COMUNIDAD)`, subió a **E-Rows = 50** frente a **56** reales (`20261130T161808Z_C08_solucionar.txt` y `20261130T161810Z_C08_validar.txt`). Se separan en el **Id 3 (`TABLE ACCESS BY INDEX ROWID BATCHED` sobre `CLIENTE`)** al aplicar `filter("C"."COMUNIDAD"='COM09')`.
2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
   Porque sin estadísticas extendidas asume que las columnas son independientes ($50 \times \frac{1}{17} \approx 3$), cuando en realidad `CIUDAD` y `COMUNIDAD` están correlacionadas (cada ciudad pertenece siempre a una única comunidad; `20261130T161805Z_C08_diagnosticar.txt`).

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
   Antes, `T6.CARRITO` marcaba **`NUM_ROWS = 100`** (`STALE = YES`) frente a **200 100 filas reales** tras la carga nocturna; el optimizador eligió **`NESTED LOOPS`** sobre `PK_T6_PEDIDO` con **212 242 lecturas** (`20261130T161858Z_C12_provocar.txt` y `20261130T161905Z_C12_diagnosticar.txt`). Al recoger estadísticas (`NUM_ROWS = 200 100`, `STALE = NO`), cambió a **`HASH JOIN`** y bajó a **5907 lecturas** (`20261130T161909Z_C12_solucionar.txt` y `20261130T161911Z_C12_validar.txt`).
2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
   Porque la tarea automática solo corre en la ventana nocturna (a partir de las 22:00), así que durante todo el día siguiente las consultas irían con estadísticas viejas. Debe recogerlas el propio **script de carga o ETL** justo al terminar de insertar los datos (`20261130T165124Z_C12_observar.txt`).

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
   Primero fijé `PUBLISH = FALSE` con `DBMS_STATS.SET_TABLE_PREFS` y recogí estadísticas con histograma en `ESTADO`, viendo en **`DBA_TAB_STATISTICS`** (`16:19:12`) y **`DBA_TAB_PENDING_STATS`** (`16:20:12`) que coexistían separadas (`20261130T162027Z_C13_solucionar.txt`). Luego las probé solo en mi sesión con `optimizer_use_pending_statistics = TRUE` (`PLAN_TABLE` pasó a estimar `185 277` filas para `estado = 'E'`) y las publiqué con `PUBLISH_PENDING_STATS`, verificándolo en **`DBA_TAB_STATISTICS`** (`STALE = NO`) y **`DBA_TAB_COL_STATISTICS`** (`HISTOGRAM = FREQUENCY`, `20261130T162032Z_C13_validar.txt`). Por último probé la restauración con `RESTORE_TABLE_STATS` mirando **`DBA_TAB_STATS_HISTORY`** y bloqueé la tabla con `LOCK_TABLE_STATS` comprobando `STATTYPE_LOCKED = ALL` en **`DBA_TAB_STATISTICS`** (`20261130T162739Z_C13_observar.txt`).
2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
   Saltó **`ORA-20005: object statistics are locked (stattype = ALL)`** (`20261130T162739Z_C13_observar.txt`). Si hace falta actualizarlas puntualmente sin desbloquear la tabla, se usa `DBMS_STATS.GATHER_TABLE_STATS(..., force => TRUE)`.

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
   Antes hacía `TABLE ACCESS FULL` con **5251 lecturas** (43,5 ms); tras crear y publicar `IX_T6_C14_PEND (estado, canal, fecha_pedido)`, bajó a **118 lecturas** (0,77 ms; `20261130T162903Z_C14_provocar.txt`, `20261130T163101Z_C14_solucionar.txt` y `20261130T163229Z_C14_validar.txt`). Lo creé como **`INVISIBLE`** y lo probé solo en mi sesión activando **`ALTER SESSION SET optimizer_use_invisible_indexes = TRUE`**, confirmando con `DBMS_XPLAN.DISPLAY_CURSOR` que usaba `INDEX RANGE SCAN` sin afectar al resto de usuarios (`20261130T163101Z_C14_solucionar.txt`).
2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
   Al actualizar 20 000 pedidos, el redo generado fue de **9007 KB** sin índice, **10 405 KB** con el índice `INVISIBLE` y **10 403 KB** con el índice `VISIBLE` (`20261130T163250Z_C14_observar.txt`). Demuestra que un índice `INVISIBLE` solo se oculta al optimizador, pero Oracle **lo mantiene actualizado en cada DML** con el mismo coste de escritura y redo que uno `VISIBLE`.

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
   El SLI es la latencia p95 de búsqueda por código postal y el SLO es **p95 < 20 ms** (`20261130T164236Z_C17_validar.txt`). Con V1 el **p95 era de 439,2 ms** (2103 búsquedas en 120 s) y con V2 bajó a **1,1 ms** (28 656 búsquedas en 120 s; `20261130T164236Z_C17_validar.txt`). Usé las instantáneas AWR **`14` → `15`** (`20261130T163954Z_C17_provocar.txt` y `20261130T164007Z_C17_diagnosticar.txt`).
2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
   **ASH** apuntó a `C17_V1` y al `SQL_ID` `0dbx7196jdajy` (215 muestras `ON CPU` y 64 en `resmgr:cpu quantum`); **AWR** (14 → 15) confirmó 2054 ejecuciones, 291,4 s y **5300 buffer gets/ejecución**; y **ADDM** estimó el impacto en 1,39 sesiones activas (64 % de la actividad) recomendando *SQL Tuning Advisor* (`20261130T164007Z_C17_diagnosticar.txt`). Ninguno podía decirme directamente el bug del código (`TO_NUMBER("CODIGO_POSTAL")=:B1`), que vi en los predicados del plan real. El **único cambio** fue llamar desde la web a `buscar_cp_v2(TO_CHAR(:cp))` pasando **`VARCHAR2`** en vez de `NUMBER`, bajando a **102 gets/ejecución** (`20261130T164018Z_C17_solucionar.txt` y `20261130T164238Z_C17_observar.txt`).

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
   El lunes (con histograma) usó el plan **`1767728868`** (`INDEX RANGE SCAN` en `IX_T6_PED_ESTADO`) con **194 lecturas/ejecución** (8,2 ms); el martes, tras perder el histograma, pasó al plan **`2571571058`** (`TABLE ACCESS FULL`) con **5227 lecturas/ejecución** (30,4 ms; `20261130T164319Z_C18_provocar.txt` y `20261130T164321Z_C18_diagnosticar.txt`). Al cargar desde AWR (18 → 19) la baseline `SQL_PLAN_0a27u7nan424ba00b9863`, recuperó el plan **`1767728868`** con **190 lecturas/ejecución** (`20261130T164328Z_C18_solucionar.txt` y `20261130T164331Z_C18_validar.txt`).
2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
   Al capturar el plan `FULL` (`SQL_PLAN_0a27u7nan424b95a18d93`) como `ACCEPTED = NO`, `SPM EVOLVE` probó ambos planes, vio que el nuevo era **0,09718 veces peor** que la baseline y lo rechazó dejando `ACCEPTED = NO` (`20261130T164335Z_C18_observar.txt`). Queda pendiente cambiar la preferencia persistente **`METHOD_OPT`** de `T6.PEDIDO` (que estaba en `FOR ALL COLUMNS SIZE 1`) para que futuras recogidas nocturnas mantengan el histograma en `ESTADO`.

## Parte G · Incidente 1 · INC-607
- **Síntoma (con números):** El historial de pedidos por cliente (`SELECT /* t6_inc607_historial */ ... WHERE p.id_cliente = :c`) hacía `FULL TABLE SCAN` sobre `PEDIDO` gastando más de **5000 lecturas** pese a tener `IX_T6_PED_CLIENTE` `VALID` y `VISIBLE` (`docs/bitacora/lab7/evidencia/incidentes/20261130T164833Z_INC-607_romper.txt`).
- **Playbook y pasos seguidos (herramientas y vistas):** **PB-3 · El plan cambió** y **RB-4 · SPM**. Revisé `t6 spm lista inc607`, `DBA_SQL_PLAN_BASELINES` y `DBMS_XPLAN.DISPLAY_SQL_PLAN_BASELINE`.
- **Causa raíz:** Había una baseline (`SQL_68ec219200df8fe9`, plan `SQL_PLAN_6jv11k80dz3z995a18d93`, hash `2571571058`) marcada con **`ENABLED = YES`, `ACCEPTED = YES` y `FIXED = YES`** que forzaba un `TABLE ACCESS FULL` en `PEDIDO`.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Borré la baseline fijada con `DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93')` para que el optimizador volviera a usar `IX_T6_PED_CLIENTE`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261130T164945Z_INC-607_verificar.txt` (todos los checks en `OK`; sin baselines `FIXED`, usando índice por `ID_CLIENTE` y bajando a **475 lecturas** de media).
- **Prevención (qué evitaría que se repita):** Revisar periódicamente `DBA_SQL_PLAN_BASELINES` buscando planes con `FIXED = YES` y controlar cualquier fijación manual de planes.

## Parte G · Incidente 2 · INC-608
- **Síntoma (con números):** El informe de pedidos para `estado = 'D'` recorría toda la tabla estimando **250 000 filas frente a 28 007 reales** tras la tarea nocturna (`docs/bitacora/lab7/evidencia/incidentes/20261130T165136Z_INC-608_romper.txt` y `20261130T165222Z_INC-608_verificar.txt`).
- **Playbook y pasos seguidos (herramientas y vistas):** **PB-3 · El plan cambió** y **RB-2 · Estadísticas con red**. Miré `t6 estad PEDIDO` (`DBA_TAB_COL_STATISTICS` y `DBA_TAB_STAT_PREFS`).
- **Causa raíz:** La preferencia `METHOD_OPT` de `T6.PEDIDO` estaba en `FOR ALL COLUMNS SIZE 1`, así que la recogida nocturna borró el histograma de `ESTADO` (`HISTOGRAM = NONE`) y Oracle asumió distribución uniforme ($1\,000\,000 / 4 = 250\,000$).
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Fijé `DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS estado SIZE 254')` y recogí estadísticas con red (`PUBLISH = FALSE`, `GATHER_TABLE_STATS`, `PUBLISH_PENDING_STATS`, `PUBLISH = TRUE`) para regenerar el histograma `FREQUENCY` y conservarlo a futuro.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261130T165235Z_INC-608_verificar.txt` (todos los checks en `OK`; estimación exacta de **28 007 filas**, `HISTOGRAM = FREQUENCY` y `METHOD_OPT` persistente).
- **Prevención (qué evitaría que se repita):** Configurar los histogramas mediante `DBMS_STATS.SET_TABLE_PREFS` en lugar de pasar `method_opt` suelto en ejecuciones puntuales.

## Parte G · Incidente 3 · INC-611
- **Síntoma (con números):** El listado de pedidos de clientes de `Ciudad0312` y `COM07` elegía mal la unión al estimar solo **3 clientes frente a 41 reales** (`docs/bitacora/lab7/evidencia/incidentes/20261130T165141Z_INC-611_romper.txt` y `20261130T165223Z_INC-611_verificar.txt`).
- **Playbook y pasos seguidos (herramientas y vistas):** **PB-2 · Una consulta va lenta** y **RB-2 · Estadísticas con red**. Revisé `t6 estad CLIENTE` (`DBA_STAT_EXTENSIONS`).
- **Causa raíz:** Faltaban estadísticas extendidas sobre las columnas correlacionadas `(CIUDAD, COMUNIDAD)` en `T6.CLIENTE`, haciendo que Oracle multiplicara ambas selectividades como independientes.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Creé la extensión con `DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD, COMUNIDAD)')`, fijé `DBMS_STATS.SET_TABLE_PREFS('T6', 'CLIENTE', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS SIZE 1 (CIUDAD, COMUNIDAD)')` y recogí estadísticas con `DBMS_STATS.GATHER_TABLE_STATS('T6', 'CLIENTE', no_invalidate => FALSE)`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab7/evidencia/incidentes/20261130T165237Z_INC-611_verificar.txt` (todos los checks en `OK`; estimación corregida de 3 a **50 clientes** frente a **41 reales** y extensión creada).
- **Prevención (qué evitaría que se repita):** Crear estadísticas extendidas (`CREATE_EXTENDED_STATS`) para columnas con dependencia funcional y dejarlas guardadas en las preferencias `METHOD_OPT` de la tabla.

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
   Arreglar el tipo del bind en **C07 / C17** (`buscar_cp_v2(TO_CHAR(:cp))`) y probar el índice **`INVISIBLE`** en **C14**: en C17 cambiar el tipo de `NUMBER` a `VARCHAR2` bajó las lecturas de **5300 a 102** (52× menos) y el **p95 de 439,2 ms a 1,1 ms** (casi 400× más rápido), mientras que en C14 crear el índice `INVISIBLE` bajó de **5251 a 118 lecturas** sin riesgo de afectar a otras sesiones antes de publicarlo.
2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).
   No aplica (he completado y documentado los 10 casos evaluables ★ y los 3 incidentes asignados).