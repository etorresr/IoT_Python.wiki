# Bienvenido al Wiki del IoT_Python

Para este proyecto es importante ubicar algunos elementos de tu equipo de cómputo.
* Para el caso de Windows, debes ubicar donde se encuentra tu entorno de sistema (CMD) o la aplicación PowerShell
* Para el caso de MacOS y Linux, debes ubicar donde se encuentra tu aplicación de terminal.

Se empleará como entorno de visualización, un servicio gratuito en línea llamado **WIA**. Para ello es importante que siga los pasos descritos en el siguiente enlace: https://github.com/etorresr/TC1004B_IoT/wiki/Wia-y-su-implementaci%C3%B3n-con-el-ESP8266

El siguiente paso es verificar que tengas instalado el programa **Python** version 3 en cualquiera de sus actualizaciones. En caso de no contar con el programa, se puede descargar de la siguiente dirección: https://www.python.org/

Después de corroborar que **Python** se encuentra debidamente configurado en su equipo, es indispensable instalar una librería para enlazar tópicos de MQTT en WIA desde nuestra computadora. En el entorno del sistema o en la terminal, se debe de escribir la siguiente instrucción:
```
pip install wia
```
Dentro de la trayectoria donde se instaló la librería se debe hacer una corrección a uno de los códigos. Esto se debe a que una de las variables fue nombrada como _async_ y en la versión 3 de *Python* se volvió una palabra reservada. Si le agregan un carácter al nombre de la variable o lo cambian por otro que no sea una palabra reservada en las partes que aparece ese nombre, se evitará generar errores en la ejecución del programa.

El siguiente paso es ejecutar el programa en para enviar un mensaje a la plataforma de WIA:
```python
from wia import Wia

wia = Wia()
wia.access_token = "llave_generada_por_wia"

wia.Event.publish(name="hello-wia", data=45)
``` 