# Práctica 1: Entorno de desarrollo bajo Linux #

## Objetivos de la práctica

  * Familiarizarse con el sistema operativo **Linux**, aprendiendo los comandos básicos necesarios para navegar por el sistema de archivos y ejecutar programas.
  
  * Conocer y comenzar a utilizar el entorno de desarrollo que se empleará a lo largo de las 5 prácticas:

    * **Git**, como herramienta de control de versiones. Se utiliza BitBucket.

    * **CMake**, para la generación y configuración del entorno de compilación. Se utiliza el fichero CMakeLists.txt.

    * **Make**, para la compilación del código. Se genera el fichero Makefile.

## El juego del tenis

En esta práctica se proporciona un código en **C++** de una aplicación gráfica que utiliza las bibliotecas **OpenGL** y **GLUT**. La aplicación consiste en un **juego de tenis** en modo local para dos jugadores que comparten el mismo teclado y pantalla.  

  * La raqueta de la derecha se controla con las teclas: **o** y **l** (arriba y abajo).  
  * La raqueta de la izquierda se controla con las teclas: **w** y **s** (arriba y abajo).  

![tenis_p1.png](images/tenis_p1.png)

## Introducción a Linux

Antes de comenzar con el desarrollo, es necesario familiarizarse con algunas acciones básicas que se utilizarán en todas las prácticas:

- **Navegación por el sistema de archivos**: `ls`, `cd`, `pwd`.
- **Gestión de ficheros y directorios**: `mkdir`, `cp`, `mv`, `rm`.
- **Comandos de ayuda**: `man`, `help`.  
- **Edición de ficheros**: `nano`, `gedit` (opcionales: `vi`, `emacs`). 
- **Compilación y depuración**: `gcc`, `g++`, `make`, `cmake`, `strace`. 

## Herramientas de desarrollo: CMake, Make y Git (Bitbucket) ##

El primer paso es hacer un **Fork** del repositorio creado para las prácticas de la asignatura. Un *Fork* es una copia de un repositorio que permite trabajar de manera independiente sin afectar al proyecto original.

Para ello:

