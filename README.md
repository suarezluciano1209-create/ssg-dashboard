# README - Desafío Técnico

## Instrucciones de instalación y ejecución

1. **Clonar el repositorio**
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd <NOMBRE_DEL_PROYECTO>
   ```

2. **Instalar dependencias**  
   Dependiendo del stack utilizado (Python o PHP):

   - Para **Python (Flask/Django)**:
     ```bash
     pip install -r requirements.txt
     ```
   - Para **PHP (>=8.1)**:
     Asegurarse de tener instalado PHP, Composer y un servidor web (Apache/Nginx).

3. **Configurar base de datos**
   - Crear una base de datos vacía en MySQL/PostgreSQL.
   - Ejecutar el script `prueba_tecnica_estructura_db.sql` incluido en el repositorio:
     ```bash
     mysql -u usuario -p nombre_base < prueba_tecnica_estructura_db.sql
     ```
   - Esto creará las tablas y cargará los datos de ejemplo.

4. **Ejecutar la aplicación**
   - Para Python (ejemplo Flask):
     ```bash
     flask run
     ```
   - Para PHP: colocar el proyecto en el directorio de su servidor web y acceder desde el navegador.

---

## Usuario demo (si aplica)
- Usuario: `demo`
- Password: `demo123`

---

## Carga de datos de ejemplo
El archivo `prueba_tecnica_estructura_db.sql` incluye:
- Tablas de usuarios, campañas, contactos y gestiones.
- Datos dummy de ejemplo (usuarios, campañas, gestiones).
- Relación lógica entre entidades.

Esto permite probar la aplicación inmediatamente después de la instalación.

---

## Fórmulas utilizadas para calcular las métricas

1. **Contactabilidad**  
   ```
   Contactabilidad (%) = (Gestiones efectivas / Gestiones totales) * 100
   ```
   *Gestión efectiva*: llamada donde se logra hablar con alguien.

2. **Penetración Bruta**  
   ```
   Penetración Bruta (%) = (Gestiones exitosas / Gestiones totales) * 100
   ```
   *Gestión exitosa*: llamada que culmina en una activación/venta.

3. **Penetración Neta**  
   ```
   Penetración Neta (%) = (Gestiones exitosas / Gestiones efectivas) * 100
   ```

---

## Ejemplos de consultas SQL

1. **Contactabilidad**
   ```sql
   SELECT 
     (SUM(CASE WHEN id_resultado IN (1,2,8) THEN 1 ELSE 0 END) / COUNT(*)) * 100 AS contactabilidad
   FROM gestiones;
   ```

2. **Penetración Bruta**
   ```sql
   SELECT 
     (SUM(CASE WHEN id_resultado = 1 THEN 1 ELSE 0 END) / COUNT(*)) * 100 AS penetracion_bruta
   FROM gestiones;
   ```

3. **Penetración Neta**
   ```sql
   SELECT 
     (SUM(CASE WHEN id_resultado = 1 THEN 1 ELSE 0 END) /
      SUM(CASE WHEN id_resultado IN (1,2,8) THEN 1 ELSE 0 END)) * 100 AS penetracion_neta
   FROM gestiones;
   ```

> Nota: Los códigos de `id_resultado` se pueden adaptar según la definición de la organización. Ejemplo: `1 = Venta`, `2 = Contactado`, `8 = Agendado`.

---

## Enfoque de priorización

Dado el alcance del desafío y el tiempo disponible, definí el siguiente orden de prioridades:

1. **Diseño de base de datos y carga de datos de ejemplo**  
   Es la base de toda la solución, permite integridad y cálculo de métricas.

2. **Cálculo de métricas principales (KPIs)**  
   Implementación de consultas SQL para Contactabilidad, Penetración Bruta y Penetración Neta.

3. **Dashboard con filtros dinámicos**  
   Para que el supervisor pueda analizar resultados según fechas, campañas y agentes.

4. **Snapshots**  
   Guardar los KPIs junto con parámetros de filtro, asegurando consistencia en las consultas históricas.

5. **Documentación y ejemplos**  
   Guía clara para instalación, uso y comprensión de las fórmulas.

En resumen, primero prioricé la **base de datos y métricas**, luego la **usabilidad del dashboard y snapshots**, y finalmente la **documentación clara**.

---

## Licencia
Este proyecto fue desarrollado para fines de prueba técnica y no está destinado a producción.
