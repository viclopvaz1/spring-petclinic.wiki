# Nivel Acabado:
Nuestro grupo ha decidido realizar una aplicación que cumple con los siguientes requisitos del documento Projecto.docx:
* Aplicación nivel 2: Hemos añadido las suficientes historias de usuario al PetClinic, hemos realizado las 20 historias de usuario.
* Nivel hasta 8 puntos: Hemos realizado el 100% de las historias de usuario junto con la implementación de las pruebas de integración, E2E y UI, como también, su ejecución automática en Travis, corriendo esta vez en MySQL.
Realización de los requisitos de cada nivel:
Hemos separado el grupo en parejas, tal como se nos decía en la asignatura. Las parejas han quedado igual que en el sprint anterior.
* Nivel hasta 6 puntos:
 * Cada pareja se encargó de las pruebas UI, tanto con sus casos positivos y negativos correspondiente a su parte.
Alberto y Antonio: Adiestrador, Causa, Donación y Monedero.
Pepe y Vicente: Cita Adiestramiento, Cita Operación, Owner y Vet.

 * Todas las pruebas se ejecutan correctamente tanto en la base de datos en memoria como en MySQL.



* Nivel hasta 8 puntos:
 * Como se indica en el punto anterior con las pruebas UI, cada pareja se encargó de su parte para las pruebas E2E.

 * En esta imagen se muestran cuales historias de usuario hemos seleccionado para cubrir todos sus escenarios (Columna Pruebas UI).

[Historias Usuario](https://ibb.co/HGyrqfj)

# Análisis Retrospectivo:
Nos dimos cuenta que no se podía actualizar ningún parámetro de la entidad Vet, cosa que causó problemas en la implementación de las donaciones y el pago de las citas de operaciones. En un primer momento, Vicente añadió una query que actualizaba el monedero directamente en la base de datos. Más tarde la pareja formada por Alberto y Antonio, se percataron de que en la entidad Vet había una variable con la anotación NotEmpty cuando era de tipo Integer y debería ser NotNull. Una vez cambiado, se arregló el problema y se eliminó la query.
Debido a que las pruebas en MySQL corren todas a la vez compartiendo la base de datos, ocurrían problemas debido a que ejecutaban antes los test de crear entidades y después los de Buscar. Para solucionar esto se usó la anotación @TestMethodOrder(MethodOrderer.OrderAnnotation.class) junto con @Order(X), siendo X el número en el que queras que se ejecute. Estas anotaciones sirven para que los test se ejecuten en el orden que le pongas con @Order().

Cuando se ejecutó la aplicación con MySQL, aparecieron ciertos errores que hacía que la aplicación no funcionase.
1. No borraba ninguna cita de operación, debido a que existían varias relaciones bidireccionales. Se quitaron estas dependencias y se creó una query para buscar las citas de operaciones según los pets y se añadieron estas nuevas funciones a los test de servicio y controlador
2. No creaba ni actualizaba las causas y tampoco actualizaba los monederos de los usuarios. Esto se soluciono cambiando un “==” por un “.equals()”.
3. El ordenador de Antonio se averió y por tanto tuvo que trabajar mediante la aplicación Discord en el ordenador de Alberto.
4. Errores en la ejecución automática de las pruebas en Travis, debido a que se creaban las tablas en minúsculas y nosotros las teníamos en el data.sql algunas entidades con letras en mayúsculas, como cita_Operacion.
5. Hemos encontrado que el usuario Owner1 no funciona adecuadamente. Hay veces que no deja entrar en las partes de la aplicación donde debería. Se recomienda usar otro usuario, si este deja de funcionar.

# Esfuerzo dedicado en horas:
 * Alberto Cordón Arévalo: 20 horas implementación de todas las historias de usuarios que tenia asignadas, junto a sus pruebas de Integración, E2E y UI.
 * Antonio Corredera Lavado: 21 horas implementación de todas las historias de usuarios que tenia asignadas, junto a sus pruebas de Integración, E2E y UI.
 * Vicente López Vázquez: 26.4 horas implementación de las historias de usuarios que tenia asignadas para ese Sprint, junto a sus test.
 * José Ruiz Alba: 26.3 horas implementación de las historias de usuarios que tenia asignadas para ese Sprint, junto a sus pruebas de Integración, E2E y UI.

Errores:
Todos los errores encontrados se han plasmado en otra página de la wiki llamada “Errores encontrados junto con su solución”, junto con su solución.
