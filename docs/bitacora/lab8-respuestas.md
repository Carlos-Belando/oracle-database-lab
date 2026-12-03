# Laboratorio 8 · Respuestas · E004

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. Bloqueaba la sesión `SID=4` (`SERIAL#=31162`, acción `pantalla-ana`), en estado `INACTIVE` durante `19` segundos tras ejecutar `UPDATE cuenta SET saldo = saldo - 10 WHERE id_cuenta = 1` sin confirmar (`20261203T171523Z_C01_diagnosticar.txt`). Esperaban `3` sesiones (`SID` 177, 178 y 224) en el evento `enq: TX - row lock contention`.
2. Subir el aislamiento o reiniciar no evita que la aplicación deje una transacción abierta esperando al usuario, y reiniciar además tiraría toda la instancia. `MAX_IDLE_BLOCKER_TIME` cierra automáticamente las sesiones bloqueadoras que superan ese límite inactivas; lo fijé en `5` minutos (`20261203T171532Z_C01_validar.txt`).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Filas del grafo (`20261203T171612Z_C02_diagnosticar.txt`):
   - `TX-00010011-000002CD-CE1992F3-00000000`: sesión `4` (`serial 29380`) tiene `X` y sesión `214` (`serial 50871`) espera `X`.
   - `TX-000A0006-0000054D-CE1992F3-00000000`: sesión `214` (`serial 50871`) tiene `X` y sesión `4` (`serial 29380`) espera `X`.
   Cada sesión bloqueó su cuenta origen (`201` y `202`) en modo `X` y quedó esperando el bloqueo `X` sobre la cuenta destino retenida por la otra.
2. Oracle deshizo únicamente la sentencia que provocó el ciclo en la sesión víctima (`L1 201->202` con `ORA-00060`, `20261203T171609Z_C02_entender.txt`), dejando su transacción abierta para que la aplicación decida. Bloquear siempre las filas en el mismo orden (`ORDER BY id_cuenta FOR UPDATE`) evita ciclos porque ninguna sesión retiene una fila alta mientras pide una baja (`20261203T171623Z_C02_validar.txt`).

## Parte B · C03 · La clave ajena sin índice
1. En `26ai`, el `DELETE` (`SID=53`, `bajas`) esperaba en el evento `enq: TX - row lock contention` con petición `S(4)`, mientras `ROW_WAIT_OBJ#` apuntaba a la tabla hija `MOVIMIENTO` (`20261203T205409Z_C03_diagnosticar.txt`), donde `SID=57` (`cafeteria`) tenía un `INSERT` abierto sobre otra cuenta (`55`).
2. Sin índice en `MOVIMIENTO(ID_CUENTA)` el `DELETE` quedó bloqueado más de `10` segundos (`20261203T205356Z_C03_entender.txt`); tras crear `IX_MOV_CUENTA`, terminó al instante en `00:00:00.00` (`20261203T205449Z_C03_validar.txt`). Usé `ONLINE` para permitir lecturas y DML concurrentes durante la construcción del índice sin bloquear producción.

## Parte B · C04 · La actualización perdida
1. Saldo esperado: `1300`; saldo obtenido: `1200` (`20261203T205551Z_C04_entender.txt`). Secuencia: `I1` e `I2` leen `1000` antes de que nadie confirme; ambos calculan `1000 + 100 = 1100` en PL/SQL; `I1` escribe `1100` y hace `COMMIT`, e `I2` sobrescribe con `1100` pisando el ingreso de `I1`; después `I3` lee `1100` y deja `1200`.
2. `SELECT ... FOR UPDATE` serializa el acceso desde la lectura (evita pérdidas a costa de espera entre sesiones concurrentes); el `UPDATE` atómico (`saldo = saldo + p_importe`) delega la lectura y suma al motor sin bloqueo previo explícito, aunque no sirve si hay lógica externa compleja; el control optimista con columna `VERSION` no bloquea al leer, pero obliga a reintentar cuando otro actualiza antes.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. Tenía bloqueada `PAGO_PENDIENTE` la sesión `SID=39` (`MODULE='L8-C09'`, `ACTION='cobros'`, estado `INACTIVE`) en modo `RX(3)`, mientras `ddl_lock_timeout` valía `0` (`20261203T205646Z_C09_diagnosticar.txt`).
2. Con `SKIP LOCKED`, el segundo cobrador saltó las filas 1 y 2 bloqueadas y tomó los pagos `3, 4, 5 y 6`; con `DDL_LOCK_TIMEOUT = 60`, el `ALTER TABLE` esperó `7.93` segundos hasta que cerró la sesión bloqueadora (`20261203T205700Z_C09_solucionar.txt`). `NOWAIT` falla al instante con `ORA-00054`, `WAIT n` espera hasta `n` segundos antes de fallar y `SKIP LOCKED` omite las filas bloqueadas devolviendo solo las libres.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Antes del arreglo quedaron `501=1000`, `502=1000`, `503=0` porque el `ROLLBACK` del manejador deshizo toda la transferencia (`20261203T171346Z_C13_entender.txt`); tras usar `SAVEPOINT` y `ROLLBACK TO`, quedaron `501=900`, `502=1100`, `503=0` y `1` comisión pendiente (`20261203T171412Z_C13_validar.txt`). `ROLLBACK TO SAVEPOINT` deshace solo los cambios y bloqueos posteriores al punto de guardado, conserva lo anterior (`501=900`) y mantiene abierta la transacción (`ID 6.5.682`, `20261203T171407Z_C13_diagnosticar.txt`) hasta un `COMMIT` o `ROLLBACK` total.
2. `S2` ya estaba en la cola de espera del recurso `TX` de `S1` antes del `ROLLBACK TO` y espera a que acabe la transacción de `S1`, mientras que una sesión nueva (`S3`) ve la fila `502` ya liberada (`20261203T171407Z_C13_diagnosticar.txt`). El `UPDATE` mantenía la tabla en modo `RX(3)`: `SHARE (S=4)` es incompatible con `RX(3)` y falla con `ORA-00054`, mientras que `ROW SHARE (RS=2)` sí es compatible.

