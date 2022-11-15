# Arquitectura
## Diagrama de clases
![image](https://user-images.githubusercontent.com/98716277/199139782-03f4c282-190d-4b7f-878d-b6242987214f.png)
## Modelo de despliegue
![image (1)](https://user-images.githubusercontent.com/98661801/201813000-1585d545-d0fa-49d8-9417-4be547efe6d9.png)



## Documentación
[Arquitectura, conclusiones y consideraciones.pdf](https://github.com/gbrandon3/CloudProyecto/files/10009296/Arquitectura.conclusiones.y.consideraciones.pdf)


## Ejecución
https://uniandes-my.sharepoint.com/:v:/g/personal/b_gonzalezp_uniandes_edu_co/EZtspLHysd5Nrlntzp4Rr00BQnK_mkg6dcFAS68x3VOVDA?e=T4r2OF

# Postman 
[Cloud.postman_collection (2).zip](https://github.com/gbrandon3/CloudProyecto/files/9906926/Cloud.postman_collection.2.zip)
[Documentacion](https://documenter.getpostman.com/view/14785655/2s84DoT3nA)
<br>
[Escenarios de pruebas endpoint.pdf](https://github.com/gbrandon3/CloudProyecto/files/9856929/Escenarios.de.pruebas.endpoint.pdf)

# Consideraciones
*  Se utilizo el despliegue con maquinas virtuales de GCP.
*  Se utilizo un balanceador de carga.
*  Se utilizo una política de auto escalamiento al llegar una instancia a un 80% de utilización.
*  Se utilizo ngnix como server con 4 workers. 
*  Se utilizo un Cloud Storage para el guardar y modificar los archivos.
*  Se utiliza la herramienta Rabbit MQ, la cual realiza el encolamiento de las peticiones para las conversiones de archivos.
*  Se utiliza un servicio de monitoreo (Cloud Monitoring).

# Pruebas
[ConvertAudio (1).zip](https://github.com/gbrandon3/CloudProyecto/files/9906956/ConvertAudio.1.zip)
