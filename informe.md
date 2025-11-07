# Informe Git-Github

# Instalación de Git

Para instalar el git en windows debe ejecutar el siguiente comando desde la terminal: **winget install --id Git.Git -e --source winget** te va a salir lo siguiente si ya lo tienes instalado
![alt text](image.png) al momento que le salga una ventanilla que dice ejecutar git como administrador debes darle clic en la opcion **si**
Luego espera ah que la instalacion sea correctamente.

Para saber si ya tenemos git instalado ejecutamos el siguiente comando: **git**
![alt text](image-1.png) te sale como una guia de como usar git en pocas palabras es una ayuda.

Para mirar la version de git que tenemos en nuestro dispositivo debemos ejecutar el comando **git --version**

Te saldra este mensaje: **PS C:\Users\jhuan> git --version ---- comando ejecutado
git version 2.51.0.windows.2** --- respuesta obtenida

## Crear una carpeta

**mkdir "git"** --- lo que va en las comillas es el nombre de la carpeta que le pones.
![alt text](image-2.png)

Para entrar a esta carpeta ponemos el comando: **cd git** 
![alt text](image-3.png)

## Configuración de git
1. Creamos un nombre para el usuario con el siguiente comando: **git config --global user.name "brayan"**
2. Creamos un email para nuestro usuario: **git config --global user.email "bspc1507@gmail.com"**


Para ver lo siguiente debes seguir los siguiente pasos:
-  Ve a tu disco local C
![alt text](image-4.png)
-  Entra en la carpeta llamada Usuarios
![alt text](image-5.png)
-  Escoge su usuario en mi caso es **jhuan**
- Ya estando dentro de la carpeta de tu usuario, te va a salir un archivo llamado .gitconfig, darle click y te enviara a visual studio code
Debe salir lo siguiente.
![alt text](image-6.png)


## Para crear Ficheros desde la terminal se ejecuta el siguiente comando
 ni hellogit.cs
 el ni es para crear el fichero, el hellogit.py es elnombre de nuestro fichero que lo pusimos en c#.

 ![alt text](image-8.png)

ahora nos vamos a la carpeta en la cual lo creamos
![alt text](image-9.png)


## Para inicializar el  contexto de un control de versiones de git
Ejecutamos el siguiente comando: **git init**
![alt text](image-10.png)

Luego nos vamos a nuestra carpeta y veremos algo asi.
![alt text](image-11.png)
Esa carpeta que se visualiza allí, la llamaada **.git** esto nos indica  que este directorio ya trabaja con un control de versiones.

## Ramas en git
Para renombrar una rama se ejecuta el siguiente comando: **git branch -m main** 
Para saber en que rama estamos ejecutamos el siguiente comando: **git branch --show-current**
![alt text](image-12.png)
Te debe de salir el nombre que le pusiste a tu ramaa, en mi caso la nombre main
****
Para ver el estado de git se ejecuta el siguiente comando: **git status**
te saldra asi.
![alt text](image-13.png)
****

## Git ADD y Commit
Para añadir nuestro fichero al main, ejecutamos el siguiente comando: **git add hellogit.cs**
Luego miramos el estado de nuestro git: **git status**
y este es el resultado al ejecutar ambos comandos por separado
![alt text](image-14.png)

Como podemos observas hay un mensaje que dice **No commits yet**
esto quiere decir que no hay fotografias.
Entonces para añadir una fotografia ejecutamos el siguiente comando: **git commit**
al ejecutarlo te sale lo siguiente:
![alt text](image-15.png) seguido de este nos envia a un archivo en visual studio code.
![alt text](image-16.png)
Se recomienda poner un comentario, como el que puse en la primera linea.
Luego cerramos ese archivo y volvemos a la terminal, en la cual nos aparece lo siguiente: ![alt text](image-17.png)

o la manera mas facil es ejecutando el siguiente comando: **git commit -m "mi primer commit"** asi se evita lo anterior.

Ya ahora si volvemos a ejecutar el **git status** podemos evidenciar que ya no aparece el No commit, ![alt text](image-18.png)

## Como se sabe que la fotografia se creo correctamente?
Para saberlo debemos ejecutar el siguiente comando: **git log**
![alt text](image-19.png)
Ya con eso nos indica que si se creó.


Si modificamos nuestros fichero, vemos en el estado del git aparecera lo siguiente:
![alt text](image-20.png)
sale que se modificó un fichero

si queremos volver al fichero sin modificacion hacemos lo siguiente.
- Ejecutamos el **git checkout hellogit.cs** le ponemos el nombre de nuestro fichero.
![alt text](image-21.png)
Ya con esto, volvemos a mirar nuestro archivo y observamos que se quitó la modificacion, es como retroceder el tiempo.

Si queremos volver para atras ejecutamos el siguiente comando: **git reset**

****
Para ver el historial de commits de mi reporitorio ejecutamos el: **git log --graph**
![alt text](image-22.png)
El siguiente comando es la misma funcion del anterior, pero lo muestra de manera diferente.
![alt text](image-23.png)

El siguiente es lo mismo pero una version mas resumida: **log --graph --decorate --all --oneline**
![alt text](image-24.png)

