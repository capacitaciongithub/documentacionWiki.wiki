### ¿Cómo bloquear una columna de una grilla FpSpread para evitar su edición por parte del usuario?

Para poder bloquear alguna columna de una grilla FpSpread, se logra con la siguiente instrucción: 

`nombreGrilla.Columns(índice).Locked = TRUE`

Donde:

|Parámetro|Definición|
|-----|-----|
|nombreGrilla|id de la grilla que desea bloquear|
|índice|el índice el cual desea bloquea|

### ¿Cómo puedo a través de código SQL obtener la descripción de un campo de una tabla?

Para obtener la descripción de un campo de una tabla en especifico, se debe de seguir el siguiente código SQL:

`SELECT objname, value`

`FROM fn_listextendedproperty (NULL, 'schema', 'dbo', 'table', ‘tabla_a_buscar', 'column', ‘nombre_columna’);`

Donde:

|Parámetro|Descripción|
|-----|-----|
|objname|Es el parámetro que devuelve el nombre del campo|
|value|Es el parámetro que devuelve la descripción del campo|
|dbo|Esquema que tiene la tabla a buscar|
|tabla_a_buscar|Tabla en la cual se hará la consulta de sus campos.|
|nombre_columna|Nombre de la columna para obtener su descripción|

Importante:

A “nombre_columna” podemos establecer el valor default, con esto devuelve todos las columnas de la tabla.