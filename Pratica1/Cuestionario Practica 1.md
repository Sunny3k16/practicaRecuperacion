# Cuestionario Recuperación de una Base de Datos en MariaDB

**Alumno:** Jose Armando Guzman Medina  

---

### 1. ¿Qué datos se habrían perdido si solo hubieras usado el respaldo de la Parte A?
Se habrían perdido las transacciones de escritura (inserciones, actualizaciones o eliminaciones) ejecutadas con posterioridad al momento en que se generó el archivo `tienda_backup.sql`. En el escenario de esta práctica se habrían perdido los registros de **Pedro Nunez** y **Laura Vega** dejando la tabla únicamente con los 5 clientes que al inicio insertamos.

---

### 2. ¿Para qué sirve la opción `--master-data=2`?
Inserta dentro del archivo de volcado `.sql` un comentario SQL con la directiva `CHANGE MASTER TO MASTER_LOG_FILE='...', MASTER_LOG_POS=...;`. Este registro documenta el nombre exacto del archivo de registro binario activo y el desplazamiento en bytes (*offset*) correspondiente al instante preciso en que se tomó el respaldo, proporcionando el punto de partida exacto desde donde `mariadb-binlog` debe comenzar a leer los eventos posteriores, basicamente un tipo de "identificador".

---

### 3. ¿Por qué es necesario activar el binlog antes de que ocurra el error?
Porque el registro binario opera como un historial secuencial en tiempo real que registra únicamente las sentencias que modifican datos o estructuras (`INSERT`, `UPDATE`, `DELETE`, `CREATE`, `ALTER`, `DROP`) a partir del momento en que se habilita. Si el servidor no tenía activo `log_bin` antes del incidente, no existe registro de las transacciones ocurridas entre el último respaldo y el fallo, haciendo imposible la recuperación a un punto en el tiempo.

---

### 4. ¿Por qué se esperaron 5 segundos antes y después de anotar la hora?
Porque el parámetro `--stop-datetime` filtra las transacciones utilizando una resolución de segundos (`YYYY-MM-DD HH:MM:SS`). Esperar 5 segundos antes de consultar `SELECT NOW()` y otros 5 segundos antes de ejecutar el `DELETE` garantiza que las inserciones válidas, la marca de tiempo de referencia y la sentencia destructiva queden almacenadas con marcas de tiempo distintas dentro del binlog. De este modo se evita que una operación válida quede excluida o que el `DELETE` accidental se ejecute dentro del mismo segundo límite.