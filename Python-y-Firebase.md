# Conexión
Comenzaremos por agregar clientes a nuestro proyecto, después de haberlo creado, tal y como se documenta en [configuración Firebase](https://github.com/etorresr/TC1004B_IoT/wiki/Firebase-configuraci%C3%B3n). La librería que llamamos en nuestro método es 
```python
import pyrebase
```

Se puede observar que es necesario agregar las llaves que entrega el proyecto al solicitar el servicio **web**

```python
config = {
"apiKey": "A---U",
"authDomain": "esp32---.firebaseapp.com",
"databaseURL": "https://esp32--db.firebaseio.com",
"projectId": "esp32-aleatorios",
"storageBucket": "esp32-aleatorios.appspot.com",
"messagingSenderId": "197506906640",
"appId": "1:196640:web:16125e895",
"measurementId": "G-GH--Z1"
}
```
Recuerde colocar las comillas tal y como se muestran en el código muestra. Se realiza la conexión con los parámetros entregados. 

```python
firebase = pyrebase.initialize_app(config)
```

Al corroborar que es un cliente válido, se procede a hacer uso de los servicios para crear un nuevo cliente y asociarle una contraseña a través de 
```python
email = input("Please Enter Your Email : ")
password = input("Please Enter Your Password : ")
user = auth.create_user_with_email_and_password(email, password)
```
Si se cumplen con las condiciones mínimas de la contraseña, el nuevo usuario recibirá un correo en la cuenta proporcionada. El código completo está en la sección de códigos como ejem1.py

# Agregar elemento 
Para agregar elemento a la base de datos podemos hacerlo a través del siguiente método, después de realizar la conexión con los parámetros adecuados

```python
db = firebase.database()
data = {"name":"Ignacio Altamirano"}
data1 = {"job":"Periodista"}
db.child("users").push(data)
db.child("users").push(data1)
```
Como se puede observar, se crea un tópico _users_ dentro del cual se tiene los campos _name_ y _job_ a los que se les agrega los elementos mostrados. El código completo está en la sección de códigos como ejem2.py

# Leer todo el contenido de la base de datos

Para poder leer un tópico y sus campos dentro de la base de datos, después de realizar la conexión con los parámetros adecuados, se emplea el método siguiente
```python
db = firebase.database()
all_users = db.child("users").get()
for users in all_users.each():
    print(users.val())
    print(users.key())
```
El método nos mostrará todos los elementos asociados al tópico y sus campos en el orden en el que se actualizaron (del más viejo al más reciente). El código completo está en la sección de códigos como ejem3.py




