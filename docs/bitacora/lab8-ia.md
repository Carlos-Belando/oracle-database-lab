He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 8 · E004

<!--
CÓMO SE RELLENA (léelo y borra este comentario si quieres; el script de evaluación lo ignora)
- La PRIMERA línea es obligatoria y no se toca: «He leído la política de uso de IA de la asignatura.»
- Copia este archivo como docs/bitacora/lab8-ia.md (junto a lab8-respuestas.md) y pon tu código en el título.
  Cada laboratorio tiene el suyo: los de los Labs 6 y 7 no se tocan.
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
Guíame paso a paso para preparar el entorno y ejecutar los 11 casos evaluables (C13, C01, C02, C03, C04, C09, C14, C05, C06, C15, C12) del Laboratorio 8, confirmando qué solución SQL aplicar en cada caso antes de validar.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE INDEX ix_mov_cuenta ON u8.movimiento(id_cuenta) ONLINE;
ALTER SYSTEM SET max_idle_blocker_time = 5;
ALTER SYSTEM SET undo_retention = 1800;
```
- **Dónde lo usé (parte, script o pregunta):** Partes A, B y C (`caso8` para los 11 casos ★ y `docs/bitacora/lab8-respuestas.md`).
- **Propósito (para qué lo necesitaba):** Verificar el orden de ejecución de las fases (`provocar`, `entender`, `diagnosticar`, `solucionar`, `validar`, `observar`) y confirmar los comandos SQL exactos para indexar la FK en `C03`, limitar sesiones bloqueadoras inactivas en `C01` y ampliar la retención y tamaño del undo en `C05` y `C06`.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** La primera sentencia crea un índice `ONLINE` sobre la clave ajena `u8.movimiento(id_cuenta)` para evitar el bloqueo de tabla hija durante un `DELETE` en `CUENTA`; la segunda fija en `5` minutos el tiempo máximo que una sesión inactiva puede retener bloqueos antes de ser terminada; y la tercera eleva `undo_retention` a `1800` segundos para evitar `ORA-01555` en informes largos.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/casos/20261203T171532Z_C01_validar.txt`, `docs/bitacora/lab8/evidencia/casos/20261203T205449Z_C03_validar.txt` y `docs/bitacora/lab8/evidencia/casos/20261203T205934Z_C05_validar.txt`

## Entrada 2
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
Dame el CREATE OR REPLACE PROCEDURE exacto para U8.TRANSFERIR_LOTE ordenando los bloqueos por id_cuenta con FOR UPDATE, y los comandos para redimensionar UNDO_L8 a 200M con AUTOEXTEND y subir undo_retention a 1800 en FREEPDB1.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):**
```sql
CREATE OR REPLACE PROCEDURE u8.transferir_lote (p_origen NUMBER, p_destino NUMBER, p_importe NUMBER) AS
  CURSOR c IS
    SELECT id_cuenta
    FROM   u8.cuenta
    WHERE  id_cuenta IN (p_origen, p_destino)
    ORDER  BY id_cuenta
    FOR UPDATE;
BEGIN
  FOR r IN c LOOP NULL; END LOOP;
  UPDATE u8.cuenta SET saldo = saldo - p_importe WHERE id_cuenta = p_origen;
  DBMS_SESSION.SLEEP(2);
  UPDATE u8.cuenta SET saldo = saldo + p_importe WHERE id_cuenta = p_destino;
  COMMIT;
END;
```
- **Dónde lo usé (parte, script o pregunta):** Parte D · Incidentes asignados `INC-802` e `INC-804` (`docs/bitacora/lab8-respuestas.md`).
- **Propósito (para qué lo necesitaba):** Corregir el interbloqueo (`ORA-00060`) en el procedimiento `U8.TRANSFERIR_LOTE` garantizando un orden determinista de adquisición de bloqueos de fila, y corregir el `ORA-01555` en `INC-804` ampliando y haciendo autoextensible `UNDO_L8` junto con `undo_retention = 1800`.
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Declara un cursor con `ORDER BY id_cuenta FOR UPDATE` sobre ambas cuentas implicadas (`p_origen` y `p_destino`) y lo recorre antes de ejecutar los `UPDATE`, asegurando que cualquier ejecución concurrente adquiera los bloqueos `X` de menor a mayor `id_cuenta` y eliminando la posibilidad de ciclo.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** `docs/bitacora/lab8/evidencia/incidentes/20261203T211029Z_INC-802_verificar.txt` y `docs/bitacora/lab8/evidencia/incidentes/20261203T211232Z_INC-804_verificar.txt`

## Entrada 3
- **Herramienta:** Gemini
- **Prompt (literal, copiado tal cual):**
```text
Te paso mis borradores de las respuestas de los casos e incidentes y mis ficheros de evidencia de docs/bitacora/lab8/evidencia. Revísame que las explicaciones estén claras y bien redactadas, y ayúdame a añadir en cada pregunta los nombres exactos de mis ficheros de evidencia y las cifras medidas.
```
- **Código recibido (el fragmento, o la ruta del archivo donde está):** no aplica
- **Dónde lo usé (parte, script o pregunta):** Parte E · Redacción y revisión de `docs/bitacora/lab8-respuestas.md`.
- **Propósito (para qué lo necesitaba):** Recopilar los valores medidos en mis ejecuciones (SID, modos de bloqueo, tiempos, bloques de undo, SCN y nombres de archivos `.txt`).
- **Qué hace (con mis palabras; línea a línea si es SQL corto):** Revisión y síntesis de mis propios archivos de evidencia de las Partes B, C y D para volcarlos de forma estructurada en `docs/bitacora/lab8-respuestas.md`.
- **Evidencia de ejecución (archivo de docs/bitacora/lab8/evidencia con mi cabecera):** no aplica