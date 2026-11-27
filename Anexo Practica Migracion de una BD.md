## Anexo Técnico: Investigación de Términos y Herramientas

---

### 1. Herramientas de Línea de Comandos (CLI)

* **`mariadb` (Cliente de línea de comandos):**
  Es el cliente oficial de terminal para interactuar con el servidor MariaDB. Permite ejecutar sentencias SQL de forma interactiva o no interactiva (mediante la bandera `-e` o redirección de archivos `< archivo.sql`). A partir de MariaDB 10.5, este binario reemplaza al tradicional comando `mysql` (el cual se mantiene únicamente como un enlace simbólico por retrocompatibilidad).

* **`mariadb-dump` (Utilidad de respaldo lógico):**
  Herramienta de exportación que extrae la estructura (DDL: *Data Definition Language*) y los registros (DML: *Data Manipulation Language*) de una o varias bases de datos, convirtiéndolos en un archivo de texto plano con sentencias SQL. A diferencia de un respaldo físico (como `mariabackup`, que copia archivos binarios del disco), un volcado lógico es portable entre distintas versiones de MariaDB/MySQL y sistemas operativos.

---

### 2. Parámetros y Banderas de Exportación (`mariadb-dump`)


| Parámetro | Función Técnica y Comportamiento Interno |
| :--- | :--- |
| **`--single-transaction`** | Establece el nivel de aislamiento de sesión en `REPEATABLE READ` y ejecuta `START TRANSACTION /*!40100 WITH CONSISTENT SNAPSHOT */`. Esto crea una fotografía lógica de la base de datos en un instante exacto utilizando el control de concurrencia multiversión (MVCC) de InnoDB, evitando bloqueos globales (`LOCK TABLES`) que detendrían aplicaciones en producción. |
| **`--routines`** | Incluye en el archivo `.sql` los procedimientos almacenados (*Stored Procedures*) y funciones definidas por el usuario (*Stored Functions*) alojados en la base de datos `mysql.proc` o `information_schema.routines`, los cuales son omitidos por defecto en un volcado estándar. |
| **`--triggers`** | Exporta los disparadores (*Triggers*) asociados a cada tabla. Aunque suele estar habilitado por defecto en versiones recientes, declararlo explícitamente garantiza que las reglas automatizadas ante eventos `INSERT`, `UPDATE` o `DELETE` se transfieran al destino. |
| **`--events`** | Incluye las tareas programadas del planificador de eventos (*Event Scheduler*) de MariaDB, asegurando que los trabajos recurrentes automatizados sigan existiendo tras la migración. |
| **`--databases`** | Modifica la salida del volcado para anteponer las instrucciones `CREATE DATABASE IF NOT EXISTS` y `USE <base_datos>;`. Resulta ideal para recuperación ante desastres (*Disaster Recovery*), pero debe omitirse cuando se desea clonar una base de datos bajo un nombre distinto. |

---

### 3. Conceptos de Arquitectura, Integridad y Auditoría

* **Motor de Almacenamiento InnoDB:**
  Es el motor transaccional por defecto en MariaDB. Soporta propiedades **ACID** (*Atomicidad, Consistencia, Aislamiento y Durabilidad*), bloqueo a nivel de fila (*row-level locking*), recuperación automática ante fallos mediante registros *redo/undo* y cumplimiento estricto de llaves foráneas (`FOREIGN KEY`).

* **Integridad Referencial (`FOREIGN KEY`):**
  Mecanismo relacional que garantiza que la relación entre dos tablas permanezca consistente. Impide que existan registros "huérfanos" en una tabla hija (ej. `libros`) haciendo referencia a un identificador inexistente en la tabla padre (ej. `autores`). Cuando se viola esta regla, el servidor responde con el código de error estándar `ERROR 1452 (23000)`.

* **`CHECKSUM TABLE` (Suma de Comprobación):**
  Instrucción SQL de diagnóstico que calcula un valor numérico (generalmente basado en el algoritmo CRC32) a partir del contenido completo de las filas de una tabla. Si dos tablas en distintos servidores o esquemas poseen exactamente los mismos registros, tipos de datos y codificación de caracteres, producirán exactamente el mismo valor de *checksum*. Cualquier alteración mínima (incluso un espacio o cambio de mayúscula) genera un número completamente distinto.

* **Vistas (`CREATE VIEW`):**
  Tablas virtuales cuyo contenido está definido por una consulta SQL almacenada en el diccionario de datos del servidor. No almacenan datos físicamente por sí mismas (a diferencia de las vistas materializadas en otros SGBD), sino que ejecutan dinámicamente la consulta subyacente cada vez que son invocadas.

* **Autenticación `unix_socket` vs. `mysql_native_password`:**
  En distribuciones Linux modernas, el usuario `root` de MariaDB suele autenticarse mediante el plugin `unix_socket`, el cual verifica las credenciales del sistema operativo (UID) en lugar de solicitar una contraseña interna, permitiendo el acceso directo mediante `sudo mariadb`. Cuando se configura autenticación tradicional por contraseña, se emplean plugins criptográficos como `mysql_native_password` o `ed25519`.

* **Modificadores de Cliente (`-e` y `\G`):**
  * **`-e` (*execute*):** Permite ejecutar consultas SQL directamente desde la shell de Bash sin entrar al modo interactivo, facilitando la automatización mediante scripts.
  * **`\G` (*Go vertical*):** Delimitador alternativo al punto y coma (`;`) que formatea la salida de una consulta de manera vertical (columna por fila), haciendo legibles resultados extensos como los de `SHOW CREATE TABLE`.

---

### 4. Referencias Oficiales

* MariaDB Foundation. *mariadb-dump Documentation*. Disponible en: <https://mariadb.com/kb/en/mariadb-dump/>
* MariaDB Foundation. *CHECKSUM TABLE Statement*. Disponible en: <https://mariadb.com/kb/en/checksum-table/>
* MariaDB Foundation. *InnoDB Storage Engine*. Disponible en: <https://mariadb.com/kb/en/innodb/>