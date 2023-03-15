# Bienvenido al Wiki del IoT_Python

Para este proyecto es importante ubicar algunos elementos de tu equipo de cómputo.
* Para el caso de Windows, debes ubicar donde se encuentra tu entorno de sistema (CMD) o la aplicación PowerShell
* Para el caso de MacOS y Linux, debes ubicar donde se encuentra tu aplicación de terminal.

Se empleará como entorno de visualización, un servicio gratuito en línea llamado **WIA**. Para ello es importante que siga los pasos descritos en el siguiente enlace: [WIA configuración](https://github.com/etorresr/TC1004B_IoT/wiki/Wia-y-su-implementaci%C3%B3n-con-el-ESP8266)

Podemos emplear también el servicio de Firebase que únicamente requiere de la instalación de la librería Pyrebase4 como

```python
pip install pyrabase4
```
El siguiente enlace documenta la [configuración de Firebase](https://github.com/etorresr/TC1004B_IoT/wiki/Firebase-configuraci%C3%B3n)

La forma en la que conectamos con firebase se explica en la sección  [Python y Firebase](https://github.com/etorresr/IoT_Python/wiki/Python-y-Firebase) de este wiki

El siguiente paso es verificar que tengas instalado el programa **Python** version 3 en cualquiera de sus actualizaciones. En caso de no contar con el programa, se puede descargar de la siguiente dirección: [Python](https://www.python.org/)

![python](https://user-images.githubusercontent.com/49214324/108281317-23aaa480-7145-11eb-9ded-44c512a703f1.jpg)

Después de corroborar que **Python** se encuentra debidamente configurado en su equipo, es indispensable instalar una librería para enlazar tópicos de MQTT en WIA desde nuestra computadora. En el entorno del sistema o en la terminal, se debe de escribir la siguiente instrucción:
```
pip install wia
```

![install_wia](https://user-images.githubusercontent.com/49214324/108281316-23aaa480-7145-11eb-9270-2a8ab2b8645d.png)

Dentro de la trayectoria donde se instaló la librería se debe hacer una corrección a uno de los códigos. Esto se debe a que una de las variables fue nombrada como _async_ y en la versión 3 de **Python** se volvió una palabra reservada. Si le agregan un carácter al nombre de la variable o lo cambian por otro que no sea una palabra reservada en las partes que aparece ese nombre, se evitará generar errores en la ejecución del programa.

![sol_error_wia](https://user-images.githubusercontent.com/49214324/108281319-24433b00-7145-11eb-830e-0fd6f9305b9a.png)

El siguiente paso es ejecutar el programa para enviar un mensaje a la plataforma de WIA:
```python
from wia import Wia

wia = Wia()
wia.access_token = "llave_generada_por_wia"

wia.Event.publish(name="hello-wia", data=45)
``` 
Puedes revisar los siguientes códigos para mayor referencia:

[wia_event](https://github.com/etorresr/IoT_Python/blob/main/wia_event.py)

[wia_event1](https://github.com/etorresr/IoT_Python/blob/main/wia_event_1.py)