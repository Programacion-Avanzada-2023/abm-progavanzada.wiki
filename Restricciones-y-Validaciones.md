## Validaciones de Input
Cada vista y controlador hace todo tipo de validaciones antes de ir hacia la entidad para mutar dentro de la base de datos. El flujo de validacion es algo asi:
1. Usuario ingresa un dato no validable por componente
2. Vista valida cada cambio en el componente contra las reglas de dicho campo
3. Vista valida sin problemas todos los campos, habilita boton de inserción
4. El botón de inserción es pulsado
5. Controlador parsea la información y (tampoco) encuentra problemas en los campos
6. Controlador llama a la entidad e inserta en la base de datos

Esta validación **no ocurre** con campos de `JComboBox`, ya que son dinámicamente rellenados por nosotros programáticamente. De la misma forma que los `JComboBox` de input son validados, lo mismo pasa con los campos editables de la tabla.