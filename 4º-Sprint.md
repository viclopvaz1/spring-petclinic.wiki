# Nivel Acabado:
Nuestro grupo ha decidido realizar una aplicación que cumple con los siguientes requisitos del documento Projecto.docx:
* Aplicación nivel 2: Hemos añadido las suficientes historias de usuario al PetClinic, hemos realizado las 20 historias de usuario.
* Nivel hasta 8 puntos: Se han realizado una prueba de rendimiento por cada historia de usuario, es decir, 19 en total, ya que hay una historia de usuario que se realiza a la misma vez que otra, concretamete la HU08 y la HU16. Esto es así porque la HU08 consiste en "Como veterinario quiero poder crear/editar/eliminar una causa" y la HU16 en "Como veterinario quiero poder devolver el dinero si la cantidad específica no ha llegado al objetivo para que así no haya problemas". La devolución que se especifica en la HU16 se realiza al borrar la causa de la que se quiere devolver las donaciones, haciendo imposible realizar sus pruebas de rendimiento por separado. También hemos realizado un profiling del código de 3 historias de usuario diferentes. Finalmente realizamos 5 refactorizaciones del código de la aplicación y de las pruebas que mejoran la calidad de su diseño.
* Realización de los requisitos de cada nivel:
Hemos separado el grupo en parejas, tal como se nos decía en la asignatura. Las parejas han quedado igual que en el sprint anterior. Mencionar que la función de Antonio ha estado muy relegada debido a la ausencia de su ordenador de trabajo desde el sprint anterior, es por esto que sus principales tareas han consistido en ayudar a su pareja en la medida de lo posible.
* Nivel hasta 6 puntos:
 * Cada pareja se encargó de las pruebas de rendimiento.
Alberto y Antonio: Adiestrador, Causa, Donación y Monedero.
Pepe y Vicente: Cita Adiestramiento, Cita Operación, Owner y Vet.

* Nivel hasta 8 puntos:
 * Alberto, Vicente y Pepe realizaron cada uno un profiling del código de 3 historias de usuarios.
 * Alberto, Vicente y Pepe realizaron cada uno una refactorización del código de la aplicación, y Antonio ha ayudado en lo que ha podido en la realización de estos.

[Historias de Usuario mas pruebas](https://ibb.co/31jTk0f)

Alberto = Color Rojo

Pepe = Color Morado

Vicente = Color Amarillo

# Análisis Retrospectivo:
En este sprint, debido a que no hemos tocado mucho código, no hemos tenido ningún problema remarcable. Lo único que comentar, es que Vicente tuvo un error a la hora de usar Gatling en su ordenador de sobremesa, debido a que no tenía instalado el JDK 1.8. Por último, comentar que tuvimos que adaptar el run configuration del petclinic application, porque sino no captaba nada Glowroot.

# Esfuerzo dedicado en horas:
 * Alberto Cordón Arévalo: 15 horas implementación de las pruebas de Rendimiento, Profiling y Refactorización.
 * Antonio Corredera Lavado: 10 horas ayudando a su pareja en la realización de los test y ha realizado los documentos de Rendimiento y Refactorización.
 * Vicente López Vázquez: 14.5 horas implementación de las pruebas de Rendimiento, Profiling y Refactorización.
 * José Ruiz Alba: 16 horas implementación de las pruebas de Rendimiento, Profiling y Refactorización.

# Esfuerzo dedicado en horas:
 * El error con Owner1 sigue en este sprint.