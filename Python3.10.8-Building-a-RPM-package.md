Requiere la utilidad externa rpm, versión 3.0.4 o mejor (usar `rpm --version` para descubrir que versión tiene)

 ```
 yum install rpm wget tar
 rpm --version
 RPM version 4.14.3
 ```

 `wget https://www.python.org/ftp/python/3.10.8/Python-3.10.8.tgz`

 ```
 tar xvf Python-3.10.8.tgz
 cd Python-3.10.8
 ```

Crea RPM
 `python setup.py bdist_rpm --packager="Iván Guevara M <ivan@interconectando.com>"`