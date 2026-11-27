# Documentacion Migración de una Base de Datos en MariaDB

* **Materia:**  Administración de Bases de Datos
* **Práctica:** Práctica 2 – Migración de una base de datos en MariaDB
* **Alumno:** Guzman Medina Jose Armando
* **Fecha:** 26 de noviembre de 2026

---

## Introducción

La migración de bases de datos es una tarea crítica dentro de la administración de sistemas de información, ya que permite trasladar estructuras, registros y objetos lógicos (como vistas, disparadores o procedimientos almacenados) hacia nuevos entornos sin comprometer la disponibilidad ni la integridad de los datos. 

En esta práctica se lleva a cabo el proceso completo de respaldo lógico, exportación e importación de una base de datos relacional (`biblioteca`) hacia una nueva instancia (`biblioteca_nueva`) utilizando exclusivamente herramientas nativas de MariaDB desde la terminal de Linux (`mariadb` y `mariadb-dump`). Asimismo, se aplican métodos de auditoría y validación (conteo de registros, cálculo de *checksums* y pruebas de integridad referencial) para garantizar que la transferencia se haya realizado sin pérdidas ni alteraciones.

---

## Desarrollo

### Paso 1. Creación de la base de datos de origen

Se creó un directorio de trabajo aislado (`~/practica2`) y se accedió a la consola interactiva de MariaDB. Posteriormente, se creó la base de datos `biblioteca`, definiendo las tablas `autores` y `libros` relacionadas mediante una llave foránea (`FOREIGN KEY`), se insertaron sus registros iniciales y se construyó la vista `v_libros_autor`.

```sql
CREATE DATABASE biblioteca;
USE biblioteca;

CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);

CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);

-- Inserción de registros y creación de vista
CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l JOIN autores a ON a.id = l.autor_id;
```

* **Resultados obtenidos:** Se crearon las tablas relacionales y al consultar la vista `v_libros_autor` se visualizaron correctamente los 4 libros asociados a sus respectivos autores.

![Captura Paso 1](./1.png)

---

### Paso 2. Registro de métricas iniciales (Baseline)

Antes de extraer los datos, se ejecutó una consulta para contabilizar las filas de cada tabla y obtener sus sumas de comprobación mediante `CHECKSUM TABLE`, estableciendo los valores de referencia contra los cuales se validará el destino.

```bash
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```

* **Resultados obtenidos:**
  * Filas en `autores`: **3**
  * Filas en `libros`: **4**

![Captura Paso 2](2.png)

---

### Paso 3. Respaldo de seguridad previo

Siguiendo las buenas prácticas de administración, se generó un respaldo completo de la base original incluyendo la sentencia de creación de la base de datos (`--databases`) antes de realizar la migración.

```bash
mariadb-dump -u root -p --databases biblioteca > respaldo_previo.sql
ls -lh respaldo_previo.sql
```

* **Resultados obtenidos:** Se generó el archivo `respaldo_previo.sql`.

![Captura Paso 3](3.png)

---

### Paso 4. Exportación de la base de datos para migración

Se ejecutó `mariadb-dump` omitiendo la bandera `--databases` para evitar que el archivo resultante contenga instrucciones ligadas al nombre original (`CREATE DATABASE biblioteca` y `USE biblioteca`), agregando `--single-transaction` para mantener la consistencia de los datos sin bloquear tablas.

```bash
mariadb-dump -u root -p --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```

* **Resultados obtenidos:** Se obtuvo el archivo `biblioteca_migracion.sql` conteniendo únicamente las definiciones de tablas, vista y sentencias de inserción listas para importarse en un nuevo esquema.

![Captura Paso 4](4.png )

---

### Paso 5 y 6. Creación de la base de datos destino e importación

Se creó la nueva base de datos `biblioteca_nueva` y se volcó en ella el contenido del archivo generado en el paso anterior mediante redirección de entrada estándar (`<`).

```bash
mariadb -u root -p -e "CREATE DATABASE biblioteca_nueva;"
mariadb -u root -p biblioteca_nueva < biblioteca_migracion.sql
```

* **Resultados obtenidos:** Ambos comandos se ejecutaron limpiamente y finalizaron sin arrojar errores ni advertencias en la consola.

![Captura Pasos 5 y 6](5.png)

