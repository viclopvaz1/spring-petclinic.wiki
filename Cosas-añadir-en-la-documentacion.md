Debido a un error en la implementación del pago de citas operaciones, junto con fallos anteriores encontrados con la donación o la devolución del dinero de una causa, todos estos errores encontrados con la entidad Vet.

Se llego a la conclusión de realizar cualquier actualización de la Vet con una query, consiguiendo arreglar todos los errores anteriores.

Días más tarde, el grupo Doble A, encontró el error que ocasionaba todo esto. Este se encontraba en el atributo "estrellas" que tenía una restricción @NotEmpty, cosa que se cambió por @NotNull, arreglando así todos los errores.