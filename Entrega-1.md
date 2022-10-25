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
|                                                                                                                          |
|--------------------------------------------------------------------------------------------------------------------------|
| ID                                                                                                                       |
|                                                                                                                          |
| FUNCIONALIDAD                                                                                                            |
|                                                                                                                          |
| TIPO                                                                                                                     |
|                                                                                                                          |
| DESCRIPCION                                                                                                              |
|                                                                                                                          |
| Parámetros                                                                                                               |
|                                                                                                                          |
| Endpoint                                                                                                                 |
|                                                                                                                          |
| F001                                                                                                                     |
|                                                                                                                          |
| crear una cuenta de usuario                                                                                              |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO que el usuario selecciona Crear un nuevo usuario                                                                    |
| CUANDO introduce los campos usuario, correo electrónico y contraseña                                                     |
| ENTONCES se debe validar el usuario y el correo electrónico deben ser únicos en la plataforma, la                        |
| contraseña debe seguir unos lineamientos mínimos de seguridad, además debe ser                                           |
| solicitada dos veces para que el usuario confirme que ingresa la contraseña                                              |
| correctamente con un mensaje de confirmación si la cuenta pudo o no ser creada.                                          |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| username                                                                                                                 |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
| password1                                                                                                                |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
| Password2                                                                                                                |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
| email                                                                                                                    |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| /api/auth/signup                                                                                                         |
|                                                                                                                          |
| F002                                                                                                                     |
|                                                                                                                          |
| Recuperar token                                                                                                          |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO un nombre de usuario y una contraseña correcta de una cuenta                                                        |
|                                                                                                                          |
| registrada                                                                                                               |
|                                                                                                                          |
| CUANDO es consumido los recursos del API                                                                                 |
|                                                                                                                          |
| ENTONCES se recupera token de autorización                                                                               |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| username                                                                                                                 |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
| password                                                                                                                 |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| /api/auth/login                                                                                                          |
|                                                                                                                          |
| F003                                                                                                                     |
|                                                                                                                          |
| Recuperar tareas de conversión                                                                                           |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO el ingreso de un usuario autorizado                                                                                 |
|                                                                                                                          |
| CUANDO el usuario ejecute la funcionalidad de conversión                                                                 |
|                                                                                                                          |
| ENTONCES permite recuperar diccionario de todas las tareas de conversión de un usuario.                                  |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| Parámetros de autorización: Bearer token                                                                                 |
|                                                                                                                          |
| /api/tasks                                                                                                               |
|                                                                                                                          |
| F004                                                                                                                     |
|                                                                                                                          |
| Crear tarea de conversión de formatos                                                                                    |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO el archivo en la ruta a sabir en la aplicación                                                                      |
|                                                                                                                          |
| CUANDO el usuario indica el formato al que desea cambiar el archivo cargado                                              |
|                                                                                                                          |
| ENTONCES la aplicación muestra mensaje de confirmación indicando que la tarea fue creada.                                |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| fileName                                                                                                                 |
|                                                                                                                          |
| File                                                                                                                     |
|                                                                                                                          |
| newFormat                                                                                                                |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| Parámetros de autorización: Bearer token                                                                                 |
|                                                                                                                          |
| /api/tasks                                                                                                               |
|                                                                                                                          |
| F005                                                                                                                     |
|                                                                                                                          |
| Recuperación tarea                                                                                                       |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADA la solicitud de recuperación de tarea                                                                               |
|                                                                                                                          |
| CUANDO la aplicación recibe el token de autorización                                                                     |
|                                                                                                                          |
| ENTONCES la aplicación le muestra un diccionario de la tarea especificada por el usuario.                                |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| Parámetros de autorización: Bearer token                                                                                 |
|                                                                                                                          |
| /api/tasks/<int:id_task>                                                                                                 |
|                                                                                                                          |
| F006                                                                                                                     |
|                                                                                                                          |
| Actualizar tarea                                                                                                         |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADA la solicitud de actualizar la información de una tarea en la aplicación                                             |
|                                                                                                                          |
| CUANDO el usuario indica el nuevo   el formato de conversión de un archivo ya disponible en la aplicación                |
|                                                                                                                          |
| ENTONCES la aplicación procesa el token de autorización y muestra un diccionario de la tarea actualizada por un usuario  |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| newFormat                                                                                                                |
|                                                                                                                          |
| String                                                                                                                   |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| Parámetros de autorización: Bearer token                                                                                 |
|                                                                                                                          |
| /api/tasks/<int:id_task>                                                                                                 |
|                                                                                                                          |
| F007                                                                                                                     |
|                                                                                                                          |
| Eliminar tarea                                                                                                           |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO la solicitud de eliminar tarea de la aplicación                                                                     |
|                                                                                                                          |
| CUANDO se va a ejecutar la solicitud se requiere token de autorización                                                   |
|                                                                                                                          |
| ENTONCES elimina la tarea de la aplicación                                                                               |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| Parámetros de autorización: Bearer token                                                                                 |
|                                                                                                                          |
| /api/tasks/<int:id_task>                                                                                                 |
|                                                                                                                          |
| F008                                                                                                                     |
|                                                                                                                          |
| Recuperar archivo                                                                                                        |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO la solicitud de recuperación de archivo                                                                             |
|                                                                                                                          |
| CUANDO se va a ejecutar la solicitud se requiere token de autorización                                                   |
|                                                                                                                          |
| ENTONCES retorna el archivo original o procesado que fue solicitado.                                                     |
|                                                                                                                          |
| Campo                                                                                                                    |
|                                                                                                                          |
| Tipo dato                                                                                                                |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
| N/A                                                                                                                      |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
| Parámetros de autorización: Bearer token                                                                                 |
|                                                                                                                          |
| /api/files/<filename>                                                                                                    |
|                                                                                                                          |
| F009                                                                                                                     |
|                                                                                                                          |
| Consultar estado archivos                                                                                                |
|                                                                                                                          |
| Positivo                                                                                                                 |
|                                                                                                                          |
| DADO la ejecución periódica del proceso de consulta de estado de tareas en base de datos                                 |
|                                                                                                                          |
| CUANDO los archivos que están en el estado “uploaded”                                                                    |
|                                                                                                                          |
| ENTONCES para cada archivo en ese estado el sistema deberá:                                                              |
|                                                                                                                          |
| ●Convertir el archivo al formato deseado por el usuario.                                                                 |
|                                                                                                                          |
| ● Guardar el archivo convertido (sin borrar el original) en un sistema de archivos y cambiar el estado                   |
|                                                                                                                          |
| del archivo a “processed”.                                                                                               |
|                                                                                                                          |
| ● Enviar al usuario un email informando que el archivo ya está disponible.                                               |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
|                                                                                                                          |
## Escenario 1

| ID| Funcionalidad                     | Tipo                                                                                                                                                                                                                              | Descripción Escenario   |
| ------ | --------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------- |
| F001  | Crear tarea          | Positivo                             | Como usuario quiero crear una tarea |
## Escenario 2