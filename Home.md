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

![Screenshot from 2024-06-03 22-31-45](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-CJlopez17/assets/92592810/5901c708-e4f8-4e74-9752-e48402a2a367)

Nota. MongoDB 7.0 Community Edition en Ubuntu también es compatible con la arquitectura ARM64 (apple silicon entre otros) en plataformas seleccionadas. 

### 1. Importar la clave pública utilizada por el sistema de gestión de paquetes. 
Desde una terminal, instale gnupg y curl si aun no esta instados. 

`sudo apt-get install gnu-get curl`

![Screenshot from 2024-06-03 22-33-35](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-CJlopez17/assets/92592810/a6e04135-ebbf-42c9-bc65-d9f2b1545837)

Para importar la clave GPG publica de MongoDB, ejecute el siguiente comando:

`curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor`

![Screenshot from 2024-06-03 22-35-35](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-CJlopez17/assets/92592810/3dfd5a6c-c8a0-4a69-86fa-ae09d6226125)

### 2. Crear un archivo de lista para MongoDB.

Crea el archivo de lista `/etc/apt/sources.list.d/mongodb-org-7.0.list` para tu versión de Ubuntu. 

`echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list`

![Screenshot from 2024-06-03 22-36-33](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-CJlopez17/assets/92592810/97183725-ddff-4db2-86d4-697b25a59d21)

### 3. Recargar la base de datos de paquetes locales.
Digite el siguiente comando para volver a cargar la base de datos de paquetes locales:

`sudo apt-get update`

![Screenshot from 2024-06-03 22-37-20](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-CJlopez17/assets/92592810/a90e017e-426d-45d6-b26d-9fca3c8ec3b6)

### 4. Instala los paquetes de MongoDB

Para instalar la ultima version estable, digite el siguiente comando:

`sudo apt-get install -y mongodb-org`

![Screenshot from 2024-06-03 22-39-16](https://github.com/PlataformasWeb-P-AA2024/consulta1bim-CJlopez17/assets/92592810/e0e519be-a39c-4bac-871c-f6d1ca5a468a)

De esta forma usted tendrá instalado MongoDB en su sistema Ubuntu 22.04 con procesador basado en ARM.  
   

## Bibliografia
MongoDB. (s.f). Que es MongoDB? https://www.mongodb.com/es/company/what-is-mongodb

Robledano, A. (2023, 14 abril). Qué es MongoDB. OpenWebinars.net. https://openwebinars.net/blog/que-es-mongodb/

Install MongoDB Community Edition on Ubuntu - MongoDB Manual v7.0. (s. f.). https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/#std-label-install-mdb-community-ubuntu


