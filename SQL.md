**Sintaxis de SQL:**
SQL es un lenguaje estándar que puede ser usado tanto para generar:
 * DDL(Data definition lenguage)  
 * DML(Data Manipulation lenguage)

La sintaxis que compone SQL:


1. Sentencia **CREATE**:
Esta sentencia se podría decir que es el inicio de este lenguaje, con esta se dara paso a crear las tablas que componen nuestra base de datos.

su forma en SQL seria

   * **CREATE TABLE nombreTabla(...);**


2. Sentencia **INSERT**:
Esta sentencia es muy importante pues una ves tengamos nuestra tabla creada por medio de esta sentencia vamos a poder agregar registros a nuestra tabla.

su forma en SQL seria:

   * **INSERT INTO nombreTabla VALUES(valores de cada atributo);**

o si lo que se desea es ingresar un valor dejando algunos atributos que no son obligatorios vacios
INSERT INTO nombreTabla(Nombre de las columnas que va asignar un valor) VALUES(valores de cada atributo);


3. Sentencia **DROP**:
Esta sentencia se usa para eliminar alguna tabla, tiene unas complicaciones de por medio, por ello hay que usarla con cuidado

su sentencia en SQL seria:

   * **DROP TABLE nombreTabla;**

Esta sentencia solo se puede usar si la tabla deseada no esta ligada como llave foranea con otra tabla en caso de que si se usa la siguiente

   * **DROP TABLE nombreTabla CASCADE CONSTRAINTS**

con esta sentencia anexada nos aseguramos que esos registros ligados se eliminen también y no haya complicaciones


4. Sentencia **SELECT**:
Esta sentencia nos sera útil para cuando ya tengamos registros guardados en nuestra tabla y queramos buscarlos

En SQL seria:

   * **SELECT nombreColumna FROM nombreTabla**;

o si se desean todos las columnas

   * **SELECT * FROM nombreTabla**;


5. Sentencia **ALTER**:
Esta sentencia es muy útil pues nos vas ayudar en modificar tanto la tabla como para agregar como para eliminar columnas

En SQL seria:
   * **ALTER TABLE nombreTabla ADD nombreColumna tipoDatoColumna;**  

para eliminar
   * **ALTER TABLE nombreTabla DROP nombreColumna;** 


6. Sentencia **DELETE**:
Esta sentencia se usa para eliminar un registro de una tabla

En SQL seria:
   * **DELETE FROM nombreTabla WHERE primaryKey;**


7. Sentencia **UPDATE**:
Con esta vamos a poder actualizar algún registro dentro de la tabla

En SQL seria:

Dato especifico
   * **UPDATE nombreTabla SET nombreColumna = dato WHERE primaryKey;**

Toda la columna
   * **UPDATE nombreTabla SET nombreColumna = dato;**


8. **Definir Atributos**
Dentro de la sentencia CREATE o ALTER se van a requerir que se agreguen el tipo de dato que van a almacenar por ellos debemos saber asignar

En SQL seria:
nombreAtributo TIPOATRIBUTO( especificación de cada atributo) NOT NULL

y si se desea que ese atributo siempre sea llenado se debe poner NOT NULL al final, o si se desea ser único el dato se debe por UNIQUE

9. **llaves primarias y foráneas**
Se debe señalar que llave es la primaria y en caso de que tenga llaves foráneas también referenciarlas 

en SQL seria:
nombreAtributo TIPOATRIBUTO( especificación de cada atributo) PRIMARY KEY;

y llave foranea 
FOREIGN Key(nombreLlaveForanea) REFERENCES nombreTabla

 