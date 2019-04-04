## Los pasos a seguir para crear son:

1. Primeramente se debe registrar en la plataforma GitHub

![imagen demo](https://github.com/vysery98/cfp-aa19/raw/master/Git-Logo.png)

2. En caso de no tener instalado el software **Git**, se lo puede instalar descargándolo desde el siguiente link: [link de descarga Windows/Mac](https://git-scm.com)

3. Una vez registrado e instalado el software se debe de crear un repositorio que será de utilidad para organizar nuestro proyecto en la siguiente ventana:

![](https://github.com/vysery98/cfp-aa19/blob/master/imagenes/repositorio.png)

En donde definimos un nombre para el repositorio y una pequeña descripción del mismo.

4. Creamos una carpeta en _Documentos_ en nuestro computador para asociarla con nuestra cuenta de GitHub

5. Click derecho sobre la carpeta creada y la abrimos con **GitBash** para abrir la consola

6. Se deberá de usar los siguientes códigos en la consola para poder vincular la máquina con nuestra cuenta de GitHub:

`git config --global user.name "John Doe"`

`git config --global user.email johndoe@example.com`

**Cambiar _"John Doe"_ por nuestro nombre de usuario y _johndoe@example.com_ por el correo electrónico con el que se registró nuestro usuario**

7. Obtener el link del proyecto en la siguiente ventana: 

![](https://github.com/vysery98/cfp-aa19/blob/master/imagenes/clonacion.png)

8. Clonar nuestro proyecto en el computador usando el siguiente código:

`git clone [Link que obtuvimos previamente de la ventana de clonación]`

En caso de que se necesite agregar algún archivo se debe digitar:

`git add [Nombre del archivo]`

Si se necesita agregar todos los archivos se deberá digitar:

`git add -A`

10. Verificamos el Estado del proyecto en la consola digitando lo siguiente:

`git status`

11. Digitar el siguiente comando:

`git commit -m "mensaje..."`

12. Finalizamos y guardamos todos los cambios realizados usando el siguiente código en la consola de GitBash:

`git push`