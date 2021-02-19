

### Listado de usuarios (alumnos, docentes, etc)

Con este comando (-lu o --listusers) se pueden obtener un listado de los usuarios del sistema, filtrado por distintas variables.

Ejemplos:

**Todos los alumnos de 4to grado de nivel secundaria**

*edu.exe -lu /type:estudiante /level:secundaria /grade:4to*

**Todos los alumnos de 6to grado, division A de nivel primaria**

*edu.exe -lu /type:estudiante /level:primaria /grade:6to /division:A*

**Todos los alumnos del Jardin (nivel inicial)**

*edu.exe -lu /type:estudiante /level:inicial*

Puede ser muy util utilizar la salida de este comando como entrada de otro, que por ejemplo, agregue alumnos a una clase. Para eso hay que usar el modificador **/raw** en los comandos de arriba, para que no se incluya nada extra "amigable" como parte de la salida y solo se utilice el formato que puede ser reconocido como entrada por otros comandos. Por ejemplo:

Generar el listado de todas las divisiones del grado 6to de nivel Primaria:

*edu.exe -lu /type:estudiante /level:primaria /grade:6to /raw > alumnos-6to.txt*

y luego agregar esos alumnos a un grupo llamado "todosexto":

*edu.exe -atg /file:alumnos-6to.txt /g:todosexto*
