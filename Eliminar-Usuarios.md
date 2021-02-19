

### Eliminar Usuarios (alumnos, docentes, etc)

Con este comando (-du o --deleteusers) se eliminar del sistema a uno o mas usuarios.

Ejemplos:

**Eliminar del sistema un docente en particular que ha renunciado**

*edu.exe -du juan.perez*

**Eliminar del sistema todos los estudiantes que se dieron de baja para el proximo ciclo**

*edu.exe -du /file:bajas.txt*

bajas.txt debe ser un archivo de texto donde cada linea es una direccion de email de un usuario a eliminar (no es necesario incluir el nombre del dominio si el mismo es el especificado por defecto en la configuracion).

ATENCION: La eliminacion de usuarios es una accion irreversible, es importante verificar bien los datos antes de ejecutar este comando.
