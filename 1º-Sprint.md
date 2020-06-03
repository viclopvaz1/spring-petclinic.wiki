# Descripción.
## La aplicación tendrá como fin ser una aplicación completa para una tienda veterinaria, en la cual se podrá, aparte de las acciones normales dentro de una aplicación de este tipo, realizar donaciones y clases de adiestramiento.
# Las Entidades involucradas en la aplicación web.
* Adiestrador = Nombre, Apellidos, Teléfono, Animal y Estrellas.
* Cita = NombreMascotas (Id), NombreEspecialista (Id), TipoMascota, Fecha, Duración y Precio.
 * CitaOperaciones = TipoOperación y CantidadPersonal.
 * CitaAdiestramiento = TipoAdiestramiento.
* Donaciones = FechaInicio, FechaFin, Causa, Objetivo, Donación y DineroRecaudado.
* Donación = Cantidad, Usuario.
* Veterinarios = Nombre, Apellidos, Especialidad y Estrellas.
* Monedero = Cantidad.

# Historias de usuario y casos positivos y negativos.
## Usaremos diferentes tipos de colores para las clases involucradas, para así diferenciarlas mejor.
1. Como dueño que tiene una mascota a la que quiere adiestrar quiero poder pedir una cita de adiestramiento para poder adiestrar a mi mascota.
 * Caso Positivo: Al darle al botón de crear cita, te muestra un formulario con todos los datos.
 * Caso Negativo: Si se produce algún error al intentar llegar al formulario, se redirige a la página de error o si se produce algún error metiendo los datos en el formulario que te lo muestre.
2. Como veterinario que tiene que realizar una operación quiero poder pedir una cita de operaciones para operar a un animal.
 * Caso Positivo: Al darle al botón de crear cita, te muestra un formulario con todos los datos.
 * Caso Negativo: Si se produce algún error al intentar llegar al formulario, se redirige a la página de error o si se produce algún error metiendo los datos en el formulario que te lo muestre.
3. Como usuario que tiene dinero en su monedero quiero poder realizar una donación para donar.
 * Caso positivo: Al pulsar el botón donación, se muestre un formulario con todos los datos relativos a la donación.
 * Caso negativo: Si se produce algún error al intentar llegar al formulario, se redirige la página de error o si se produce algún error introduciendo los datos en el formulario lo muestre, como por ejemplo la falta de dinero en el monedero virtual.
4. Como dueño que necesita buscar un adiestrador quiero listar los adiestradores para poder buscar mejor.
 * Caso positivo: Al pulsar el botón “adiestradores”, se muestra un listado con los adiestradores.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
5. Como dueño que tiene exigencias para buscar un adiestrador quiero listar los mejores adiestradores para seleccionarlos mejor.
 * Caso positivo: Al pulsar el botón “mejores adiestradores”, se muestra un listado con los mejores adiestradores.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
6. Como veterinario quiero añadir/editar/eliminar una cita.
 * Caso positivo: Al pulsar el botón añadir, editar o eliminar una cita, se muestra de manera correcta los resultados obtenidos, ya sea añadir, editar o eliminar.
 * Caso negativo: Si se produce algún error en alguno de los casos, se redirigirá a una página de error, si el error es en el formulario, se le mostrará al usuario.
7. Como adiestrador quiero aceptar/rechazar una cita.
 * Caso Positivo: En el menú de adiestrado, hay un botón con citas de adiestramiento a la espera de ser revisadas.
 * Caso Negativo: Redirige a la página de error.
8. Como veterinario quiero poder crear/editar/eliminar una donación.
 * Caso positivo: Al pulsar el botón añadir, editar o eliminar una donación, se muestra de manera correcta los resultados obtenidos, ya sea añadir, editar o eliminar.
 * Caso negativo: Si se produce algún error en alguno de los casos, se redirigirá a una página de error, si el error es en el formulario, se le mostrará al usuario.
9. Como veterinario que tiene citas quiero poder listar mis citas para poder trabajar mejor.
 * Caso positivo: Como veterinario al pulsar el botón de listar, se muestra un listado con las citas pendientes.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
