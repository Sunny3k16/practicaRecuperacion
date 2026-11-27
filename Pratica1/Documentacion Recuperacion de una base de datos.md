# Documentacion Recuperación de una Base de Datos en MariaDB

**Alumno:** Jose Armando Guzman Medina  
**Carrera:** Ingeniería en Sistemas Computacionales  
**Institución:** TecNM Campus Milpa Alta II  
**Materia:** Administración de Base de Datos  
**Fecha:** 26 de noviembre de 2026  

---

## Introducción

La disponibilidad e integridad de la información constituyen pilares fundamentales en la administración de sistemas gestores de bases de datos (DBMS). Ante fallos humanos, corrupción de archivos o eliminaciones accidentales, contar con una estrategia de respaldo (*backup*) y recuperación ante desastres (*Disaster Recovery*) permite restaurar la continuidad operativa sin pérdida crítica de datos.

En esta práctica se implementan dos esquemas de recuperación en MariaDB desde la terminal de Linux: la restauración completa a partir de un volcado lógico (`mariadb-dump`) y la recuperación a un punto en el tiempo (*Point-in-Time Recovery* o PITR) mediante la reproducción controlada del registro binario (`mariadb-binlog`) hasta el instante exacto previo a un borrado accidental.

---

## Desarrollo

### Parte A: Respaldo y restauración completa

#### 1. Creación de la base de datos de origen y carga de datos
Se inició el cliente de MariaDB con privilegios administrativos, se creó la base de datos `tienda` junto con la tabla `clientes`, y se insertaron 5 registros iniciales para establecer la línea base.

```sql
CREATE DATABASE tienda;
USE tienda;

CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100)
);

INSERT INTO clientes (nombre, email) VALUES
('Ana Torres', 'ana@correo.com'),
('Luis Perez', 'luis@correo.com'),
('Maria Gomez', 'maria@correo.com'),
('Carlos Ruiz', 'carlos@correo.com'),
('Sofia Diaz', 'sofia@correo.com');

SELECT COUNT(*) FROM clientes;
```

* **Resultado obtenido:** Conteo confirmado de `5` registros en la tabla `clientes`.
* **Evidencia:**  
  ![Creación de base de datos tienda](1.png)

---

#### 2. Generación del respaldo lógico
Desde la terminal se exportó la estructura y los datos de la base `tienda` utilizando `mariadb-dump` con la bandera `--databases`.

```bash
mariadb-dump -u root -p --databases tienda > tienda_backup.sql
ls -lh tienda_backup.sql
```

* **Resultado obtenido:** Se generó el archivo `tienda_backup.sql` con integridad completa y tamaño superior a 0 bytes.
* **Evidencia:**  
  ![Generación del respaldo lógico](2.png)

---

#### 3. Simulación del desastre y restauración
Se eliminó intencionalmente la base de datos mediante `DROP DATABASE tienda;` para simular un incidente crítico. Posteriormente, se inyectó el archivo de respaldo en el servidor y se validó la presencia de los registros.

```bash
mariadb -u root -p < tienda_backup.sql
mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

* **Resultado obtenido:** La base de datos `tienda` fue reconstruida exitosamente con los 5 clientes originales intactos.
* **Evidencia:**  
  ![Restauración exitosa Parte A](3.png)

---

### Parte B: Recuperación Point-in-Time (PITR) con el Binlog

#### 1. Activación del registro binario (`log_bin`)
Se editó el archivo de configuración del servidor (`/etc/mysql/mariadb.conf.d/50-server.cnf`) habilitando `server-id = 1` y `log_bin = /var/log/mysql/mysql-bin.log`, reiniciando posteriormente el servicio de MariaDB.

```bash
sudo systemctl restart mariadb
mariadb -u root -p -e "SHOW VARIABLES LIKE 'log_bin';"
```

* **Resultado obtenido:** Variable `log_bin` confirmada en estado `ON`.
* **Evidencia:**  
  ![Activación de log_bin.1](4.1.png)
   ![Activación de log_bin.2](4.2.png)

---

#### 2. Respaldo base con coordenadas de binlog
Se generó un respaldo sincronizado mediante `--flush-logs` y `--master-data=2` para registrar la posición exacta del registro binario.

```bash
mariadb-dump -u root -p --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql
grep "CHANGE MASTER" tienda_pitr.sql
```

* **Resultado obtenido:**  
  `-- CHANGE MASTER TO MASTER_LOG_FILE='mysql-bin.000071', MASTER_LOG_POS=385;`
* **Evidencia:**  
  ![Coordenadas del binlog](5.png)

---

#### 3. Inserción posterior, marca de tiempo y simulación de borrado accidental
Se insertaron 2 registros adicionales (`Pedro Nunez` y `Laura Vega`), alcanzando 7 registros totales. Tras esperar 5 segundos, se registró la marca de tiempo con `SELECT NOW()`, y después de otros 5 segundos se ejecutó un `DELETE FROM clientes;` sin cláusula `WHERE`.

```sql
INSERT INTO clientes (nombre, email) VALUES
('Pedro Nunez', 'pedro@correo.com'),
('Laura Vega', 'laura@correo.com');

SELECT NOW();
-- Marca de tiempo obtenida: 2026-11-26 21:49:26

DELETE FROM clientes;
```

* **Resultado obtenido:** La tabla quedó con `0` registros tras el incidente simulado, conservando el punto de corte `2026-11-26 21:49:26`.
* **Evidencia:**  
  ![Inserción, marca de tiempo y borrado](6.1.png)
  ![Inserción, marca de tiempo y borrado](6.2.png)

---

#### 4. Restauración base y reproducción selectiva del binlog
Se restauró primero el respaldo base `tienda_pitr.sql` (recuperando los 5 clientes iniciales) y se reprodujeron las transacciones del archivo binario desde la posición `385` deteniendo la ejecución exactamente en `2026-11-26 21:49:26`.

```bash
mariadb -u root -p < tienda_pitr.sql

sudo mariadb-binlog --start-position=385 --stop-datetime="2026-11-26 21:49:26" \
    /var/log/mysql/mysql-bin.000071 | mariadb -u root -p

mariadb -u root -p -e "SELECT * FROM tienda.clientes;"
```

* **Resultado obtenido:** Se recuperaron los **7 clientes** (incluyendo a Pedro Nunez y Laura Vega), excluyendo por completo el comando `DELETE` accidental.
* **Evidencia:**  
  ![Recuperación PITR exitosa](./7.png)

---

## Conclusiones

En esta práctica se demostró que los respaldos lógicos tradicionales (`mariadb-dump`) son efectivos para restaurar el estado de una base de datos hasta el momento exacto en que se generó el volcado, pero resultan insuficientes para proteger las transacciones ocurridas posteriormente. La integración del registro binario (`log_bin`) junto con la herramienta `mariadb-binlog` permite alcanzar una recuperación granular (*Point-in-Time Recovery*), aislando errores humanos destructivos mediante coordenadas de posición en bytes y marcas temporales precisas.
