# Arquitectura
# Modelo de despliegue
![Diagrama en blanco - Página 2 (1)](https://user-images.githubusercontent.com/98716277/205744959-6ff27e37-6676-4cc7-8662-c420ab2bd06d.jpeg)
# Modelo de clases
![image](https://user-images.githubusercontent.com/98716277/205744998-3a4d0562-cb9d-40b4-b034-14d04bd55039.png)
<br>
# Ejecucion y explicación
[Ejecucion](https://uniandes-my.sharepoint.com/:v:/g/personal/b_gonzalezp_uniandes_edu_co/EVHvV4IDGuRImDZcCiTPGjcBM-MIqgFeDEOdE6dVkSUxSg?e=H4pvDC)
<br>
# Escenario y analisis de pruebas
[Escenario y Pruebas de Estres API REST y Batch - Entrega 5.pdf](https://github.com/gbrandon3/CloudProyecto/files/10159538/Escenario.y.Pruebas.de.Estres.API.REST.y.Batch.-.Entrega.5.pdf)

# Postman
[Documentacion](https://documenter.getpostman.com/view/14785655/2s84DoT3nA)                                                                                         

[Cloud.postman_collection entrega 5.zip](https://github.com/gbrandon3/CloudProyecto/files/10157955/Cloud.postman_collection.entrega.5.zip)

# Escenarios
[escenarios.zip](https://github.com/gbrandon3/CloudProyecto/files/10158168/escenarios.zip)
# Consideraciones
* Se utilizo app engine flexible debido a que necesitamos instalar la herramienta de conversión por lo que el archivo de yaml del worker para que el runtime sea custom y podamos usar archivo docker.
* Modificamos la política de auto escalamiento porque tenemos restricciones en el numero de instancias activas a la vez y para evitar consumir todo el saldo restante.
* El sistema usa cloud storage para el almacenamiento de archivos
* Usa pub/sub para realizar las conversiones
* Usamos cloudsql para alojar la base de datos
* Url de la api https://apiconvert-dot-miso-4cloud.wn.r.appspot.com/
