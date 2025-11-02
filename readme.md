git init
instala los archivos necesarios para usar git en un entorno local
![alt text](image.png)

git clone <url>
usando un link de un repositorio de git hub podemos clonarlo de forma local


git add <archivo>
agregamos un nuevo archivo particular a los que se le hara commit

git add .: se añaden todos los archivos no añadidos a el commit
![alt text](image-2.png)

git commit -m "mensaje"
Guarda los cambios nuevos con un mensaje en el que se indicara que cambios se realizaron como "correccion bug inventarios"
![alt text](image-3.png)

git status
Muestra el estado de los archivos como modificados, no rastreado este hace referencia a los que no se incluyen en git
![alt text](image-1.png)

git push
Envía commits a el git 

git push origin main: el origin main es un indicador de a que rama enviaremos los archivos

git pull
se utiliza para traer cambios del git a en entorno local por ejemplo hago ajustes en mi pc para desarrollo y le hago pull en el servidor de ubuntu para correr

git fetch
Descarga cambios del remoto, pero no los fusiona automáticamente

git branch
genera una lista todas las ramas locales

git branch <nombre>
Crea una nueva rama

git merge <rama>
Fusiona una rama con la rama actual.

git log
muestra el historial de commits

git diff
con este podemos ver las diferencias entre archivos modificados y las versiones anteriores

git restore <archivo>
Descarta cambios en un archivo que aun no se ha guardado

git config --global user.email "tu@email.com"
git config --global user.name "Tu Nombre"
con estos nos podemos conectar a nuestro github
