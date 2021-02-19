El comando -at o --archiveteam permite tanto archivar como des-archivar un equipo.

Archivar un equipo:

**edu.exe -at musica-6toA /value:true**

Des-archivar un equipo:

**edu.exe -at teatro-2doA /value:false**

Tambien es posible especificar una lista de equipos a archivar:

**edu.exe -at /file:equipos.txt /value:true**

Por ejemplo, se podrian obtener todos los equipos del curso 2020 del nivel Primaria y archivar cuando finalice el cliclo lectivo:

**edu.exe -lg /level:primaria /type:clase /raw > equipos2020.txt**

y luego:

**edu.exe -at /file:equipos2020.txt /value:true**
