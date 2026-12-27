# Migración de inventario_legacy

Los dos scripts contienen la estructura, la carga de las 75 filas, los objetos programables y consultas de validación. Ejecute cada uno en un destino limpio. Los archivos están codificados en UTF-8.

## SQL Server 2022

Abra [SQLServer.sql](SQLServer.sql) en SSMS y ejecute el archivo completo con permiso para crear bases. También puede usar `sqlcmd -S SERVIDOR -E -I -b -f 65001 -i SQLServer.sql`. En nuevas conexiones de sqlcmd use -I para activar QUOTED_IDENTIFIER. Si ya existe inventario_legacy, use una instancia limpia.

[Diagrama exportado desde SQL Server Management Studio 22](ERD_SQLServer.png)

## Oracle Database

Ejecute [Oracle.sql](Oracle.sql) en un esquema vacío con cuota y permisos para crear tablas, vistas, procedimientos y triggers. Use SQL Developer (F5) o SQL*Plus con NLS_LANG configurado para AL32UTF8 y ejecute `@Oracle.sql`. Probado en Oracle AI Database Free 26ai. El procedimiento devuelve un SYS_REFCURSOR que el script imprime.

[Diagrama obtenido de USER_TABLES, USER_TAB_COLS, USER_CONSTRAINTS y USER_CONS_COLUMNS](ERD_Oracle.png)

## Resultados de control

| Consulta | MariaDB | SQL Server | Oracle |
|---|---:|---:|---:|
| Filas en las seis tablas | 75 | 75 | 75 |
| Suma de ventas | 6737.00 | 6737.00 | 6737.00 |
| Valor del inventario | 63458.00 | 63458.00 | 63458.00 |

La prueba al final de cada script elimina dos detalles y traslada otro entre ventas. Los importes de las ventas 1 y 2 deben pasar por (10, 510), (0, 530) y (10, 510). El ROLLBACK recupera los importes originales (2610, 510). El diagrama de SQL Server se exportó desde la opción Diagramas de base de datos de SSMS. El diagrama de Oracle se generó con Graphviz a partir de los metadatos del esquema INV.