10. Como adiestrador que tiene citas quiero poder listar las citas para poder trabajar mejor.
 * Caso positivo: Como adiestrador al pulsar el botón de listar, se muestra un listado con las citas pendientes.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
11. Como usuario que necesita ver las donaciones quiero poder listar las donaciones para poder examinarlas mejor.
 * Caso positivo: Como usuario del sistema al pulsar el botón de listar, se muestra un listado con todas las donaciones.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
12. Como usuario que ha donado quiero poder listar las donaciones en las que he donado para poder examinarlas mejor.
 * Caso positivo: Como usuario del sistema al pulsar el botón de listar, se muestra un listado con las donaciones en las que he participado.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
13. Como dueño que tiene una mascota de un tipo quiero poder listar por tipo de mascota en adiestramiento para poder examinarlas mejor.
 * Caso positivo: Como dueño al pulsar el botón de listar, se muestra un listado con los adiestramientos agrupados por el tipo de mascota en concreto.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
14. Como veterinario que tiene operaciones quiero poder listar por tipo de operación para poder trabajar mejor.
 * Caso positivo: Como veterinario al pulsar el botón de listar, se muestra un listado con las citas de operación.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
15. Como usuario quiero poder añadir/eliminar fondos a mi monedero para poder donar.
 * Caso positivo: Al pulsar el botón añadir o eliminar fondos, se muestra de manera correcta los resultados obtenidos, ya sea añadir o eliminar.
 * Caso negativo: Si se produce algún error en alguno de los casos, se redirigirá a una página de error, si el error es en el formulario, se le mostrará al usuario.
16. Como veterinario que sabe que ha terminado una causa quiero poder devolver el dinero si la cantidad especifica no ha llegado al objetivo para que así no haya problemas con el dinero sobrante.
 * Caso Positivo:  Tener una opción en las listas de donaciones, donde pueda darle a devolver el dinero al monedero del usuario.
 * Caso Negativo: Al darle a la opción redirija a una página de error.
17. Como usuario que tiene intención de usar el monedero quiero poder usar el monedero dentro de la aplicación para poder realizar donaciones y pagar las citas.
 * Caso positivo: Como usuario del sistema al realizar un pago o donación quiero poder seleccionar el método de pago mediante el monedero, realizando la transacción exitosamente.
 * Caso negativo: Si se produce algún error al intentar seleccionar ese método de pago o al realizar la transacción, se redirige a una página de error.
18. Como dueño que tiene una mascota con adiestramiento ya realizado quiero poder listar las sesiones de adiestramiento que ha tenido mi mascota, para llevar una referencia.
 * Caso positivo: Como dueño al pulsar el botón de listar, se muestra un listado con las citas de adiestramientos que ha realizado mi mascota.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
19. Como dueño quiero que tiene una/s mascota/s con una/s operacion/es realizada/s poder listas las operaciones de mi mascota, para así llevar un control.
 * Caso positivo: Como dueño al pulsar el botón de listar, se muestra un listado con las citas de operaciones que ha tenido mi mascota.
 * Caso negativo: Si se produce algún error al intentar acceder al listado, se redirige a una página de error.
20. Como usuario que tiene una idea para una causa quiero que se pueda sugerir donaciones para diferentes causas.
 * Caso Positivo: En el menú de las donaciones, tener un botón donde le lleve a un formulario
 * Caso Negativo: Redirige a la página de error.
# Planificación de las historias de usuario para los sprints siguientes y una asignación de historias por parejas 
## En esta hoja de cálculo se encuentra ya actualizada con lo del último sprint, por si se quiere ver cambios en las historias de usuario.
[Planificación](https://docs.google.com/spreadsheets/d/1unsKyZ-cSG_xzmKYixn_584dKffn39k3ErJEl4ZXE5I/edit?usp=sharing)

# Esfuerzo dedicado en horas:
 * Alberto Cordón Arévalo: 15.4 horas implementación entidades relacionadas con la ayuda de su pareja.
 * Antonio Corredera Lavado: 16 horas implementación entidades relacionadas con la ayuda de su pareja.
 * Vicente López Vázquez: 15.8 horas implementación entidades relacionadas con la ayuda de su pareja.
 * José Ruiz Alba: 15 horas implementación entidades relacionadas con la ayuda de su pareja.