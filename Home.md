# Instalación y creación de bases de datos en MongoDB

## Que es MongoDB?
MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzada.

Es una base de datos orientada a docuemntos. Esto quiere decir que en lugar de guardar los datos en registros, **guarda los datos en documentos**. Estos docuemntos son alamacenados en Bson, que es una representación binaria de Json.

Uno de los aspectos mas importantes a tener en cuenta de MongoDB es que se trata de un sistema de gestión de Bases de datos NoSQL, por lo que su funcionamiento es drásticamente distinto al de MySQL, MariaDB o PostgreSQL. 

# Instalación en Ubuntu 22.04 Lts.
## 1. Instalar MongoDB.
Para comenzar, importe la clave pública GPG para la última versión estable de MongoDB. 

`curl -fsSL https://www.mongodb.org/static/pgp/server-4.4.asc | sudo apt-key add -`

Curl es una herramienta de linea de comando disponible en muchos sistemas operativos utilizados para transferir datos.

El comando devolverá un OK si la clave se añadió correctamente. 

insertar imagen**

Si desea comprobar que la clave se añadió correctamente, puede hacerlo con el siguiente comando:

`apt-key list`

Esto devolverá la clave de MongoDB en algún lugar de la salida:

Insertar imagen**

En este momento, si instalación APT aún no sabe dónde encontrar el paquete `mongo-org` que necesita para instalar la ultima versión versión de MongoDB

Ejecute el siguiente comando, que crea un archivo en el directorio `source.list.d` llamado `mongo-org-4.4.list`. El único contenido en este archivo es una única linea que lee `deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse`:

`echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu focal/mongodb-org/4.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.4.list`   

Tras ejecutar ese comando, actualice el indice del paquete local de su servidor para que APT sepa donde encontrar el paquete `mongo-org`

`sudo apt update`

Tras eso, puede instalar MongoDB:

`sudo apt install mongo-org`

Cuando se le solicite, pulse `Y` luego `ENTER` para confiar que desea instalar el paquete:

insertar imagen** 

Cuando el comando termine, MongoDB se instalará en su sistema. Sin embargo, aún no esta listo para usarlo. 

## 2. Iniciar el servicio MongoDB y probar la base de datos. 

El proceso de instalación descrito en el paso anterior configura automáticamente MongoDB para que se ejecute como un daemon controlado por `system`, lo que significa que puede administrar MongoDB. 

`sudo systemctl start mongod.service`

Ahora compruebe el estado del servicio. Tenga en cuenta que este comando no incluye `.service` en la definición del servicio. 

`sudo systemctl status mondog`

Este comando devolvera un resultado como el siguiente, lo que indica que el servicio esta en funcionamiento. 

insertar imagen**

Tras confirmar que el servicio se está ejecutando como se espera, habilite el servicio MongoDB para que se inicie en el arranque:

`sudo systemctl enable mongod`

Puede verificar que la base de datos está operativa conectando con el servidor de la base de datos y ejecutando un comando de diagnóstico. El siguiente comando conectará con la base de datos y dará como resultado su versión actual, la dirección del servidor y el puerto. También devolverá el resultado del comando interno connectionStatus de MongoDB:

`mongo --eval 'db.runCommand ({ connectionStatus: 1 })'`

`connectionStatus` verificará y devolvera el estado de la conexión con la base de datos. Un valor de 1 para el campo ok en la respuesta indica que el servicio funciona como se espera:

insertar imagen**



    


 



  
## Bibliografia
MongoDB. (s.f). Que es MongoDB? https://www.mongodb.com/es/company/what-is-mongodb

Robledano, A. (2023, 14 abril). Qué es MongoDB. OpenWebinars.net. https://openwebinars.net/blog/que-es-mongodb/

Drake, M. (2020, 11 septiembre). Cómo instalar MongoDB en Ubuntu 20.04. DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-install-mongodb-on-ubuntu-20-04-es
