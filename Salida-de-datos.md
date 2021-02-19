
### Amigable (por defecto)
La mayoria de los comandos que producen una salida de datos lo hacen por defecto en una formato "amigable" que esta pensando para ser leido desde la linea de comandos por un operador. Este tipo de salida se obtiene por defecto y no es necesario agregar ningun modificador.

**edu.exe -lu /type:estudiante /grade:6to /level:primaria**

### Cruda o Limpia (/raw)
Utilizando el modificador **/raw** vamos a obtener una salida que no contiene ningun tipo de informacion extra de logging ni de ningun otro tipo, mas alla de la minima necesaria, y que esta lista para ser utilizada como entrada de otros comandos.
Por ejemplo en el caso de listar usuarios o grupos, la salida sera solamente el email respectivo de cada uno, que es el tipo de dato que se utiliza como entrada de otros comandos.

**edu.exe -lu /type:estudiante /grade:6to /level:primaria /raw**

### Excel (/excel)
Utilizando el modificador **/excel** la salida consistira en un archivo Excel con extension .xlsx conteniendo tantos datos como el creador del comando haya considerado util incluir. Este caso de uso esta pensando para brindar a docentes y personal administrativo listados actualizados con la ultima informacion de sistema, y que ellos puedan eventualmente anotar con mas datos que luego vayan a ser procesador por el sistema. Esto sirve para darle mas uniformidad a como se comparten los datos, y evitar que cada participante envie un archivo de excel (u otro tipo) con su propio formato, etc.

**edu.exe -lu /type:estudiante /grade:6to /level:primaria /excel**