## Parte B · C14 · Lectura consistente del cuadre
1. `DIFERENCIA=500` con `READ COMMITTED` (`20261203T205736Z_C14_entender.txt`), y `DIFERENCIA=0` tanto con `SERIALIZABLE` (`20261203T205741Z_C14_diagnosticar.txt`) como con `READ ONLY` (`20261203T205748Z_C14_validar.txt`). En `READ COMMITTED`, cada sentencia fija su propio SCN de inicio, por lo que la segunda `SUM(saldo)` ve el ingreso de `500 €` confirmado entre medias.
2. El `UPDATE` dentro de `READ ONLY` lanzó `ORA-01456: may not perform insert, delete, update operation inside a READ ONLY transaction` (`20261203T205741Z_C14_diagnosticar.txt`). Mantener abierta una transacción `READ ONLY` obliga a conservar versiones antiguas en el undo hasta su SCN inicial; si los escritores reutilizan ese espacio antes de que acabe, el lector falla con `ORA-01555`.

## Parte C · C05 · ORA-01555
1. `UNDO_L8` tenía `10 MB`, `AUTOEXTENSIBLE = NO` y `UNDO_RETENTION = 900` s (`20261203T205849Z_C05_diagnosticar.txt`); el informe falló a los `25.77` s tras leer `1` fila (`20261203T205847Z_C05_entender.txt`). En `V$UNDOSTAT` aparece `SSOLDERRCNT = 1` (`ora_01555 = 1`) y `MAXQUERYLEN = 0` (al fallar antes de completar el intervalo de muestreo).
2. El error lo sufre el **lector** (consulta larga que necesita reconstruir bloques al SCN inicial), pero lo provocan los **escritores** que confirman cambios y reutilizan los extents `EXPIRED`/`UNEXPIRED` en un undo pequeño. `RETENTION GUARANTEE` impide reutilizar undo antes de cumplir `UNDO_RETENTION`, pero a cambio puede provocar `ORA-30036` a los escritores si se llena el tablespace.

## Parte C · C06 · ORA-30036
1. La carga de `200000` filas necesitaba `5651` bloques (`44.1 MB`) de undo (`20261203T210145Z_C06_validar.txt`), mientras que `UNDO_L8` tenía solo `10 MB` fijos (`8.4 MB` `UNEXPIRED` y `0.6 MB` `EXPIRED`) y falló a los `2.95` s (`20261203T210127Z_C06_entender.txt`, `20261203T210130Z_C06_diagnosticar.txt`).
2. Partir la carga con `COMMIT` intermedios rompe la atomicidad de la operación (si falla a mitad quedan filas actualizadas y otras sin procesar) y libera undo antes de tiempo, aumentando el riesgo de `ORA-01555` en lectores concurrentes. Solo es aceptable en procesos idempotentes o reanudables por lotes donde no se exija todo-o-nada.

## Parte C · C12 · Recuperación de la instancia
1. Tras reiniciar, la cuenta `1` valía `1111` (confirmada antes del `SHUTDOWN ABORT`) y la cuenta `2` valía `1000` (su cambio no confirmado se deshizo) (`20261203T210502Z_C12_validar.txt`). En el alert log queda registrado el corte brusco (`Shutting down Oracle instance (abort) (OS id: 4126)`, `20261203T210331Z_C12_diagnosticar.txt`) y la recuperación automática posterior (`Completed crash recovery`, `20261203T210502Z_C12_validar.txt`).
2. En la fase *roll forward*, SMON aplica los online redo logs desde el último checkpoint rehaciendo todo (incluso lo no confirmado); después abre la base y en el *roll back* usa el undo reconstruido para deshacer las transacciones que seguían abiertas. No hubo que restaurar backups porque los datafiles estaban intactos y solo faltaba sincronizar memoria y redo pendiente.

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado: `14367408`; filas de la cuenta `77` antes: `20`, después del borrado: `0`, y recuperadas con `AS OF SCN 14367408`: `20` (`20261203T210225Z_C15_diagnosticar.txt`, `20261203T210230Z_C15_validar.txt`). Habría podido recuperarlas mientras los bloques de undo de ese borrado no fueran sobrescritos (al menos los `900` s de `UNDO_RETENTION` si hay espacio).
2. Con `TEMP_UNDO_ENABLED = FALSE` la inserción de `20000` filas generó `124748` bytes de redo; con `TRUE` generó solo `280` bytes (`20261203T210225Z_C15_diagnosticar.txt`). Al cambiar `UNDO_TABLESPACE` a `UNDO_L8B`, los `10` segmentos del nuevo quedaron `ONLINE` y los `10` de `UNDOTBS1` pasaron a `OFFLINE` (o `PENDING OFFLINE` si quedaran transacciones activas hasta que terminen).

