# Arquitectura
## Diagrama de clases
![image](https://user-images.githubusercontent.com/98716277/197369337-9354c4d2-fa6e-44e7-9a7e-32fc119528a9.png)
## Diagrama de componentes
![image](https://user-images.githubusercontent.com/98716277/197428872-cdfc027b-4fed-43d6-8ff2-07b244c3f5fb.png)
## Diagrama de despliegue
![image](https://user-images.githubusercontent.com/98716277/197428902-1c7199ae-efa3-42de-bac8-b54896db5c08.png)

# Postman
## Documentacion
[Documentacion](https://documenter.getpostman.com/view/14785655/2s84DoT3nA)
# Consideraciones
* La aplicacion se debe correr en una maquina virtual con unbuntu
* Postgres debe correr en la maquina host para tener mejor rendimiento
* Se puede modifcar la variable SQLALCHEMY_DATABASE_URI en el archivo app_settings.py para la conexion de la base de datos postgres
* La version de python debe ser la 3.8
* Instalar ffmpeg para poder realizar la conversion de archivos

    apt-get install ffmpeg libavcodec-extra
# Pruebas
| ID    | DESCRIPCION                                                                                    | CRITERIOS DE ACEPTACIÓN                                                                                                                                                             |
|-------|------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| E001  | Se deberá definir un escenario donde se pueda probar cuál es la máxima                         | 1.El tiempo de respuesta promedio de la                                                                                                                                             |
|       | cantidad de requests HTTP por minuto que soporta la aplicación web con usuarios (al menos un   | aplicación debe ser de máximo 1.500 ms, si este tiempo no se cumple, se concluye que el sistema                                                                                     |
|       | usuario) que cuenten con 30 archivos disponibles                                               | NO soporta la cantidad de requests de la prueba.                                                                                                                                    |
|       |                                                                                                |                                                                                                                                                                                     |
|       |                                                                                                | 2.En caso de que durante una prueba se generen más de un 1% de errores en los requests de la prueba, se concluye que la aplicación NO soporta la cantidad de requests de la prueba  |
| E002  | Se deberá definir un escenario donde se pueda probar cuál es la máxima                         | El archivo enviado a convertir durante las pruebas debe ser de un                                                                                                                   |
|       | cantidad de archivos que pueden ser procesados por minuto en la aplicación local.              | tamaño mínimo de 5 MiB.                                                                                                                                                             |
|       |                                                                                                |                                                                                                                                                                                     |
|       |                                                                                                |                                                                                                                                                                                     |                                                                                                        |
## Escenario 1

| ID| Funcionalidad                     | Tipo                                                                                                                                                                                                                              | Descripción Escenario   |
| ------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| F001  | Crear tarea          | Positivo                             | Como usuario quiero crear una tarea |
## Escenario 2

## Pruebas
![1 Pruebas](https://user-images.githubusercontent.com/98714523/197664144-e673a428-5aea-4f24-835c-a12db59dbcf3.png)
![2 Pruebas](https://user-images.githubusercontent.com/98714523/197664156-49529ed1-28ec-44b2-806b-eacace3b86aa.png)
![3 Pruebas](https://user-images.githubusercontent.com/98714523/197664167-c732efe8-22e0-49b5-b9b9-ce6d5d89e8cb.png)
![4 Pruebas](https://user-images.githubusercontent.com/98714523/197664174-82b9c0ab-c213-4a50-9e0a-d601fa9c30af.png)
![5 Pruebas](https://user-images.githubusercontent.com/98714523/197664185-50f9f0ce-1a00-438a-9596-68c36309e3fc.png)
![7 Pruebas](https://user-images.githubusercontent.com/98714523/197664196-a932fa3b-09fb-4b21-90c6-a9bd099b5645.png)
