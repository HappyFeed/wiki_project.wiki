**9. Elementos del modelo relacional**

**Relaciones**: Las relaciones son tablas que contienen filas(registros individuales) y columnas(Atributos), la cual contiene información de los objetos representados en la base de datos.

**Atributos**: Los atributos se pueden ver como el nombre de cada columna, el orden en el que aparezcan no importa y cada columna solo puede tener un valor.

**Dominio**: Es un conjunto de valores aceptados para esa relación y proveen gran información semántica de la relación.

**Tupla**: Es un registro individual en la relación (fila),cada tupla es única y la relación es independiente del orden que tome.

**Grado**: Es la cantidad de atributos que la relación contenga.

**Cardinalidad**: La cardinalidad de una relación es la cantidad de tuplas que contenga.

**Database**: es una coleccion de relaciones normalizadas. 


**10. Ejemplo Base de datos en modelo relacional**

Tenemos la siguiente relación:

![Image Alt](https://github.com/HappyFeed/wiki_project/raw/master/relacion.png)

donde su representación en el modelo relacional seria:

![Image Alt](https://github.com/HappyFeed/wiki_project/blob/master/ta.png)

Donde:
 * La relación seria "Hotel"
 * Los atributos { hotelNO, hotelName, city}
 * Las tuplas serian las 5 filas
 * Su grado seria de 3 
 * Su cardinalidad seria de 5

Y su dominio estaría dado por:

![Image Alt](https://github.com/HappyFeed/wiki_project/blob/master/d.png)


**11. Restricciones de Integridad**

Primero debemos conocer los conceptos de:

 * ** Super key**: Un atributo que identifica únicamente a una tupla en una relación.

 * **Candidate key**: Es una super key, pero que no identifica necesariamente una relación.

**Entity integrity**: Aplica para las relaciones base (entidades) y dice que ningún atributo que sea llave primaria puede ser NULL.

**Referential integrity**: Una llave foránea necesariamente tiene que estar ligada a una llave candidata en su relacion de origen, de otra manera esta sera null.

**General constraint**: Son reglas que establecen los usuarios y administradores del database


**Ejemplo de Transformación de modelo conceptual a relaciones o tablas**
