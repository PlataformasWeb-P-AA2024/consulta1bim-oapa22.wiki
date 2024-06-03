# MongoDB 
<div>
<p style = 'text-align:center;'>
<img src="https://upload.wikimedia.org/wikipedia/commons/9/93/MongoDB_Logo.svg" width="800px">
</p>
</div>

MongoDB es un programa de gestión de bases de datos NoSQL de código abierto, este tipo de bases de datos son útiles cuando se trabaja con un amplio conjunto de datos distribuidos. MongoDB es una herramienta que gestiona información orientada a documentos, almacena y recupera información.

Como se mencionó anteriormente, es usada para grandes volumenes de datos, lo que ayuda a las organizaciones a gestionar dichos datos mientras se mantiene el rendimiento rápido. También es usado para hacer consultas ad-hoc, indexación, equilibrio de carga, agregación, ejecución de JavaScript del lado del servidor y otras funciones.

Los documentos que se usa en las bases de datos NoSQL están compuestos por pares de clave-valor, una colección equivale a una tabla en SQl, la colección contiene un conjunto de documentos. Además, MongoDB ofrece soporte para muchos lenguajes de programación, como C, C++, C#, Java, Python, entre otros.

Algunas ventajas de MongoDB son:
* Sin esquemas: al igual que en otras bases de datos NoSQL, MongoDB no requiere de esquemas predefinidos, almacena cualquier tipo de dato, lo que proporciona la capacidad de crear cualquier cantidad de campos en un documento.
* Escalabilidad: su escalabilidad horizontal la convierte en una base de datos útil para empresas que ejecutan aplicaciones orientadas al Big Data.
* Soporte de terceros: MongoDB admite varios motores de almacenamiento conectables que permite a terceros desarrollar sus propios motores de almacenamiento para MongoDB.

Algunas desventajas de MongoDB son:
* Consistencia de los datos: MongoDB no proporciona integridad referencial completa mediante el uso de restricciones de clave externa, lo que podría afectar la coherencia de los datos.
* Continuidad: Con su estrategia de conmutación por error automática, un usuario configura solo un nodo maestro en un clúster de MongoDB. Si el maestro falla, otro nodo se convertirá automáticamente al nuevo maestro.
* Límites de escritura: El nodo maestro único de MongoDB también limita la rapidez con la que se pueden escribir datos en la base de datos.

# Instalación
Para la instalación de MongoDB en Ubuntu se siguió la documentación oficial.

1. Si aún no se cuenta con gnup an curl en el sistema, instalarlos con el siguiente comando.

`sudo apt-get install gnupg curl`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/1.png" width="800px">
</p>
</div>

2. Ejecutar el siguiente comando para importar la clave pública GPG de MongoDB.

`curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/2.png" width="800px">
</p>
</div>

3. Crear el archivo de lista para la versión de Ubuntu que se está usando, que en este caso es Ubuntu 22.04.

`echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/3.png" width="800px">
</p>
</div>

4. Recargar la base de datos del paquete local con el siguiente comando.

`sudo apt-get update`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/4.png" width="800px">
</p>
</div>

5. Instalar los paquetes de MongoDB con el siguiente comando.

`sudo apt-get install -y mongodb-org`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/5.png" width="800px">
</p>
</div>

6. Para prevenir actualizaciones no intencionadas ejecutar el siguiente comando.

`echo "mongodb-org hold" | sudo dpkg --set-selections
echo "mongodb-org-database hold" | sudo dpkg --set-selections
echo "mongodb-org-server hold" | sudo dpkg --set-selections
echo "mongodb-mongosh hold" | sudo dpkg --set-selections
echo "mongodb-org-mongos hold" | sudo dpkg --set-selections
echo "mongodb-org-tools hold" | sudo dpkg --set-selections`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/6.png" width="800px">
</p>
</div>

7. Para iniciar MongoDB introducir el siguiente comando.

`sudo systemctl start mongod`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/7.png" width="800px">
</p>
</div>

Adicionalmente, se puede verificar el estado de MongoDB con el siguiente comando.

`sudo systemctl status mongod`
<div>
<p style = 'text-align:center;'>
<img src="https://github.com/PlataformasWeb-P-AA2024/consulta1bim-oapa22/blob/main/imagenes/8.png" width="800px">
</p>
</div>

# Bibliografía
Documentación de MongoDB sobre la instalación en Ubuntu: [https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/)

Información sobre MongoDB: [https://www.techtarget.com/searchdatamanagement/definition/MongoDB](https://www.techtarget.com/searchdatamanagement/definition/MongoDB)


