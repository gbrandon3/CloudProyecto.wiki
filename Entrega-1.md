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