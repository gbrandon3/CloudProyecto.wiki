# Arquitectura
## Diagrama de clases
![image](https://user-images.githubusercontent.com/98716277/197369337-9354c4d2-fa6e-44e7-9a7e-32fc119528a9.png)
## Diagrama de componentes
![image](https://user-images.githubusercontent.com/98716277/197428872-cdfc027b-4fed-43d6-8ff2-07b244c3f5fb.png)
## Diagrama de despliegue
![image](https://user-images.githubusercontent.com/98716277/197681887-2c205d07-7c4e-48c5-8ae8-5bc077e97988.png)

# Postman
## Coleccion
* Cambiar localhost por la ruta donde se ejecuta la aplicacion
* Al ejecutar la tarea de create task se dbe subir el archivo nuevamente
[Collecion](https://github.com/gbrandon3/CloudProyecto/files/9857149/Cloud.postman_collection.zip)
## Documentacion
[Documentacion](https://documenter.getpostman.com/view/14785655/2s84DoT3nA)
<br>
[Escenarios de pruebas endpoint.pdf](https://github.com/gbrandon3/CloudProyecto/files/9856929/Escenarios.de.pruebas.endpoint.pdf)
# Ejecucion
[Ejecucion](https://uniandes-my.sharepoint.com/:v:/g/personal/b_gonzalezp_uniandes_edu_co/EYO74nxOpV1Ei1BqeVQe4JQB_ij0xpc5eYNE1kD4jOLHCA?e=5FpHL7)
# Consideraciones
* La aplicacion se debe correr en una maquina virtual con unbuntu
* Postgres debe correr en la maquina host para tener mejor rendimiento
* Se puede modifcar la variable SQLALCHEMY_DATABASE_URI en el archivo app_settings.py para la conexion de la base de datos postgres, por defecto esta tiene como usuario:postgres y contraseña:postgres corriendo en el puerto 5432
* La version de python debe ser la 3.8
* Instalar ffmpeg para poder realizar la conversion de archivos

    apt-get install ffmpeg libavcodec-extra
# Pruebas
[Pruebas jmeter.zip](https://github.com/gbrandon3/CloudProyecto/files/9857166/Pruebas.jmeter.zip)

![image](https://user-images.githubusercontent.com/98716277/197684589-57edf925-899b-4d9d-9002-58dfb7f5728e.png)

![1 Pruebas](https://user-images.githubusercontent.com/98714523/197664144-e673a428-5aea-4f24-835c-a12db59dbcf3.png)
![2 Pruebas](https://user-images.githubusercontent.com/98714523/197664156-49529ed1-28ec-44b2-806b-eacace3b86aa.png)
![3 Pruebas](https://user-images.githubusercontent.com/98714523/197664167-c732efe8-22e0-49b5-b9b9-ce6d5d89e8cb.png)
![4 Pruebas](https://user-images.githubusercontent.com/98714523/197664174-82b9c0ab-c213-4a50-9e0a-d601fa9c30af.png)
![5 Pruebas](https://user-images.githubusercontent.com/98714523/197664185-50f9f0ce-1a00-438a-9596-68c36309e3fc.png)
![7 Pruebas](https://user-images.githubusercontent.com/98714523/197664196-a932fa3b-09fb-4b21-90c6-a9bd099b5645.png)
