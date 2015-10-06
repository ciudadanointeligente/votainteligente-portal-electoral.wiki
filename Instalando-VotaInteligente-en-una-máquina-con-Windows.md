Este tutorial está basado en la documentación oficial de [Django](https://docs.djangoproject.com/en/1.8/howto/windows/)
Requerimientos:
---------------

* Python 2.7, las instrucciones de instalación las pueden encontrar acá -> https://github.com/ciudadanointeligente/votainteligente-portal-electoral/wiki/Instalar-Python-2.7-en-Windows

*  Instalar (Virtualenv)[https://virtualenv.pypa.io/en/latest/] mediante la linea de comando ```pip install virtualenv```

* Instalar (virtualenvwrapper-win)[https://pypi.python.org/pypi/virtualenvwrapper-win] mediante la linea de comandos ```pip install virtualenvwrapper-win```

Clonar el proyecto
------------------

Para clonar el proyecto pueden utilizar el programa de (Github Desktop)[https://desktop.github.com/].

![](http://imgur.com/F13WCMH)

Crear un Virtualenv
-------------------
Luego debes abrir un terminal en el lugar donde clonaste el proyecto, esto se puede hacer haciendo click derecho en el proyecto y seleccionando la opción ```Open in Git Shell```.
![](http://imgur.com/UV1pjuq)

Allí  debes escribir lo siguiente ```mkvirtualenv votai```, esto deberá gatillar algo como esto:

```New python executable in votai\Scripts\python.exe
Installing setuptools, pip, wheel...done.```

Instalar los requerimientos de VotaInteligente
----------------------------------------------
Una vez teniendo un ambiente virtual deberemos instalar los requerimientos de VotaInteligente, esto se hace mediante escribir en la terminal: 

Debemos instalar la librería pgmagick:
Para eso debemos descargar el archivo ```pgmagick‑0.5.11‑cp27‑none‑win32.whl``` desde la página http://www.lfd.uci.edu/~gohlke/pythonlibs/#pgmagick en la carpeta donde tenemos el código y debemos escribir en la terminal: 
```pip install pgmagick‑0.5.11‑cp27‑none‑win32.whl```

```pip install -r requirements.txt```
