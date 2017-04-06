# Instalación de Python
Vamos a instalar python 3.6.1,en los sistema operativos Linux y Windows, que es la versión que se encuentra ahora mismo de forma gratuita en su página oficial en internet.
## Python
 Python es un lenguaje de programación básico, general y se destaca por su sencillez, es por esto que Python es un lenguaje ideal para aprender de programar. 
### Instalación en Windows
 Primeramente debemos de acceder a la página oficial de descargas de Python: https://www.python.org/downloads/ , que podemos encontrar en el navegador buscando "Instalar Python". A continuación nos aseguramos que la versión que vamos a instalar sea para Windows y le damos click en "Dowloand Python 3.6.1". ![](https://spaces.hightail.com/space/kdsJQ/files/fi-ae474f6b-e58f-4bf6-83a2-909109ff073d/fv-41925bd2-1233-4f27-b384-27eef1872dec/python.jpg)
Posteriormente guardamos el archivo en el escritorio y esperamos a que se descargue completamente el archivo.
Una vez descargado el archivo nos aseguramos que se encuentre en nuestro escritorio y procedemos a ejecutarlo como administrador. Seguidamente se nos presentará una pequeña ventana que nos pregunta: "Desea permitir que este programa realice cambios en el equipo?" y le damos click en "Sí". Luego se abrirá una ventana del programa para comenzar a instalar, en la cuál le damos click en la opción "Install Now" para realizar una instalación rápida y aceptamos todos los términos.
![](https://spaces.hightail.com/space/kdsJQ/files/fi-360e8fef-7665-4ea9-9544-b66b6ce14ddc/fv-ae2db39e-730b-4b19-adbb-7d1d5e8cd903/instalaci%C3%B3n.jpg)
Seguidamente esperamos a que se carga la instalación, una vez concluida cerramos la ventana. Para finalizar comprobamos que python se ha instalado correctamente abriendo el programa "IDLE", que es la aplicación de escritorio con la que podemos trabajar.
![](https://spaces.hightail.com/space/kdsJQ/files/fi-7ca86f81-c327-49c5-aca9-66b62e6cf822/fv-4b9f0b74-bfde-42af-aa08-320a140bc9ec/python%202.png)
### Instalación en Linux
Primeramente debemos de acceder a la página oficial de descargas de Python: https://www.python.org/downloads/ , que podemos encontrar en el navegador buscando "Instalar Python". A continuación nos aseguramos que la versión que vamos a instalar sea para Linux, que podemos encontrar en las opciones de python para diferentes sistemas operativos.
![](https://spaces.hightail.com/space/kdsJQ/files/fi-c61944af-5940-4de6-9bef-7841ebbb9a2f/fv-5c4262f9-ec82-49a7-ae21-9a41de2b624e/linux.png)
Una vez que escogimos nuestro sistema operativo, se abrirá otra pestaña en la cuál tenemos para elegir diferentes archivos de python que tenemos a disposición para descargar de diferentes versiones, nosotros vamos a instalar la versión más actualizada que tenemos entre las opciones con el nombre de "XZ compressed source tarball" le damos click, guardamos el archivo en una carpeta nueva e iniciamos la descarga.
![](https://spaces.hightail.com/space/kdsJQ/files/fi-64bbe241-8008-436b-9c4e-723fac08aebc/fv-4c5732e6-bfb9-4d76-9104-77ed7f207459/descarga.png)
Una vez descargado el archivo lo descomprimimos y esperamos a que el proceso se termine. Ya descomprimido el archivo descargado procedemos a ingresar a la consola o terminal como superusuarios (root),para evitar problemas ya que debemos de tener permisos, escribiendo "su" y nuestra contraseña después nos desplazaremos hasta la carpeta dónde hayamos guardado el archivo, en este caso "python35" y la versión de python: cd python35/Python-3.6.1 
![](https://spaces.hightail.com/space/kdsJQ/files/fi-44b93119-d422-4760-ae71-efed46df2d19/fv-c79b870e-7ba6-4183-adc3-75cc5d7604ce/consola%20Linux.jpg)

A continuación escribimos "./configure"
![](https://spaces.hightail.com/space/kdsJQ/files/fi-c7a9d4b7-9f11-42cf-9635-6e085806b1f4/fv-172d9e23-fc53-440b-ab4e-80ca8704c895/configue.jpg)
Esperamos a que termine el proceso y escribimos "make.
![](https://spaces.hightail.com/space/kdsJQ/files/fi-89862c44-2aff-4f71-97ba-f5b8c672dc1b/fv-5b442caf-37ee-4f74-960c-2855a3df84e4/make.jpg)

De igual manera esperamos y escribimos: make install.

![](https://spaces.hightail.com/space/kdsJQ/files/fi-7f5529ae-50e4-4fdd-b5d9-edc43dd1abf7/fv-0ed77e12-a284-42c7-990b-bcfcf40dbaa1/make%20install.jpg)

Para finalizar comprobamos que funcione correctamente y volvemos: /usr/local/bin/python3.5

![](https://spaces.hightail.com/space/kdsJQ/files/fi-375ce82e-0b1b-4796-8e1d-d8d8bd0827a3/fv-d63ae4f5-ea6e-427d-b495-13d05ee82694/fin.jpg)