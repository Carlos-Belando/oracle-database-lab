He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E004

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab7-ia.md (junto a lab7-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: el del Lab 6 (lab6-ia.md) no se toca.
- Si NO has usado IA: deja solo la línea «No he usado IA.» y borra la entrada de ejemplo.
- Si la has usado: borra la línea «No he usado IA.» y escribe UNA entrada por cada uso, con los 7 campos.
  Un campo vacío es una entrada incompleta (D3: −0,5 por entrada).
- Preguntar a la IA como tutor o corregir la ortografía de un texto propio está permitido: decláralo también.
  Si no copiaste código, escribe «no aplica» en «Código recibido» y en «Evidencia de ejecución» (no cuentan como vacíos).
  Los demás campos son siempre obligatorios.
- Una entrada con TODOS los campos vacíos (la de ejemplo sin tocar) no cuenta: se ignora.
- El código copiado de una IA puntúa si lo EJECUTAS en tu contenedor, lo EXPLICAS con tus palabras,
  dices para qué lo usaste y adjuntas aquí el código y el prompt LITERAL.
-->


## Entrada 1
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
Guíame paso a paso para ejecutar los 10 casos evaluables (C01, C03, C04, C07, C08, C12, C13, C14, C17, C18) y resolver mis 3 incidentes de guardia (INC-607, INC-608, INC-611) del Laboratorio 7, extrayendo los números reales de mis evidencias para redactar las respuestas.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
EXEC DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS estado SIZE 254');
EXEC DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD, COMUNIDAD)');
```
- **Dónde lo usé (parte, script o pregunta):** Partes B a H (`docs/bitacora/lab7-respuestas.md`, ejecución de los 10 casos con `caso.sh` y resolución de los incidentes `INC-607`, `INC-608` e `INC-611`).
- **Propósito (para qué lo necesitaba):** Seguir el orden de ejecución de los casos evaluables, confirmar los comandos exactos `DBMS_SPM` y `DBMS_STATS` de los runbooks RB-2 y RB-4 para corregir los tres incidentes de guardia y estructurar las respuestas con las cifras reales de mis archivos de evidencia.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera orden elimina la baseline SPM fijada (`FIXED = YES`) que forzaba un `TABLE ACCESS FULL` en `PEDIDO`; la segunda guarda en las preferencias de `T6.PEDIDO` que se mantenga el histograma sobre `ESTADO` para que la tarea nocturna no lo borre; y la tercera crea un grupo de estadísticas extendidas `(CIUDAD, COMUNIDAD)` en `T6.CLIENTE` para corregir la estimación conjunta de filas entre ambas columnas correlacionadas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261130T164945Z_INC-607_verificar.txt`, `docs/bitacora/lab7/evidencia/incidentes/20261130T165235Z_INC-608_verificar.txt` y `docs/bitacora/lab7/evidencia/incidentes/20261130T165237Z_INC-611_verificar.txt`

## Entrada 2
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
En el caso C07 y C17 veo que el plan real hace TABLE ACCESS FULL aunque hay un índice en CODIGO_POSTAL, pero EXPLAIN PLAN decía que usaba el índice. ¿Cómo saco el predicado real de la caché de cursores para ver por qué pasa esto?
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
SELECT *
FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR('0dbx7196jdajy', NULL, 'ALLSTATS LAST +PEEKED_BINDS +PREDICATE'));
```
- **Dónde lo usé (parte, script o pregunta):** Parte D · Caso C07 y Parte F · Caso C17 (`INC-604`).
- **Propósito (para qué lo necesitaba):** Obtener el plan real de la caché de cursores junto con los valores de los parámetros bind capturados (*peeked binds*) y la sección de filtros (`Predicate Information`) para ver por qué se ignoraba el índice `IX_T6_PED_CP`.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Invoca la función `DBMS_XPLAN.DISPLAY_CURSOR` sobre el `SQL_ID` de la consulta lenta con el formato `ALLSTATS LAST +PEEKED_BINDS +PREDICATE`, mostrando el tipo real `NUMBER` del parámetro `:B1` y el filtro `TO_NUMBER("CODIGO_POSTAL")=:B1` que obliga a recorrer toda la tabla.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/casos/20261130T161753Z_C07_diagnosticar.txt` y `docs/bitacora/lab7/evidencia/casos/20261130T164007Z_C17_diagnosticar.txt`

## Entrada 3
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
Tengo asignados los incidentes INC-607, INC-608 e INC-611. Ya he lanzado el script de diagnóstico de cada uno y tengo las salidas. Ayúdame a confirmar qué comandos DBMS_STATS y DBMS_SPM de los runbooks tengo que lanzar para arreglar cada fallo sin romper nada.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
EXEC DBMS_SPM.DROP_SQL_PLAN_BASELINE(sql_handle => 'SQL_68ec219200df8fe9', plan_name => 'SQL_PLAN_6jv11k80dz3z995a18d93');
EXEC DBMS_STATS.SET_TABLE_PREFS('T6', 'PEDIDO', 'METHOD_OPT', 'FOR ALL COLUMNS SIZE 1 FOR COLUMNS estado SIZE 254');
EXEC DBMS_STATS.CREATE_EXTENDED_STATS('T6', 'CLIENTE', '(CIUDAD, COMUNIDAD)');
```
- **Dónde lo usé (parte, script o pregunta):** Parte G · Incidentes de guardia (`INC-607`, `INC-608` e `INC-611`).
- **Propósito (para qué lo necesitaba):** Confirmar la sintaxis de los paquetes `DBMS_SPM` y `DBMS_STATS` de los runbooks RB-2 y RB-4 antes de aplicarlos en el contenedor para corregir la baseline fijada, el histograma persistente en `ESTADO` y las estadísticas extendidas en `CLIENTE`.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera línea borra la baseline SPM fijada que forzaba un `TABLE ACCESS FULL` en `PEDIDO`; la segunda guarda en las preferencias de `T6.PEDIDO` que se genere siempre un histograma en `ESTADO` para que la tarea nocturna no lo borre; y la tercera crea un grupo de columnas `(CIUDAD, COMUNIDAD)` en `T6.CLIENTE` para corregir la estimación conjunta de filas.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** `docs/bitacora/lab7/evidencia/incidentes/20261130T164945Z_INC-607_verificar.txt`, `docs/bitacora/lab7/evidencia/incidentes/20261130T165235Z_INC-608_verificar.txt` y `docs/bitacora/lab7/evidencia/incidentes/20261130T165237Z_INC-611_verificar.txt`

## Entrada 4
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
Te paso mis borradores de las respuestas de los casos y mis ficheros de evidencia de docs/bitacora/lab7/evidencia. Revísame que las explicaciones estén claras y bien redactadas, y ayúdame a añadir en cada pregunta los nombres exactos de mis ficheros de evidencia y las cifras medidas.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Revisión final de redacción de `docs/bitacora/lab7-respuestas.md` (Partes B a H).
- **Propósito (para qué lo necesitaba):** Revisar la claridad de mis respuestas propias y comprobar que en cada apartado estuvieran incluidas todas las cifras numéricas medidas y los nombres de mis archivos de evidencia.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Revisión de estilo y comprobación cruzada entre el texto redactado en `docs/bitacora/lab7-respuestas.md` y los valores registrados en mis ficheros de evidencia de `docs/bitacora/lab7/evidencia/`.
- **Evidencia de ejecución (archivo de docs/bitacora/lab7/evidencia con mi cabecera):** no aplica