## Parte D · Incidente 1 · INC-802
- **Síntoma (con números):** Fallo con `ORA-00060: deadlock detected while waiting for resource` en el lote nocturno `U8.TRANSFERIR_LOTE` al cruzar transferencias entre las cuentas `2008` y `2009` (`20261203T210853Z_INC-802_romper.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** Revisión del alert log y traza con `t8 interbloqueo` (`V$DIAG_ALERT_EXT` y `V$DIAG_TRACE_FILE_CONTENTS`, traza `FREE_ora_2533.trc`) e inspección del código fuente en `DBA_SOURCE`.
- **Causa raíz:** El procedimiento actualizaba `p_origen` (`línea 3`), dormía `2` s y actualizaba `p_destino` (`línea 5`) sin orden fijo; dos ejecuciones cruzadas (`2008->2009` y `2009->2008`) adquirían bloqueos `X` en orden inverso provocando un ciclo.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Reemplazar `U8.TRANSFERIR_LOTE` abriendo antes un cursor `SELECT id_cuenta FROM u8.cuenta WHERE id_cuenta IN (p_origen, p_destino) ORDER BY id_cuenta FOR UPDATE` para adquirir siempre los bloqueos `X` en orden ascendente de `id_cuenta` antes de los `UPDATE`.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261203T211029Z_INC-802_verificar.txt` (`0` errores `ORA-00060`, `0` otros errores y saldo final `1010` en la cuenta `2008`).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Imponer como norma de desarrollo el bloqueo ordenado por clave primaria (`ORDER BY ... FOR UPDATE`) en procesos que modifiquen múltiples filas de una misma tabla; se acepta una ligera serialización cuando dos lotes coinciden en las mismas cuentas.

## Parte D · Incidente 2 · INC-804
- **Síntoma (con números):** Los informes de cierre de hasta `24` minutos fallaban con `ORA-01555: snapshot too old` mientras se ejecutaban los lotes concurrentes (`20261203T211111Z_INC-804_romper.txt`).
- **Pasos del PB-8 seguidos (herramientas y vistas):** Diagnóstico con `t8 undo` (`V$PARAMETER`, `DBA_DATA_FILES`, `DBA_UNDO_EXTENTS` y `V$UNDOSTAT`).
- **Causa raíz:** El tablespace `UNDO_L8` tenía tamaño fijo de `10 MB` (`AUTOEXTENSIBLE = NO`) y `UNDO_RETENTION = 300` s (`5` min), insuficiente para sostener la lectura consistente de `24` min (`1440` s) frente a la escritura de los lotes.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** Redimensionar el datafile de `UNDO_L8` a `200M` con `AUTOEXTEND ON NEXT 50M MAXSIZE 2G` y ejecutar `ALTER SYSTEM SET undo_retention = 1800;` en `FREEPDB1` para cubrir los `24` min (`1440` s) con margen y permitir crecimiento automático.
- **Verificación (archivo de evidencia con todo OK):** `docs/bitacora/lab8/evidencia/incidentes/20261203T211232Z_INC-804_verificar.txt` (`INFORME OK: 200000 filas leídas`, `UNDO_RETENTION = 1800 s` y `AUTOEXTENSIBLE = 1`).
- **Prevención (qué evitaría que se repita) y qué precio aceptas:** Mantener los tablespaces de undo autoextensibles con `MAXSIZE` acotado y dimensionar `UNDO_RETENTION` por encima de `MAXQUERYLEN` en `V$UNDOSTAT`; se acepta un mayor consumo de disco en `UNDO_L8` durante ventanas de informes largos.

## Parte E · Reflexión
1. El caso más habitual en aplicaciones reales es **C04 (actualización perdida)** cuando un servicio lee un saldo o stock en memoria, valida reglas de negocio fuera de la base y luego sobrescribe con un `UPDATE` absoluto sin bloqueo. Ahora usaría `SELECT ... FOR UPDATE` cuando la lógica exige leer antes de decidir, o un `UPDATE` relativo (`SET saldo = saldo + :x`) / columna de versión optimista en APIs sin estado.
