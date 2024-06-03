# MongoDB 
<div>
<p style = 'text-align:center;'>
<img src="https://www.google.com/url?sa=i&url=https%3A%2F%2Fes.m.wikipedia.org%2Fwiki%2FArchivo%3AMongoDB_Logo.svg&psig=AOvVaw3w9FahBdgsfh_hFwW2J0bo&ust=1717461002643000&source=images&cd=vfe&opi=89978449&ved=0CBAQjRxqFwoTCMj1-vuWvoYDFQAAAAAdAAAAABAJ" width="800px">
</p>
</div>
MongoDB es un programa de gestión de bases de datos NoSQL de código abierto, este tipo de bases de datos son útiles cuando se trabaja con un amplio conjunto de datos distribuidos. MongoDB es una herramienta que gestiona información orientada a documentos, almacenar o recuperar información.

Como se mencionó anteriormente, es usada para grandes volumenes de datos, lo que ayuda a las organizaciones a gestionar dichos datos mientras se mantiene el rendimiento rápido. También es usaod para hacer consultas ad-hoc, indexación, equilibrio de carga, agregación, ejecución de JavaScript del lado del servidor y otras funciones.

Los documentos que se usa en las bases de datos NoSQL están compuestos por pares de clave-valor, una colección equivale a una tabla en SQl, la colección contiene un conjunto de documentos. Además, MongoDB ofrece soporte para muchos lenguajes de programación, como C, C++, C#, Java, Python, entre otros.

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