1. Accede al repositorio original: [https://github.com/raquelcedazo/sistemas-informaticos-industriales/](https://github.com/raquelcedazo/sistemas-informaticos-industriales/).  
2. En la interfaz web (menú con el icono `...`), selecciona la opción **Fork**.  
3. Completa el formulario (es necesario autenticarse en Bitbucket):  
   - El nombre del nuevo repositorio debe ser: `sii-DDDDD`  
     (donde `DDDDD` es el número de matrícula).  
   - El nivel de acceso debe ser **público**.  
4. Pulsa en **Fork repository**.

### Clonar el repositorio en local

Una vez hecho el Fork, se debe crear una copia en el directorio de trabajo local.  
Supongamos que el directorio de trabajo es `matricula/`.  

Para ello se clona el repositorio creado. Se ejecuta:

```
$ git clone https://USUARIO_ACTUAL@bitbucket.org:USUARIO_PROPIETARIO/sii-DDDDD.git
```
o bien
```
$ git clone https://USUARIO_ACTUAL@bitbucket.org/USUARIO_PROPIETARIO/sii-DDDDD.git
```

Nota:

* USUARIO_ACTUAL es tu usuario de Bitbucket.

* USUARIO_PROPIETARIO es el dueño del repositorio.
En las prácticas, normalmente coinciden ambos.
Según la versión de Github, el delimitador puede ser : o /.

#### Compilar con CMake y Make

El repositorio contiene un fichero básico CMakeLists.txt, que define las reglas de compilación.
Para generar el ejecutable:

Sitúate en la carpeta del código fuente:


```bash

matricula/workspace/src

```


Crea un directorio de compilación y accede a él:


```bash

$ mkdir ../build
$ cd ../build
```


Ejecuta CMake:


```bash

$ cmake ..
```


Esto genera los ficheros Makefile.

Compila con:


```bash

$ make
```

El ejecutable se generará en el directorio build.

## TRABAJO DEL ESTUDIANTE: Fichero README y movimiento de los objetos ##

### 1. Crear el fichero README.md
Cada persona debe añadir al repositorio un fichero **README.md** con una breve descripción del proyecto.  
Este fichero será la carta de presentación del repositorio.

### 2. Modificación del código: movimiento de objetos

Además de trabajar con Git, en esta práctica es necesario modificar el código proporcionado para:

* Dar movimiento a las raquetas.

* Dar movimiento a la esfera.

Con ello se consigue que el juego empiece a ser interactivo y deje de estar estático.

### 3. Crear el fichero .gitignore

Se debe añadir un fichero **.gitignore** en la raíz del repositorio para evitar subir archivos generados automáticamente. Como mínimo debe contener:  workspace/build/

### 4. Control de versiones con Git

En esta práctica se utilizan algunos de los comandos básicos de Git, que se necesitarán en todas las prácticas posteriores. La ayuda online se obtiene con:


```bash
$ git help

```
 
Los más importantes que deben usarse ahora son:

Consultar el estado y el historial:

```bash

$ git status
$ git log
```


Añadir cambios al área de preparación:


```bash

$ git add fichero1 fichero2 directorio1
```


Confirmar los cambios con un mensaje:


```bash

$ git commit -m "Mensaje del commit"
```


Subir los cambios al repositorio remoto (**Muy importante**: lee la aclaración sobre el acceso remoto en Bitbucket en el siguiente apartado):


```bash

$ git push
```


Actualizar el repositorio local con los últimos cambios:


```bash

$ git pull
```

Crear etiquetas para marcar versiones:


```bash

$ git tag -a v1.1 -m "Curso 2025/26 Mensaje versión 1.1"
$ git push origin v1.1
```

Nota: Al finalizar esta práctica, debe subirse al repositorio remoto y crearse una etiqueta con el mensaje "Fin de la práctica 1" para marcar el hito alcanzado.

### Aclaración sobre el acceso remoto en Bitbucket

Si al intentar realizar un `git push` o cualquier operación remota aparece un problema de autenticación, es necesario generar un **API Token** en la cuenta de Bitbucket. Este sistema proporciona un método más seguro de acceso.

Para crear el token:

1. Accede a **Personal Bitbucket settings → App passwords → [Go To API Tokens](https://id.atlassian.com/manage-profile/security/api-tokens) → Create API token with scopes**.  
2. Indica un nombre descriptivo (por ejemplo: `SII-Practicas`) y selecciona los **scopes** necesarios:

   - `Repositories: Read`: read:repository:bitbucket
   - `Repositories: Write`: write:repository:bitbucket

3. Copia el token generado a un archivo (sólo se muestra una vez).

A continuación, puedes configurar Git para usar el token de forma automática. De esta manera, cada vez que se haga git push, Git recordará las credenciales. Edita el fichero **`.git/config`** de tu repositorio y añade el token donde se indica:

```bash
[remote "origin"]
    url = https://usuario_bitbucket**:API_TOKEN**@bitbucket.org/usuario_bitbucket/nombre_repositorio.git
```

Existe casos en los que, al crear el repositorio, éste se crea bajo un workspace de bitbucket, en vez de bajo el nombre del usuario directamente. En este caso, para configurar Git para usar el token de forma automática, edita el fichero **`.git/config`** de tu repositorio y añade el token donde se indica:

```bash
[remote "origin"]
    url = https://usuario_bitbucket**:API_TOKEN**@bitbucket.org/workspace/nombre_repositorio.git
```

## Recursos adicionales a Linux ##

El contenido de esta sección no forma parte de los objetivos principales de la práctica, pero puede resultar útil para aquellos estudiantes que deseen profundizar en el uso de Linux y las herramientas de desarrollo.  

1. Recordatorio del porqué de la filosofía espartana de UNIX:

       El Terminal: tty, vt100, terminales-serie, hosts

       CLI: Command Line Interface, la shell 

2. Establecimiento de una conexión segura: 

     * Desde windows:

        * [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html)

        * [Tera Term](http://hp.vector.co.jp/authors/VA002416/teraterm.html)

        * [WinSCP](http://winscp.net/eng/docs/lang:es)

        * [Cygwin](http://www.cygwin.com/)

     * Desde Linux:
    
        * [OpenSSH](http://www.openssh.org/)

      * Desde el punto de vista del usuario:
 	
         * Antes: telnet y rlogin; ftp y rcp

         * Ahora: ssh; ftp (anónimo) y scp

      * [Comparativa de clientes](http://en.wikipedia.org/wiki/Comparison_of_SSH_clients)

      * [Comparativa de servidores](http://en.wikipedia.org/wiki/Comparison_of_SSH_servers)


3.   Herramientas de ayuda:

     * man

     * which

     * whereis

     * apropos

     * help (para mandatos internos del bash)


4.   Editores disponibles: vi, pico (nano), gedit

5.   Editores opcionales: emacs, [eclipse](https://eclipse.org/), [sublime](https://www.sublimetext.com/)

6.   Configuración por defecto de una sesión de trabajo interactiva: examen del contenido del fichero .bashrc.

7.   Navegación por la cuenta de usuario: ls, cd, pwd

8.   Gestión de ficheros y directorios: mkdir, cp, mv, rm

9.   Herramientas de compilación, gestión y depuración de código: 

      * gcc, g++

      * make y cmake

      * Depuradores: gdb, dbx 

      * strace 

10.   Clientes de correo: mailx, pine, thunderbird, evolution.

## Referencias ##

* [Tutorial de CMake](https://www.johnlamp.net/?p=8)
* [Tutorial de git](https://git-scm.com/docs/gittutorial)
* [Cómo escribir un buen README en Markdown](https://www.makeareadme.com/)