1. Error 403 al realizar cualquier acción.
Solución: Mirar el archivo _______ y poner que el usuario que sea tiene acceso

2. Error al poner  <c:choose>
                	<button class="btn btn-default" type="submit">Add Money</button>
                   </c:choose>
Solución: Dentro de un <c:choose> no puedes poner un button
3. Error StackOverFlow, mirar si se esta llamando una funcion de forma recursiva con el this

4. Cuando vas a crear una entidad en el test y esa entidad es LocalDate, LocalTime o ese tipo, debes poner siempre
el LocalDate, LocalTime, etc .parse junto DateTimeFormatter.ofPattern para el crear y el actualizar

5. En las pruebas de Editar y Mostrar, al usar Matchers.hasProperty, siempre poner en el Matchers.is el tipo que es, si es
double, se pone el valor en double. Si es un Local lo que sea, igual que en punto 4.

6. Error en el test. No encuentra el modelo, y aparentemente, el test está bien. Debes mirar si en el constructor del controller estan puesto todos los servicios(final OwnerService ownerService) y llamados dentro (this.ownerService)

7. Fallo tonto, no poner en los By.linkTest el nombre en mayúsculas 

7. Con las pruebas de UI. Debes poner que te lleve de nuevo a localhost:8080 si necesitas que te redireccione.

8. String a = collection.stream().filter(x -> x.getUsername() == username).map(x -> x.getAuthority()).findFirst().orElse(null); Error en esta línea de codigo que usabamos para coger el authorithy del usuario conectado, se tiene que cambiar el "==" por un ".equals()" para que funcione con la aplicacion con MySQL

9. El usuario Owner1 suele tener bugs, probar con otros owners

10. Error en travis con MySQL debido a que no encontraba algunas tablas, solucionado cambiando en el data.sql , las tablas con los nombres en mayusculas a minusculas