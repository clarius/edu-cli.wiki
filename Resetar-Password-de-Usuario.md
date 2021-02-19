Este comando (-rp o --resetpassword) es muy util para rapidamente asistir a un usuario que este necesitando el reseteo de su password.

Una vez verificada la veracidad del pedido de reseteo de password, se puede ejecutar el comando:

*edu.exe -rp juan.perez /password:Office123*

Esto asignara un nuevo password temporal 'Office123' (que debera ser cambiado al ingresar al sistema) al usuario juan.perez

**NOTA**: este comando requiere credenciales (usuario y password) de Admnistrador, por lo que al ejecutarlo se abrira un navegador para ingersar las mismas.