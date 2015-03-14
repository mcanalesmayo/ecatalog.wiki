# Manual de uso de Git en el proyecto
## Instrucciones de instalación
- Descargar el cliente Git para Windows desde [aquí](http://git-scm.com/download/win)
- Descargar la interfaz TortoiseGit para Windows desde [aquí](https://code.google.com/p/tortoisegit/wiki/Download)

## Instrucciones para tener el proyecto sincronizado en local
- Ir a la carpeta donde queremos que esté nuestro proyecto (Escritorio por ejemplo).
- Click derecho -> Git Clone
- Dejar todo como está excepto la URL, hay que poner lo siguiente: https://github.com/MarcosCM/ecatalog.git
- Click en OK

## Instrucciones para desarrollar
### Crear nueva rama
- Antes de nada descargar todos los cambios (por si algún otro ha hecho cambios sobre la rama principal) desde remoto a local: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Pull -> OK
- Crear nueva rama sobre el master: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Create Branch. Poned de nombre de la rama algo que os identifique (vuestro nombre por ejemplo: dieste, inigo, marcos, carlos o christian). Hacer click en OK.
- Moverse a la nueva rama creada: Click derecho dentro de la carpeta de proyecto -> TortoiseGit -> Switch/Checkout. En el campo branch seleccionad la rama creada anteriormente.

### Desarrollar
Ahora que estamos en la nueva rama creada, nuestros cambios no afectarán a los de los demás, porque los demás estarán desarrollando sus módulos en sus correspondientes ramas. Es importante que cada día confirméis vuestros cambios y los subáis al servidor remoto para tener "una copia de seguridad". Subir los cambios al servidor remoto no supone confirmar los cambios de vuestra rama a la rama principal, sino subir todos los cambios que habéis hecho en vuestra rama local a la misma rama pero en remoto.
- Confirmar los cambios que se han hecho en un determinado momento: Click derecho dentro de la carpeta del proyecto -> Git Commit -> "<nombre_de_vuestra_rama>". Tened cuidado y que en este nombre de la rama no aparezca el master. Si aparece la rama master quiere decir que no os habéis movido a vuestra rama, y por lo tanto deberéis crearla (si no la habíais creado anteriormente) y moveros a ella con Switch/Checkout. No pasa nada si mientras habéis estado desarrollando estábais en la rama master, lo importante es que al hacer el Git commit estéis en vuestra rama personal. Seleccionar las opciones Set author y Set author date. También es importante que os fijéis en la tabla que aparece abajo y seleccionar todos los ficheros (si no están ya seleccionados previamente) que habéis modificado. **IMPORTANTE: Es muy recomendable que no confirméis algo cuando no compila, sólo hacerlo en caso de que os tengáis que iros y tengáis en este momento algo que no compila.**
- Subir los cambios (todos los commit que habéis hecho) al servidor remoto: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Push -> OK.

### Aplicar los cambios a la rama principal
**IMPORTANTE: Bajo ningún concepto apliquéis cambios que no compilen, ya que haréis que a los demás desarrolladores tampoco les compile. En este caso no es que sea recomendable, es que NUNCA debéis hacerlo.**
- Aplicar los cambios a la rama principal: Ir a la [sección de solicitudes de combinación de ramas con el master](https://github.com/MarcosCM/ecatalog/pulls) -> New pull request -> Seleccionar base: master y compare: <nombre_de_vuestra_rama> -> Create pull request -> Create pull request
- Moveros a la rama master: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Switch/Checkout -> Seleccionar la branch master
- Esperar a que el administrador del proyecto confirme los cambios para la rama principal. Cuando los confirme entonces descargaros los cambios de la rama principal: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Pull.
- Eliminad vuestra rama personal que ya está combinada con la principal: Click derecho dentro de la carpeta del proyecto -> TortoiseGit -> Switch/Checkout -> Click izquierdo en los tres puntitos que aparecen a la derecha del primer campo -> Click izquierdo en heads en el panel de la izquierda -> Click derecho en vuestra rama personal -> Delete branch