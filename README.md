1.Inicializa repo, configura usuario y haz el primer commit. 



Para crear un repositorio crearemos una carpeta con el comando “mkdir nombre de la carpeta”, nos movemos a esa carpeta con el comando “cd nombre de la carpeta” y para iniciar el repositorio ponemos el comando git init 

Seguimos poniendo el comando “git config user.name nombre”, para usar un apodo y el comando “git config user.email nombre@email.com” para tener un correo asociado al repositorio.

Y creamos un commit con el comando “git commit -m Mensaje”



2.Ciclo básico: crea/edita archivos, usa add, commit, diff, log. 



Creamos un txt con el comando “git add main.txt”, luego escribimos cualquier cosa dentro del txt con el comando “echo mensaje >main.txt”, agregamos otro commit, después editamos el txt con el mismo comando de antes  “echo mensaje >>main.txt” pero con dos >y añadimos el comando git diff para ver las diferencias que se han hecho, ponemos el comando git add main.txt otra vez para añadir la actualización y ponemos otro commit y acabamos poniendo el comando git log –oneline –graph para ver todos los commits



3.Ramas: crea una rama de feature, vuelve a main con switch. 



Primero creamos la rama main y la rama feature con el comando “git branch nombre\_de\_la\_rama”, para movernos utilizaremos el comando “git switch nombre\_de\_la\_rama”.



4.Merge con conflicto y resolución. 



Editamos el txt desde main y hacemos un commit, hacemos lo mismo con el mismo archivo desde feature, después nos movemos a main y hacemos el merge con el comando “git merge feature”, se generara un conflicto, para solucionarlo tenderemos que editar el main.txt.



5.Rebase interactivo para ordenar/combinar commits.



Para ver todos los commit utilizaremos el comando “git rebase -i HEAD~3” y para salir del editor pulsaremos esc y pondremos :q!, para salir del rebase del todo pondremos el comando “git rebase --quit”



6.Stash: guarda, cambia de rama y restaura.



Creamos un nuevo texto, lo añadimos a la rama, y guardamos temporalmente con el comando “git stash push -m mensaje”, nos cambiamos de rama y comprobamos la lista de los guardados temporalmente con el comando “git stash list” y para restaurarlos utilizamos el comando “git stash pop”.



7.Deshacer: compara revert vs reset --hard (en rama desechable).



Creamos una nueva rama desechable, nos movemos a esa rama, hacemos un commit nuevo que nos dara el ID del commit, para crear un commit nuevo y deshacer el que había utilizamos el comando “git revert <ID commit> y para borrar el historial utilizamos el comando “git reset --hard <ID commit>



8.Recuperación de un commit con reflog. 



Para ver todos los commit que hay y que hubieron utilizaremos el comando “git reflog”, y para recuperar algún commit que se eliminó utilizaremos el comando “git checkout <ID commit>.



9.Remotos: añade origin, push -u, practica pull --rebase. 



Primero lo asociamos a un repositorio de github copiamos el enlace de ese directorio de github y ponemos el comando en el cmd “git remote add origin enlace\_de\_github”, para que los cambios queden guardado en github ponemos el comando “git push -u origin nombre\_rama” y si se quiere guardar los cambios de github a git utilizaremos el comando “git pull --rebase”



10.Cherry-pick de un commit concreto y bisect para encontrar un bug.



Para aplicar los cambios de un commit de una rama a otra rama sin juntar las dos ramas utilizamos el comando “git cherry-pick <ID commit>”, para buscar bug en los commit utilizaremos el comando “git bisect start” empezara a buscar bug, si vemos un error en un commit utilizaremos el comando “git bisect bad” y si el commit que se esta analizando esta bien utilizaremos el comando “git bisect good” y para arreglar el bug utilizaremos el comando “git bisect reset”.



11\. Limpieza con clean -n y luego clean -fd (explica el riesgo en el README).



Para limpiar los archivos utilizaremos el comando “git clean -n” y para eliminarlos para siempre utilizamos el comando “git clean -fd”,los peligros que tiene este comando es que si se eliminan no se pueden recuperar de ninguna forma y tampoco hay alguna opción de confirmación, asique si le das sin querer al comando te lo va a borrar todo lo que hayas marcado.



12.Etiquetas: crea v1.0.0 y muéstrala.



Para crear una etiqueta utilizamos el comando “git tag Nombre\_de\_la\_ Etiqueta” y para saber en qué etiqueta estamos utilizamos el comando “git tag”.



