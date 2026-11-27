# Investigación de Términos y Herramientas

---

## 1. Herramientas de Línea de Comandos

| Herramienta | Función Principal | Mecanismo Técnico |
| :--- | :--- | :--- |
| **`mariadb-dump`** | Utilidad de respaldo lógico. | Consulta las tablas del servidor y traduce tanto su esquema (`DDL`) como sus registros (`DML`) a un archivo de texto plano con sentencias SQL ejecutables. |
| **`mariadb-binlog`** | Lector y decodificador de registros binarios. | Convierte los archivos binarios (`mysql-bin.0000XX`) generados por el servidor en texto SQL legible, permitiendo filtrar eventos por rango de tiempo o posición en bytes para reinyectarlos al motor. |

---

## 2. Conceptos y Parámetros Clave

### Binary Log (`log_bin`)
Es un conjunto de archivos secuenciales donde MariaDB registra todos los eventos que alteran datos o estructuras de bases de datos (excluyendo consultas de solo lectura como `SELECT`). Sus dos propósitos principales en entornos de producción son la **replicación** entre servidores maestro-esclavo y la **recuperación a un punto en el tiempo (PITR)**.

### Point-in-Time Recovery (PITR)
Estrategia de recuperación ante desastres que permite restaurar una base de datos al estado exacto en que se encontraba en un segundo específico. Se compone siempre de dos fases:
1. Restauración de un **respaldo completo base** tomado antes del incidente.
2. Reproducción incremental de las transacciones registradas en el **binlog** desde la posición del respaldo hasta el instante previo al fallo.

### `server-id`
Identificador numérico único (entero positivo) asignado a una instancia de MariaDB dentro de una topología de replicación o auditoría. MariaDB exige definir `server-id` en el archivo de configuración (`50-server.cnf`) como requisito obligatorio para habilitar la escritura del registro binario (`log_bin`).

### Parámetro `--flush-logs`
Instrucción pasada a `mariadb-dump` que ordena al servidor cerrar el archivo de registro binario actual e iniciar uno nuevo numerado consecutivamente (por ejemplo, pasar de `mysql-bin.000070` a `mysql-bin.000071`) justo antes de comenzar el volcado. Esto facilita aislar todas las operaciones posteriores al respaldo en un archivo limpio.

### Parámetro `--master-data=2`
Opción de `mariadb-dump` que escribe las coordenadas binarias (`MASTER_LOG_FILE` y `MASTER_LOG_POS`) dentro del archivo `.sql` resultante en formato de comentario SQL (`-- CHANGE MASTER TO...`). El valor `2` indica que la línea debe permanecer comentada para no ejecutarse automáticamente como configuración de replicación, sirviendo exclusivamente como referencia informativa para el administrador.

### Parámetros `--start-position` y `--stop-datetime`
Filtros de precisión utilizados en `mariadb-binlog`:
* **`--start-position=N`:** Indica el byte exacto donde inicia la lectura de eventos (obtenido de `MASTER_LOG_POS`), omitiendo transacciones previas que ya estaban incluidas en el respaldo base.
* **`--stop-datetime="YYYY-MM-DD HH:MM:SS"`:** Detiene la lectura y salida de instrucciones SQL en el segundo especificado, permitiendo descartar comandos destructivos ejecutados posteriormente.
