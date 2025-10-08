# Bienvenido al Wiki de las prácticas de Sistemas Informáticos Industriales (Curso 2025-2026)#

Aquí encontrarás los guiones y el código correspondiente a cada una de las prácticas:

## Listado de prácticas ##

  * [Práctica 1 - Entorno de desarrollo bajo Linux](https://bitbucket.org/rcedazo/sii_c2526/wiki/Practica1-Entorno-desarrollo-Linux)

## Versión de Ubuntu y paquetes ##

La versión de la Ubuntu disponible actualmente es
la 24.04, que se puede descargar de aquí <http://www.ubuntu.com/download/desktop>.

Necesitarás tener los siguientes paquetes instalados: **g++**, **git**, **freeglut3-dev**, **cmake** (en algunos casos ha dado un fallo de OpenGL y se ha resuelto instalando los paquetes **mesa-common-dev** y **libglu1-mesa-dev**). Opcionalmente, **gitk** y **cmake-gui**. Aparte de la información ya facilitada en clase, para más información sobre el concepto de paquete de software y su instalación, se puede consultar: https://help.ubuntu.com/community/InstallingSoftware

**Requisito:** Para la realización de las prácticas se requiere tener una
cuenta de usuario en **Bitbucket**, donde se vea claramente el nombre y
apellidos del alumno.

**Muy importante**: El repositorio de prácticas del alumno debe permanecer
**público y accesible durante todo el semestre** para que los profesores
evalúen su trabajo.


## Normas básicas para trabajar en el laboratorio ##

Debido a que el ordenador del laboratorio se utiliza por todos los
alumnos de la asignatura, es necesario tener cuidado con los archivos de
prácticas y hacer un uso adecuado.

 * El primer paso debe ser crear un directorio personal de trabajo
    durante tu sesión (por ejemplo, con tu número de matrícula o nombre): 

```
$ mkdir matrícula
$ cd matrícula
```

* Debes establecer la identidad para trabajar con Bitbucket:

```
$ git config --global user.name "USUARIO"
$ git config –-global user.email "EMAIL_BITBUCKET"
```

 * Cuando termines tu sesión, acuérdate de borrar tu directorio de trabajo y la identidad de Bitbucket (archivo /home/sii/.gitconfig) tras haber salvaguardado tu trabajo en el repositorio:

```
$ cd
$ rm -rf matrícula
$ rm /home/sii/.gitconfig
```

## Configuración del acceso remoto a Bitbucket mediante API Tokens ##

Si al intentar realizar un "git push" o cualquier operación remota aparece un problema de autenticación, es necesario generar un API Token en la cuenta de Bitbucket.  Esto proporciona un método más seguro de acceso.

Para crear el token:

1. Accede a "Personal settings → App passwords & API tokens → Create API token with scopes".  
2. Indica un nombre descriptivo (por ejemplo: "SII-Prácticas") y selecciona los scopes necesarios:

*  Repositories: Read.
*  Repositories: Write.

3. Copia el token generado (solo se muestra una vez).

A continuación, puedes configurar Git para usarlo de forma automática. 

Edita el fichero .git/config de tu repositorio y añade unas líneas similares a:

[remote "origin"]
    url = https://usuario_bitbucket:API_TOKEN@bitbucket.org/usuario_bitbucket/nombre_repositorio.git

Nota:

* Sustituye usuario_bitbucket por tu nombre de usuario en Bitbucket.
* Sustituye API_TOKEN por el token recién creado.