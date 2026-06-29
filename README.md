# pgexercises-solutions

Repositorio personal dedicado a la resolución de problemas de algoritmos y estructuras de datos en PostgreSQL Exercises.

---

## Sobre PGExercises
Este sitio proporciona una serie de preguntas y explicaciones construidas sobre un único conjunto de datos simple. Está diseñado para aprender mediante la práctica y abarca desde cláusulas básicas (SELECT, WHERE), pasando por JOINs, hasta agregaciones, funciones de ventana y consultas recursivas.

---

## Estructura del Repositorio

* **clubdata_ddl.sql**: Script de definición de datos (DDL). Crea las tablas (bookings, facilities, members) y los objetos de la base de datos.
* **clubdata_data.sql**: Script de carga de datos. Inserta todo el set de pruebas del club para poder ejecutar las consultas locales.
* **PostgreSQLExercisesSolutions.md**: Archivo independiente que contiene los enunciados oficiales, enlaces a los retos y mis soluciones SQL desarrolladas paso a paso.

---

## Base de Datos (Esquema de Tablas)

El conjunto de datos simula la gestión de un club deportivo con la siguiente estructura base:

```sql
cd.members (memid, surname, firstname, address, zipcode, telephone, recommendedby, joindate)
cd.facilities (facid, name, membercost, guestcost, initialoutlay, monthlymaintenance)
cd.bookings (bookid, facid, memid, starttime, slots)
```

---

## Objetivo
Este repositorio sirve como mi espacio de práctica diaria para mantener los fundamentos frescos. El foco técnico en esta sección es dominar el estándar SQL, optimizar uniones complejas y entender el procesamiento analítico mediante funciones de ventana en PostgreSQL.







