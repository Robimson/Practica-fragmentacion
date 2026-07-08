# Práctica: Fragmentación de una BD Distribuida con postgres_fdw

**Asignatura:** Aplicaciones Distribuidas (ISR-701) · UTEQ  
**Escenario:** Cafetería UTEQ con tres sedes (Campus, Babahoyo, Ventanas)

Esta práctica implementa un esquema de fragmentación horizontal, vertical y mixta de forma nativa a nivel de base de datos utilizando PostgreSQL 16 y la extensión `postgres_fdw`. El nodo `pg-campus` actúa como **coordinador y capa de distribución**, enrutando consultas a los shards remotos y reconstruyendo las vistas globales (`UNION ALL` para horizontal y `JOIN` para vertical).

---

## Estructura del Repositorio

* `practica-fragmentacion/` (Carpeta raíz del proyecto)
    * `docker-compose.yml` (Configuración de los tres nodos PostgreSQL)
    * `sql/` (Directorio de scripts SQL secuenciales)

---

## Secuencia Completa de Comandos (Terminal del IDE)

Copia este bloque unificado y ejecuta los comandos de manera consecutiva en la consola de tu IDE (PowerShell):

```powershell

# PASO 1: DESPLIEGUE DE SERVIDORES

docker compose up -d
docker compose ps


# PASO 2: CREACIÓN DEL ESQUEMA DE REFERENCIA (pg-campus)

Get-Content sql/01_esquema_central.sql | docker exec -i pg-campus psql -U admin -d cafeteria


# PASO 3: CARGA INICIAL DE DATOS DE PRUEBA (pg-campus)

Get-Content sql/02_datos.sql | docker exec -i pg-campus psql -U admin -d cafeteria

# PASO 4: FRAGMENTACIÓN HORIZONTAL (Pedidos por Sede)

# Inicializar tabla pedidos en cada uno de los nodos:
Get-Content sql/03_fragmentacion_horizontal.sql | Select-String -Pattern "DROP|CREATE|pedido_id|cliente_id|producto_id|fecha|monto|sede|\);" | docker exec -i pg-campus psql -U admin -d cafeteria
Get-Content sql/03_fragmentacion_horizontal.sql | Select-String -Pattern "DROP|CREATE|pedido_id|cliente_id|producto_id|fecha|monto|sede|\);" | docker exec -i pg-babahoyo psql -U admin -d cafeteria
Get-Content sql/03_fragmentacion_horizontal.sql | Select-String -Pattern "DROP|CREATE|pedido_id|cliente_id|producto_id|fecha|monto|sede|\);" | docker exec -i pg-ventanas psql -U admin -d cafeteria

# Insertar pedidos locales en pg-campus (Sede Campus)
docker exec -i pg-campus psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (1, 1, 1, '2026-03-01', 0.75, 'Campus');"
docker exec -i pg-campus psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (3, 3, 2, '2026-03-02', 1.00, 'Campus');"
docker exec -i pg-campus psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (7, 1, 3, '2026-03-04', 2.50, 'Campus');"

# Insertar pedidos locales en pg-babahoyo (Sede Babahoyo)
docker exec -i pg-babahoyo psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (2, 2, 3, '2026-03-01', 2.50, 'Babahoyo');"
docker exec -i pg-babahoyo psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (6, 6, 1, '2026-03-03', 0.75, 'Babahoyo');"
docker exec -i pg-babahoyo psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (8, 2, 2, '2026-03-04', 1.00, 'Babahoyo');"

# Insertar pedidos locales en pg-ventanas (Sede Ventanas)
docker exec -i pg-ventanas psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (4, 4, 4, '2026-03-02', 1.25, 'Ventanas');"
docker exec -i pg-ventanas psql -U admin -d cafeteria -c "INSERT INTO pedidos VALUES (5, 5, 5, '2026-03-03', 1.00, 'Ventanas');"


# PASO 5: FRAGMENTACIÓN VERTICAL (Clientes)

# Crear fragmento público en pg-campus
Get-Content sql/04_fragmentacion_vertical.sql | Select-String -Pattern "DROP|CREATE|clientes_publicos|cliente_id|nombre|ciudad|\);" | docker exec -i pg-campus psql -U admin -d cafeteria
docker exec -i pg-campus psql -U admin -d cafeteria -c "INSERT INTO clientes_publicos VALUES (1, 'Maria Alvarado', 'Quevedo'), (2, 'Luis Cedeno', 'Babahoyo'), (3, 'Ana Vera', 'Quevedo'), (4, 'Jose Mendoza', 'Ventanas'), (5, 'Carla Zambrano', 'Ventanas'), (6, 'Pedro Suarez', 'Babahoyo');"

# Crear fragmento privado en pg-babahoyo
Get-Content sql/04_fragmentacion_vertical.sql | Select-String -Pattern "DROP|CREATE|clientes_contacto|cliente_id|email|telefono|\);" | docker exec -i pg-babahoyo psql -U admin -d cafeteria
docker exec -i pg-babahoyo psql -U admin -d cafeteria -c "INSERT INTO clientes_contacto VALUES (1, 'maria@uteq.edu.ec', '0991111111'), (2, 'luis@uteq.edu.ec', '0992222222'), (3, 'ana@uteq.edu.ec', '0993333333'), (4, 'jose@uteq.edu.ec', '0994444444'), (5, 'carla@uteq.edu.ec', '0995555555'), (6, 'pedro@uteq.edu.ec', '0996666666');"


# PASO 6: FRAGMENTACIÓN MIXTA (Clientes por Ciudad y Sensibilidad)

# Fragmento Público Quevedo (en pg-campus)
Get-Content sql/05_fragmentacion_mixta.sql | Select-String -Pattern "DROP|CREATE|clientes_pub_quevedo|cliente_id|nombre|ciudad|\);" | docker exec -i pg-campus psql -U admin -d cafeteria
docker exec -i pg-campus psql -U admin -d cafeteria -c "INSERT INTO clientes_pub_quevedo VALUES (1, 'Maria Alvarado', 'Quevedo'), (3, 'Ana Vera', 'Quevedo');"

# Fragmento Público Provincias (en pg-ventanas)
Get-Content sql/05_fragmentacion_mixta.sql | Select-String -Pattern "DROP|CREATE|clientes_pub_otros|cliente_id|nombre|ciudad|\);" | docker exec -i pg-ventanas psql -U admin -d cafeteria
docker exec -i pg-ventanas psql -U admin -d cafeteria -c "INSERT INTO clientes_pub_otros VALUES (2, 'Luis Cedeno', 'Babahoyo'), (4, 'Jose Mendoza', 'Ventanas'), (5, 'Carla Zambrano', 'Ventanas'), (6, 'Pedro Suarez', 'Babahoyo');"

# Fragmentos de Contacto (en pg-babahoyo)
Get-Content sql/05_fragmentacion_mixta.sql | Select-String -Pattern "DROP|CREATE|clientes_con_quevedo|clientes_con_otros|cliente_id|email|telefono|\);" | docker exec -i pg-babahoyo psql -U admin -d cafeteria
docker exec -i pg-babahoyo psql -U admin -d cafeteria -c "INSERT INTO clientes_con_quevedo VALUES (1, 'maria@uteq.edu.ec', '0991111111'), (3, 'ana@uteq.edu.ec', '0993333333');"
docker exec -i pg-babahoyo psql -U admin -d cafeteria -c "INSERT INTO clientes_con_otros VALUES (2, 'luis@uteq.edu.ec', '0992222222'), (4, 'jose@uteq.edu.ec', '0994444444'), (5, 'carla@uteq.edu.ec', '0995555555'), (6, 'pedro@uteq.edu.ec', '0996666666');"


# PASO 7: CONFIGURACIÓN DE ENLACES Y VISTAS GLOBALES (pg-campus)

Get-Content sql/06_vistas_globales.sql | docker exec -i pg-campus psql -U admin -d cafeteria


# PASO 8: VERIFICACIÓN DE REGLAS DISTRIBUIDAS (pg-campus)

Get-Content sql/07_verificacion.sql | docker exec -i pg-campus psql -U admin -d cafeteria