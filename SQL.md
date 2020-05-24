12. Sintaxis de SQL:
SQL es un lenguaje estándar que puede ser usado tanto para generar:
 * DDL(Data definition lenguage)  
 * DML(Data Manipulation lenguage)

La sintaxis que compone SQL:

Sentencia **CREATE**:
Esta sentencia se podría decir que es el inicio de este lenguaje, con esta se dara paso a crear las tablas que componen nuestra base de datos.

su forma en SQL seria

**CREATE TABLE nombreTabla(...);**

Sentencia **INSERT**:
Esta sentencia es muy importante pues una ves tengamos nuestra tabla creada por medio de esta sentencia vamos a poder agregar registros a nuestra tabla.

su forma en SQL seria:

**INSERT INTO nombreTabla VALUES(valores de cada atributo);**

o si lo que se desea es ingresar un valor dejando algunos atributos que no son obligatorios vacios
INSERT INTO nombreTabla(Nombre de las columnas que va asignar un valor) VALUES(valores de cada atributo);

Sentencia **DROP**:
Esta sentencia se usa para eliminar alguna tabla, tiene unas complicaciones de por medio, por ello hay que usarla con cuidado

su sentencia en SQL seria:

**DROP TABLE nombreTabla;**

Esta sentencia solo se puede usar si la tabla deseada no esta ligada como llave foranea con otra tabla en caso de que si se usa la siguiente

**DROP TABLE nombreTabla CASCADE CONSTRAINTS**

con esta sentencia anexada nos aseguramos que esos registros ligados se eliminen también y no haya complicaciones

13. SQL para definir estructuras de datos y sus restricciones
14. Instrucciones INSERT