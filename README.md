# Ejercicio Práctico - SQL: Llaves, DDL/DML y Consultas de Agregación

## Descripción

Este ejercicio consiste en la creación de una base de datos relacional utilizando PostgreSQL, aplicando conceptos de DDL (Data Definition Language), DML (Data Manipulation Language) y consultas SQL.

Se desarrolló una base de datos compuesta por las tablas **Clientes** y **Cuentas**, relacionadas mediante una clave foránea. Posteriormente se insertaron registros de prueba, se realizaron operaciones de actualización y eliminación de datos, y finalmente se resolvieron consultas utilizando funciones de agregación, JOIN, GROUP BY, HAVING y subconsultas.

---

## Tecnologías utilizadas

- PostgreSQL 18
- pgAdmin 4
- SQL

---

## Contenido del proyecto

```
├── ejercicio6.sql
├── README.md
├── ejercicio práctico SQL LLAVES.pdf
└── Capturas/
    ├── 01_tablaclientes_cuentas.png
    ├── 02_Clientes_Insertados.png
    ├── 02_cuentas_Insertadas.png
    ├── 02_UPDATE.png
    ├── 02_DELETE.png
    ├── 03_Mayor_edad.png
    ├── 04_Saldo_negativo.png
    ├── 05_Cantidad_Cuentas.png
    ├── 06_Saldo_Combinado.png
    └── 07_Saldo_Clientes_Negativo.png
```

---

## Actividades realizadas

### DDL

- Creación de la tabla **Clientes**.
- Creación de la tabla **Cuentas**.
- Definición de claves primarias.
- Definición de clave foránea.
- Creación de secuencias.
- Aplicación de restricciones mediante `CHECK`.

---

### DML

Se realizaron las siguientes operaciones:

- Inserción de registros en la tabla **Clientes**.
- Inserción de registros en la tabla **Cuentas**.
- Actualización de información mediante `UPDATE`.
- Eliminación de registros mediante `DELETE`.

---

## Consultas realizadas

### Q3

Listar las cuentas del cliente con mayor edad.

### Q4

Listar el promedio de edad de los clientes que poseen al menos una cuenta con saldo negativo.

### Q5

Listar el nombre y la cantidad de cuentas de los clientes que poseen más de una cuenta.

### Q6

Listar el saldo combinado (suma de todas las cuentas) de cada cliente que tenga más de una cuenta.

### Q7

Listar todos los clientes y su saldo combinado de aquellos clientes que tengan al menos una cuenta con saldo negativo.

---

## Conceptos aplicados

Durante el desarrollo del ejercicio se utilizaron los siguientes conceptos de SQL:

- CREATE TABLE
- PRIMARY KEY
- FOREIGN KEY
- CHECK
- CREATE SEQUENCE
- INSERT
- UPDATE
- DELETE
- SELECT
- JOIN
- GROUP BY
- HAVING
- Funciones de agregación (`SUM`, `COUNT`, `AVG`, `MAX`)
- Subconsultas

---

## Autor

**Jenny**

Bootcamp Full Stack JavaScript