## Ahora seguimos con los Alias
Este comando nos sirve como un atajo de lago que queremos en especifico
**git config --global alias.uno "log --graph --decorate --all --oneline"**
por ejemplo en este, le pusimos el alias **uno** y que al momento de ejecutar este comando, nos aparezca los ficheros que tenemos **log --graph --decorate --all --oneline**
Y si vamos a nuestro fichero y lo abrimos, podemos observar que aparece un apartado de Alias
 ![alt text](image-25.png)
Y pues luego ejecutamos el **git uno** el uno es el alias que pusimos.
![alt text](image-26.png)
Cabe aclarar de lo que se pone dentro de la comillas, es cualquier comando que quieras hacer, esto se hace con el fin de no escribir todo el comando si no llamarlo por medio del alias.

## Ignorar ficheros.
Creamos un archivo llamado **.gitignore** en el cual se van a meter los ficheros que se van a ignorar.
Para crear el archivo debemos ejecutar el siguiente comando: **ni .gitignore**
ahora vamos a nuestra carpeta y lo veremos.
![alt text](image-28.png)
![alt text](image-27.png)
Si tenemos algun fichero para ignorar hacemos lo siguiente:
- Entramos a nuestro git ignore, y escribimos lo siguiente:
Ejemplo:
**/.DS_Store esto es lo que debemos escribir. El DS_Store es el nombre del fichero que queremos ignorar, ya cada quien pone el nombre coherente del fichero. 
![alt text](image-29.png)
- Luego de hacer eso, miramos el estado de nuestro git: **git status**
![alt text](image-30.png)
- Luego hacemos el procedimiento de agregarlo con el comando de **git add .gitignore**
- Despues le añadimos una fotografia **git commit -m "mi primer git ignore"**
![alt text](image-31.png)

Si volvemos a ejecutar el **git status**
te debe salir este mensaje **On branch main
nothing to commit, working tree clean**


****
Esta es otra forma de ver que modificamos en nuestro fichero: **git diff**
![alt text](image-32.png)
La linea de color rojo es la que modificamos y la verde es la modificación aplicada basicamente es eso.
****
Con el siguiente comando vas a ver el historial de iteraciones que has hecho hasta el momento: **git reflog**

![alt text](image-33.png)

****
Seguimos con el siguiente comando que es como para ponerle nombre a puntos significativos: **git tag clase_1** al ejecutar este comando no te va a dar respuesta a nada pero si ejecutas el **git log** puedes ver lo siguiente:
![alt text](image-34.png)

Para ver el listado de tags que tenemos creados se visualiza con el siguiente comando **git tag**
![alt text](image-35.png)

para movilizarse a un tags especificio ejecutas el siguiente comando **git checkout tags/clase_1**
Antes:
![alt text](image-36.png)
despues de movernos a un tags especifico:
![alt text](image-37.png)
El HEAD pasa a donde tiene el tag.
****
El siguiente comando funciona para crear nuevas ramas **git branch login** no da resultado.
pero si ejecutas el **git log** te va a salir de esta manera:
![alt text](image-38.png)

para entrar a la rama que acabas de crear ejecutas el siguiente comando: **git switch login**
![alt text](image-39.png)
como podemos observar ya estamos sobre nuestra rama login

****
Para combinar cambios de rama, utilizamos el siguiente comando **git merge main** te va a enviar a lo siguiente:
![alt text](image-41.png)
Solo debes cerrar el archivo y voklver a su terminal.
Para ver que se ejecuto correctamente, ejecutas **git log** y veras lo siguiente 
![alt text](image-42.png)

****
### Conflictos
Para hacer algun conflito debes hacer los siguientes pasos:
1. En la rama login vas al fichero que quieras y le cambias el mensajes.
2. Luego guardas los cambios y le agregas commits
3. Cmbias a la rama de main y haces lo mismo que hiciste en el paso 1, pero debe ser en el mismo fichero.
4. Haces el paso 2, y luego el comando **git merge main**
![alt text](image-43.png)
Asi tal cual, luego vas al fichero que hiciste los cambios en las dos ramas y te va a salir asi:
![alt text](image-44.png)
Que nos indica que hay conflictos.
alli debemos escoger alguno de esos mensajes, asi como se ve en la siguiente imagen.
![alt text](image-45.png)
Luego ejecutamos el comando **git add .** para guardar los cambios, y luego le agregamos un commit 
![alt text](image-46.png)

****
El siguiente comando sirve para eliminar ramas, debe especificar la rama que quieres eliminar. **git branch -d login** en este caso quiero eliminar la ramma login.


****
Ahora seguimos para subir un proyecto o archivo al gitHub
1. Creamos un repositorio en GitHub
2. Luego creamos una rama **git branch -M main**
![alt text](image-47.png)
3. Le agregamos una foto con el siguiente comando **git commit -M "comandos git"**
![alt text](image-48.png)
4. Guardamos nuestros archivos con el siguiente comando **git add .**
5. Le agregamos el link del repositorio  donde vamos a subir los archivos **git remote add origin https://github.com/BrayanCABRERA123/ComandoGit.git**
6. Por utlimo lo subimos al repositorio con el siguiente comando: **git push -u origin main**
