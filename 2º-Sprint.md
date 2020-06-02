# Nivel Acabado:
Nuestro grupo ha decidido realizar una aplicación que cumple con los siguientes requisitos del documento "Projecto.docx":

* Aplicación nivel 2: Hemos añadido las suficientes historias de usuario al PetClinic, hemos realizado las 20 historias de usuario.
* Nivel hasta 8 puntos: Hemos realizado un 90% de las historias de usuario junto con la implementación de las pruebas y su ejecución automática en Travis.
Realización de los requisitos de cada nivel:
Hemos separado el grupo en parejas, tal como se nos decía en la asignatura. Las parejas han quedado: Alberto y Antonio y, por otro lado, Pepe y Vicente.
* Nivel hasta 6 puntos:
  * La primera pareja se encargo de las causas, las donaciones y la entidad Adiestrador.
  * La segunda pareja realizo las citas, tanto adiestramiento como operaciones, y algunas cosas de vet.

[Historias de usuario implementadas](https://ibb.co/xHd6FBM)

[Nombre de las Personas que la ha realizado](https://ibb.co/VBCyLHk)

* Nivel hasta 8 puntos: La automatización de las pruebas las llevaron a cabo Alberto y Vicente, teniendo que añadir: 

[Comando](https://ibb.co/rfc16vH)

Debido a que nos daba error la instalación de Maven en Travis.

# Análisis Retrospectivo:
Hemos realizado los test de findAll pese a que no debíamos hacerlos ya que su implementación viene de base y son muy simples.

Tuvimos un incidente al intentar realizar una búsqueda poniendo el campo en blanco,
 tal como se hace en el test de owner, nos dice que debe redirigir a excepción, 
 cuando debería de llevarnos a la lista de citas filtradas

El test de show causa no funciona debido a que necesitamos saber el usuario conectado para ver si es un owner y así ocultar los botones de editar y borrar.

El test positivo de crear una nueva donación no funciona, porque al buscar una causa nos devuelve null.

Como nuestro grupo se compone de 4 personas, se han podido crear las parejas sin ningún problema y pensamos que ha sido bastante beneficioso, ya que, por ejemplo, la pareja formada por Pepe y Vicente han estado desarrollando todo lo relacionado con citas y si alguno tenía alguna duda, podía comentarla con el otro debido a que la implementación era bastante parecida.

* Esfuerzo dedicado en horas:
 * Alberto Cordón Arévalo: 26 horas implementación de todas las historias de usuarios que tenia asignadas, junto a sus test.
 * Antonio Corredera Lavado: 26.3 horas implementación de todas las historias de usuarios que tenia asignadas, junto a sus test.
 * Vicente López Vázquez: 20.1 horas implementación de las historias de usuarios que tenia asignadas para ese Sprint, junto a sus test.
 * José Ruiz Alba: 20.2 horas implementación de las historias de usuarios que tenia asignadas para ese Sprint, junto a sus test.

# Errores:
Todos los errores encontrados se han plasmado en otra página de la wiki llamada “Errores encontrados junto con su solución”, junto con su solución.