---

### Paso 7. Validación de la migración

Se realizaron cuatro comprobaciones sobre `biblioteca_nueva` para certificar la integridad de la información y de la estructura migrada:

```bash
# 7.1 Conteo y Checksum
mariadb -u root -p -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"

# 7.2 Funcionamiento de vista
mariadb -u root -p -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"

# 7.3 Prueba de integridad referencial (debe fallar)
mariadb -u root -p -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"

# 7.4 Verificación de estructura
mariadb -u root -p -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```

* **Resultados obtenidos:**
  1. **Conteo y Checksum:** Se obtuvieron **3 autores**, **4 libros** y exactamente los mismos valores de `Checksum` que en el origen.
  2. **Vista:** `v_libros_autor` devolvió los 4 registros esperados sin errores de referencia.
  3. **Integridad referencial:** Al intentar insertar un libro con `autor_id = 999`, el motor arrojó `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails`, confirmando que la llave foránea sigue activa.
  4. **Estructura:** `SHOW CREATE TABLE` mostró la definición íntegra de columnas, índices y restricciones `FOREIGN KEY`.

![Captura Paso 7](7.png)

---

### Paso 8. Tabla Comparativa de Resultados

| Comprobación | Origen (`biblioteca`) | Destino (`biblioteca_nueva`) | ¿Coincide? |
| :--- | :---: | :---: | :---: |
| Filas en `autores` | 3 | 3 | Sí |
| Filas en `libros` | 4 | 4 | Sí |
| Checksum `autores` | 4192191419 | 4192191419 | Sí |
| Checksum `libros` | 1759993422 | 1759993422 | Sí |
| Vista `v_libros_autor` funciona | Sí | Sí | Sí |
| Clave foránea activa | Sí | Sí | Sí |

---

## Cuestionario 

1. **¿Por qué se hace un respaldo antes de migrar?**
   Para contar con un punto de restauración íntegro en caso de que ocurra un fallo técnico, corte de energía, corrupción de archivos o error humano durante el traslado, garantizando que la información original nunca se pierda.

2. **¿Para qué sirve la opción `--single-transaction`?**
   Inicia una transacción aislada en tablas transaccionales como InnoDB antes de volcar los datos. Esto permite realizar el respaldo en caliente sin bloquear lecturas ni escrituras y garantiza que todas las tablas exportadas reflejen exactamente el mismo instante de tiempo.

3. **¿Qué diferencia hay entre exportar con y sin `--databases`?**
   * **Con `--databases`:** El archivo `.sql` incluye las instrucciones `CREATE DATABASE` y `USE nombre_bd;`, forzando a que la restauración se realice sobre el nombre de la base original.
   * **Sin `--databases`:** El volcado solo contiene las sentencias de creación de tablas, vistas e inserción de registros, lo que permite importar los datos dentro de cualquier base de datos destino con un nombre diferente.

4. **¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?**
   El conteo total de registros por tabla (`SELECT COUNT(*)`) y el cálculo de suma de comprobación (`CHECKSUM TABLE`), el cual valida a nivel de bits que el contenido exacto de las filas y columnas sea idéntico entre origen y destino.

5. **Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?**
   Transferir el archivo de volcado (`biblioteca_migracion.sql`) desde el servidor de origen hacia el servidor remoto utilizando un protocolo seguro como `scp`, `sftp` o `rsync` antes de importarlo, o bien conectarse de forma remota al servidor destino indicando su dirección IP (`-h <IP_SERVIDOR>`) al ejecutar el cliente `mariadb`.

---

## Conclusiones

En esta práctica se comprobó que el uso de las utilidades nativas `mariadb-dump` y `mariadb` permite realizar migraciones lógicas completas de manera rápida, controlada y confiable. Ademas de la importancia de parametrizar correctamente el volcado de datos (omitiendo `--databases` para cambiar el nombre del esquema destino y utilizando `--single-transaction` para preservar la consistencia), así como la relevancia de realizar respaldos preventivos previos a cualquier intervención. Finalmente, se verificó que la validación post-migración mediante `CHECKSUM TABLE` y pruebas de restricción de llaves foráneas es indispensable para certificar tanto la exactitud de los datos como la preservación de las reglas de negocio de la base de datos.