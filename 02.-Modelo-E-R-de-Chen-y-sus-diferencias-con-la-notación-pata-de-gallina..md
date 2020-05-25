
<h2>Modelo Entidad/Relación de Chen</h2>
<p>
Es un notación creada por Peter Chen para la modelación de Datos.

En el modelo entidad-relación, el mundo se representa por un conjunto de entidades que presentan atributos, definidos sobre un cierto dominio de datos(Muy importante!). Las entidades se vinculan mediante relaciones. En principio, estas relaciones pueden ser n-arias, pero en la práctica se trabaja con relaciones binarias. Por ejemplo, una relación ternaria entre entidades X, Y y Z puede representarse por una nueva entidad W que tenga relaciones binarias con cada una de X, Y y Z. Pero por ahora si podremos dibujarlas como son.

<h4>Ejemplos</h4>

*    Entidades: Persona, Univeridad, Ciudad.

*    Atributos: nombrePersona, nombreUniversidad, nombreCiudad.

*    Relaciones: "estudia en", "está ubicada en", "enseña a", "contiene a".

*    Instancias de entidades: Juanito Arawak, Icesi, Cali. 

*   Instancias de relaciones: Juanito Arawak estudia en Icesi, Icesi está ubicado en Cali.


 
</p>

<p>
<h4>Cardinalidad de las relaciones</h4>
 
Una relación R entre dos entidades X y Z se puede clasificar de acuerdo con su cardinalidad:
 
* R es uno a uno cuando a cada instancia de X le corresponde una y solo una instancia de Z.
* R es uno a muchos cuando a cada instancia de X le pueden corresponder varias instancias de Z, pero cada instancia de Z sólo se relaciona con una única instancia de X.
* R es muchos a muchos cuando a cada instancia de X le pueden corresponder varias instancias de Z y asimismo a cada instancia de Z le pueden corresponder varias instancias de X.
</p>
<p>
<h4>Notación</h4>
 
Un modelo E/R consta de los siguientes componentes principales.
 <p>
 * Rectángulo, que representan conjuntos de entidades. 
<br>
 <img src="https://comosellama.net/wp-content/uploads/2015/05/Como-se-llaman-las-figuras-de-4-lados-rect%C3%A1ngulo.jpg"  width="150" height="100">
</p>
<br>
 * Elipses, que representan atributos. 
<br>
<br>
 <img src="https://upload.wikimedia.org/wikipedia/commons/1/15/Ellipse_black.svg"  width="150" height="100">
<br><br>
 * Rombos, que representan relaciones. 
<br>
 <img src="https://upload.wikimedia.org/wikipedia/commons/1/11/Rombo_101.svg"  width="150" height="100">
<br>
 * Líneas, que unen atributos a conjuntos de entidades y conjuntos. 
<br>
 <img src="https://upload.wikimedia.org/wikipedia/commons/7/76/Lineline.jpg"  width="150" height="100">
<br>

<h4>Ejemplo Gráfico</h4>
<img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-systems-05.svg">

Los atributos de un conjunto de entidades que son miembros de la clave primaria están subrayados.
</p>

<h2>Notación pata de gallina</h2>

<h3>Elementos sintácticos de la notación Pata de Gallina.</h3>
<p>
<h4>Notación</h4>
 
 <p>
 * Rectángulo, que representan conjuntos de entidades. 
<br>
 <img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-crows-foot-01.svg"  width="150" height="100">
</p>
<br>
 * Los atributos se representan asi. 
<br>
<br>
 <img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-crows-foot-06.svg"  width="150" height="100">
<br><br>
 * Hay varias formas de representar las relaciones que son:. 
<br>
 <img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-crows-foot-02.svg"  width="150" height="100">
<br>
<img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-crows-foot-03.svg"  width="150" height="100">
<br>
<img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-crows-foot-04.svg"  width="150" height="100">
<br>
<img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-crows-foot-05.svg"  width="150" height="100">
<br>

<h4>Ejemplo Gráfico</h4>
<img src="https://d2slcw3kip6qmk.cloudfront.net/marketing/pages/chart/seo/ERD/discovery/erd-systems-03.svg">

</p>
<h2>Diferencias entre del MER de chen con la notación pata de gallina</h2>
<p>
En lugar de utilizar la designaciones de conectividad estilo Chen 1 y M y designaciones de cardinalidad como (0.1), (0.N), (1.1) y (1:N), el modelo pata de Gallo utiliza los simbolos ilustrados en la figura de abajo (el nombre pata de gallo es un reflejo del simbolo utilizado para la conectividad M. que se parece a la pata de tres dedos de un ave). El modelo pata de gallo combina la informacion de conectividad y cardinalidad en un solo conjunto de simbolos. A diferencia de la metodologia Chen, el modelo Pata de Gallo no puede detallar cardinalidades aparte de 0.1 o N.
</p>
<img src="https://i.ibb.co/j5jPH43/image.png">