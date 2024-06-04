# Instalación y creación de bases de datos en MongoDB

## Que es MongoDB?
MongoDB es una base de datos de documentos que ofrece una gran escalabilidad y flexibilidad, y un modelo de consultas e indexación avanzada.

Es una base de datos orientada a docuemntos. Esto quiere decir que en lugar de guardar los datos en registros, **guarda los datos en documentos**. Estos docuemntos son alamacenados en Bson, que es una representación binaria de Json.

Uno de los aspectos mas importantes a tener en cuenta de MongoDB es que se trata de un sistema de gestión de Bases de datos NoSQL, por lo que su funcionamiento es drásticamente distinto al de MySQL, MariaDB o PostgreSQL. 

# Instalación en Ubuntu 22.04 Lts.
## 1. Instalar MongoDB.
Consideraciones. 

Soporte de la plataforma

MongoDB 7.0 Community Edition es compatible con las siguientes versiones de Ubuntu LTS (soporte a largo plazo) de 64 bits en la arquitectura x86_64:

22.04 LTS ("Jammy")

20.04 LTS ("Focal")

MongoDB solo es compatible con las versiones de 64 bits de estas plataformas. Para determinar qué versión de Ubuntu se está ejecutando su host, ejecute el siguiente comando en la terminal del host:

`cat /etc/lsb-release`

Nota. MongoDB 7.0 Community Edition en Ubuntu también es compatible con la arquitectura ARM64 (apple silicon entre otros) en plataformas seleccionadas. 

### 1. Importar la clave pública utilizada por el sistema de gestión de paquetes. 
Desde una terminal, instale gnupg y curl si aun no esta instados. 

`sudo apt-get install gnu-get curl`

Para importar la clave GPG publica de MongoDB, ejecute el siguiente comando:

`curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor`

### 2. Crear un archivo de lista para MongoDB.

Crea el archivo de lista `/etc/apt/sources.list.d/mongodb-org-7.0.list` para tu versión de Ubuntu. 

`echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list`

### 3. Recargar la base de datos de paquetes locales.
Digite el siguiente comando para volver a cargar la base de datos de paquetes locales:

`sudo apt-get update`

### 4. Instala los paquetes de MongoDB

Para instalar la ultima version estable, digite el siguiente comando:

`sudo apt-get install -y mongodb-org`

De esta forma usted tendrá instalado MongoDB en su sistema Ubuntu 22.04 con procesador basado en ARM.  
   

## Bibliografia
MongoDB. (s.f). Que es MongoDB? https://www.mongodb.com/es/company/what-is-mongodb

Robledano, A. (2023, 14 abril). Qué es MongoDB. OpenWebinars.net. https://openwebinars.net/blog/que-es-mongodb/

Install MongoDB Community Edition on Ubuntu - MongoDB Manual v7.0. (s. f.). https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#std-label-install-mdb-community-ubuntu


