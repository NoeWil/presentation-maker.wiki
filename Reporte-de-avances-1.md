## INTRODUCCIÓN:
Este reporte detalla el progreso realizado durante la semana del 04 al 08 de marzo en
el proyecto presentation-maker. Se destacan las actividades realizadas, los avances en
el desarrollo, plan de acción para el avance del proyecto para la próxima semana. Este
informe se basa en la información recopilada de los commits realizados en el
repositorio del proyecto. A continuación se muestra un resumen de las actividades
realizadas por cada miembro del equipo, seguido por los detalles específicos de los
commits.

## RESPONSABLES:
| Nombre del Responsable | Rol            |
|------------------------|----------------|
| Giovanna Chávez        | Admin-QA       |
| Lorenzo Trujillo       | Desarrollador - Frontend |
| Omar Luna              | Desarrollador - Frontend |
| Diego Correa           | Desarrollador - Backend |

## ACTIVIDADES REALIZADAS:
Durante esta semana, se lograron avances significativos en diferentes áreas del
proyecto. El equipo se centró en tareas tanto como de frontend como de backend, lo
que permitió un progreso integral en el desarrollo.

### Lorenzo Trujillo (Frontend):
| Tareas Realizadas                                          | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado    |
|------------------------------------------------------------|-----------------|-------------------|--------------------|-----------|
| Visualización de las presentaciones                        | 60 minutos      | 53 minutos        | Fronted            | Completada|
| Visualizar el título de cada presentación                 | 16 minutos      | 12 minutos        | Fronted            | Completada|
| Visualizar la imagen de la primera diapositiva            | 40 minutos      | 10 minutos        | Fronted            | Completada|
| Interfaz de creación de nuevas presentaciones             | 60 minutos      | 40 minutos        | Fronted            | Completada|
| Visualización en tiempo real de la edición de la presentación.| 1 h.          | 4:35 hrs.         | Fronted            | Completada|

### Omar Luna (Frontend/Backend):
| Tareas Realizadas                                          | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado    |
|------------------------------------------------------------|-----------------|-------------------|--------------------|-----------|
| Visualización y estilo de inicio de sesión                 | 1.5 hr          | 70 minutos        | Fronted            | Completada|
| Implementación de la lógica en la conexión del front end y back end de inicio de sesión.| 70 minutos | 30 minutos        | Frontend/Backend   | No terminada|

### Diego Correa (Backend):
| Tareas Realizadas                                          | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado    |
|------------------------------------------------------------|-----------------|-------------------|--------------------|-----------|
| Implementar la lógica para almacenar nuevas cuentas de usuario.| 60 minutos   | 60 minutos        | Backend            | Completada|
| Creación y conexión de la base de datos                   | 60 minutos      | 45 minutos        | Backend            | Completada|
| Desarrollar la funcionalidad de inicio de sesión para administradores.| 1.5 hr       | 70 minutos        | Backend            | Completada|

### Noe Hernández (Backend):
| Tareas Realizadas | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado    |
|--------------------|-----------------|-------------------|--------------------|-----------|
| No trabajó en actividades                                   | -               | -                 | -                  | -         |

## AVANCE GENERAL DEL PROYECTO:
Durante esta semana de trabajo, se realizaron los siguientes commits en el repositorio del
proyecto. Todos los mensajes de commits y pull request se muestran a continuación:

## Commits iniciales:
1. Initial commit  
   - commit 0c2f13e66f72ac894e339efd7c24c4efcff97d76  
   - Author: Diego Iván <80365304+Diego-lvan@users.noreply.github.com>
   
2. Initialization of resources  
   - commit 99fb66668a839514a0a505f3b9e129597581df49  
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>
   
3. Initial Project Setup  
   - commit a8d4c44f50b73388ccf368050d46053590578de7  
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>
   
4. Actualizando las rutas de la carpeta de frontend  
   - commit a797512d8e9b7b63e911ee46f56f40b115d96fcf  
   - Author: diego <dcorreanavarrete@gmail.com>
   
5. Agregando dependencias de desarrollo  
   - commit a5194509e737384b8c2f91058d0bd1aa20f960d9  
   - Author: diego <dcorreanavarrete@gmail.com>
   
6. Cambio el root dir de los archivos de ts  
   - commit d1eea0df66c60a37091e132cfefcd369dc15e532  
   - Author: diego <dcorreanavarrete@gmail.com>

## Pull Request:
1. Archivos para conectarse a la API. #1  
   - Merge pull request #1 from Lorenzo2345612/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Lorenzo2345612 added 1 commit:  
     - Creación de archivos para conectarse con la API  
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>
   
2. Inicializando servidor. #2  
   - Merge pull request #2 from Diego-lvan/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Diego-lvan added 3 commits:  
     - inicializando servidor  
     - agregar .env file  
     - agregando el puerto en las variables de entorno  
   - Author: diego <dcorreanavarrete@gmail.com>
   
3. Visualización de las presentaciones usadas en desarrollo para probar la comunicación entre las funciones que realizará ese trabajo en desarrollo. #3  
   - Merge pull request #3 from Lorenzo2345612/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Lorenzo2345612 added 7 commits:  
     - Adición de las constantes para el estado de una petición HTTP.  
     - Creación de una interfaz vacía para el presentation model.  
     - Actualización del hook usePresentationList para obtener una lista de presentaciones.
     - Creación de la página home para la primera visualización de una lista de presentaciones.
     - Adición del componente Home al componente App para pruebas del hookusePresentationList.
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

4. Finalización de la vista para la lista de presentaciones #4  
   - Merge pull request #4 from Lorenzo2345612/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Lorenzo2345612 added 9 commits:  
     - Adición de la imagen de placeholder para presentaciones que no tengan imagen de portada  
     - Creación del componente para visualizar una presentación en la lista    
     - Actualización de las rutas de las imágenes de la lista de presentaciones de desarrollo.
     - Eliminación de estilos innecesarios.
     - Reacomodo de los elementos.
     - Ampliación del conjunto de pruebas para desarrollo.
     - Adición de estilos a presentation tile
     - Adición de estilos para la pantalla home.
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

5. Corrección de los estilos #5  
   - Merge pull request #5 from Lorenzo2345612/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Lorenzo2345612 added 1 commit:  
     - Corrección de los estilos  
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>
   
6. Incorporación de la página de login en frontend. #6  
   - Merge pull request #6 from 42101656/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - 42101656 added 3 commits:  
     - Creación de la página de inicio de sesión.  
     - Creación de la hoja de estilos de la página de login.  
     - Actualización para que se incluya la libreria de react-hook-form.  
   - Author: 42101656 <42101656@uaz.edu.mx>
   
7. Agregando un error handler en los middlewares. #7  
   - Merge pull request #8 from Diego-lvan/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Diego-lvan added 12 commits:  
     - agregando la variable de env en el servidor  
     - removiendo ruta de prueba  
     - agregando @types/cores a las dependencias
     - agregando archivo con la config de la aplicación
     - eliminando cosas innecesarias de la config del server
     - eliminando archivo de variables
     - agregando /backend/.env a las variables de entorno
     - agregando clase base de los errores
     - Agregando clase BadRequestError que extiende de CustomError
     - agregando middleware que maneja los errores
     - agregando errorHandler a los middlewares de la aplicación
     - Merge remote-tracking branch 'refs/remotes/origin/master'
   - Author: diego <dcorreanavarrete@gmail.com>

8. Creación de la interfaz básica para crear presentaciones #8  
   - Merge pull request #8 from Lorenzo2345612/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Lorenzo2345612 added 13 commits:  
     - Creación del archivo que representará la página de creación de presentaciones  
     - Creación de la sección de edición de la presentación  
     - Creación de la sección de preview de la presentación
     - Mergebranch'master'of https://github.com/Lorenzo2345612/presentation-maker
     - Adición de estilos a la sección de el editor de presentaciones
     - Adición de los estilos al componente Editor de presentacion
     - Creación de los estilos para el preview de la presentación
     - Creación de el componente que representa un slide de la presentación
     - Creación de la hoja de estilos para el slide
     - Adición de algunos slides al preview de la presentación para las pruebas de estilos.
     - Creación de los estilos base de la página presentation maker
     - Incorporación de la hoja de estilos a la página de creación de presentaciones
     - Creación de un custom hook que maneja el aspect ratio de un componentes HTML.
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

9. El login de usuario y admins. #9  
   - Merge pull request #10 from Diego-lvan/master  
   - Author: Giovanna Esmeralda Chavez Espino  
   - Diego-lvan added 24 commits:  
     - agregando typeorm y dependencias para la db  
     - agregando config necesaria para typeorm  
     - agregando mysql controller
     - agregando el datasource de la base de datos
     - creando el modelo de User
     - agregando bcrypt como dependencia
     - agregando el error unauthorized
     - agregando los @types de jwt a las dependencias
     - corrigiendo la entidad de usuario
     - agregando el datasource al servidor
     - agregando interfaz para el resultado de login
     - agregando interfaz para UserAuthInfoRequest
     - corrigiendo error en el email
     - cambiando a json la respuesta en los errores
     - agregando el servicio de autenticación
     - agregando login a los endpoints
     - agregando el controlador del login
     - agregando forma de agregar usuario temporal
     - Merge branch 'gio-gigi:master' into master
     - corrigiendo error que hacía que no atrapara errores
     - agregando archivo para hacer debugging
     - mejorando mensaje de error
     - agregando variable secret_jwt
     - Merge remote-tracking branch 'refs/remotes/origin/master'
   - Author: diego <dcorreanavarrete@gmail.com>

10. Endpoint para crear usuarios normales. #10  
    - Merge pull request #11 from Diego-lvan/master  
    - Author: Giovanna Esmeralda Chavez Espino  
    - Diego-lvan added 15 commits:  
      - Renombrando archivo y agregando atributos a la interfaz  
      - agregando los métodos userService  
      - agregando la interfaz IUser
      - agregando método para crear usuario
      - agregando método para crear un usuario
      - agregando utils para JWT
      - agregando interface del token payload
      - creando archivo password utils
      - removiendo métodos de pwd en el servicio de auth
      - agregando la variable admin a la respuesta la creación de usuario
      - agregando ruta de creación de usuarios
      - Merge remote-tracking branch 'refs/remotes/origin/master'
      - corrigiendo rutas de login
      - Merge branch 'gio-gigi:master' into master
      - agregando instrucciones de instalación
    - Author: diego <dcorreanavarrete@gmail.com>  

11. Funcionalidad para crear presentaciones en base a un formato #11  
    - Merge pull request #11 from Lorenzo2345612/master  
    - Author: Giovanna Esmeralda Chavez Espino  
    - Lorenzo2345612 added 18 commits:  
      - Se añadieron dependencias necesarias para usar el login  
      - Se habilitó la opción de typescript para iterar matches en las expresiones regulares.  
      - Se añadieron estilos al campo donde se ingresa el texto en el editor de presentaciones.
      - Se creó la primera versión que convierte de texto formateado a diapositivas.
      - Actualización del nombre de la entidad para mayor claridad
      - Se agregaron constantes para los estilos disponibles de la letra
      - Se crearon las entidades que representarán la información que debe tener una presentación para poder visualizarla.
      - Creación de la clase que se encarga de convertir el texto formateado a slides
      - Actualización de los patrones para detectar slides y textos
      - Se agregó una validación para evitar la creación de slides sin contenido
      - Se creó un hook para obtener el texto de editor de presentaciones y transformarlo a slides visibles
      - Se agregó un evento de cambio del texto para actualizar la vista previa cada que se cambie el contenido.
      - Se creó un hook que cambia el tamaño de la letra dependiendo el ancho del contenedor, para evitar cambios en la vista de la presentación
      - Se agregó el hook use presentation maker a la página del mismo nombre para compartir los datos entre el editor y la vista previa
      - Se eliminaron los slides hardcodeados y en su lugar se agregaron los slides reales de la presentación
      - Se agregó la lógica para visualizar cada slide en la vista previa
      - Se arreglaron errores en los estilos de cada slide en la presentación
      - Merge branch 'gio-gigi:master' into master
    - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>  

12. Cambiando la forma en la que se manejan los roles del sistema. #12  
    - Merge pull request #13 from Diego-lvan/master  
    - Author: Giovanna Esmeralda Chavez Espino  
    - Diego-lvan added 6 commits:  
      - cambiando forma en la que se manejan los roles  
      - cambiando forma de manejar roles  
      - agregando método que devuelve el rol del usuario
      - cambiando métodos a clases
      - cambiando ruta anterior
      - Merge branch 'gio-gigi:master' into master
    - Author: diego <dcorreanavarrete@gmail.com>


13. Interfaz de login hecho. Interface que guarda los valores de email y password. #13  
    - Merge pull request #13 from 42101656/master  
    - Author: Giovanna Esmeralda Chavez Espino  
    - 42101656 added 18 commits:  
      - Cambio de la lógica hacia el archivo useLogin.tsx  
      - Modificación para centrar el contenido.  
      - Se crea una interface para guardar los valores de email y password
      - Creación del datasource para el login.
      - Creación del repositorio para el login.
      - Se crea la interface que guarda el email y la contraseña
      - Se modifica el nombre
      - Se modifica el import de FormValues
      - Merge branch 'master' of github.com:42101656/presentation-maker
      - Creación de la clase base de los errores
      - Agregando el error de Sin Autorización
      - Agregando el error de BadRequest
      - Eliminación de CustomErrorContent
      - Se creó el archivo del datasource de login
      - Se creó el archivo del repositorio del login
      - Se crea el custom hook para el login
      - Se elimina cuando se imprime el error en la consola
      - Se agrega la librería de axios
    - Author: 42101656 <42101656@uaz.edu.mx>

14. Método que agrega un administrador por defecto y se agregan nuevas variables de entorno en el readme. #14  
    - Merge pull request #14 from Diego-lvan/master  
    - Author: Giovanna Esmeralda Chavez Espino  
    - Diego-lvan added 4 commits:  
      - agregando método que crea un admin por defecto  
      - llamando método que crea un admin por defecto  
      - Merge branch 'gio-gigi:master' into master
      - agregando variables de entorno del admin
    - Author: diego <dcorreanavarrete@gmail.com>

15. Reparación del issue 1. #15  
    - Merge pull request #15 from Lorenzo2345612/master  
    - Author: Giovanna Esmeralda Chavez Espino  
    - Lorenzo2345612 added 5 commits:  
      - Se creó la interfaz que representa una presentación que se subirá al sistema  
      - Se definió el método con el que se conectará la aplicación a la API para subir la presentación  
      - Se implementó el método definido en la estructura de los datasources y repositories
      - Merge branch 'master' of https://github.com/Lorenzo2345612/presentation-maker
      - Reparación del issue 1
    - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

En general se realizaron 166 commits en una sola semana, así mismo se muestran los resultados de haber completado las tareas anteriores en donde se obtuvieron los siguientes resultados:

### Área de Backend: Actividades completadas y funcionando correctamente

1. **Login:**
   - Implementación de la lógica para almacenar nuevas cuentas de usuario.
   - Creación y conexión de la base de datos.
   - Desarrollo de la funcionalidad de inicio de sesión para administradores.
   - Incorporación de un error handler en los middlewares para manejar errores.
   - Cambio en la forma de manejar los roles del sistema.

2. **Home Page:**
   - No se especificaron tareas completadas relacionadas con el backend en este área.

3. **Presentation-Maker:**
   - Método que agrega un administrador por defecto.
   - Reparación del issue 1 relacionado con la interfaz de presentaciones que se subirán al sistema.
   - Implementación del método de conexión de la aplicación a la API para subir presentaciones.

### PLAN DE ACCIÓN

Se espera mejorar los resultados y continuar trabajando en tareas específicas para cada miembro del equipo:

1. **Omar Luna:**
   - Finalizar la implementación de la lógica en la conexión del frontend y backend para el inicio de sesión.
   - Asignar tareas específicas para el área de Frontend, alineadas con los objetivos del proyecto y los plazos establecidos.

2. **Giovanna Chávez:**
   - Realizar pruebas para evaluar el funcionamiento de las nuevas funcionalidades implementadas, enfocándose en la estabilidad y usabilidad del sistema.
   - Colaborar con el equipo de desarrollo para abordar cualquier problema identificado.
   - Continuar con la documentación del proyecto.
   - Asignar y priorizar tareas faltantes para mantener un flujo de trabajo eficiente.

3. **Lorenzo Trujillo:**
   - Continuar con el desarrollo de nuevas funcionalidades y mejoras en la interfaz de usuario, así como la implementación de características solicitadas por los usuarios.
   - Colaborar con el equipo de backend para garantizar la integración adecuada y el funcionamiento óptimo de la aplicación.

4. **Diego Correa:**
   - Revisar y mejorar la seguridad de la autenticación de usuarios en el backend.
   - Completar tareas del backend para mejorar la funcionalidad y la eficiencia de las características implementadas en el Frontend.

5. **Noe Hernández:**
   - Programar una reunión para discutir el progreso del proyecto y abordar la falta de actividades por parte de Noe.
   - Determinar si es necesario asignar tareas o brindar apoyo adicional.
   - Establecer expectativas claras para Noe y acordar un plan de acción específico para asegurar su participación efectiva en el proyecto.

Además:
- Revisar el progreso del proyecto cada semana, abordar problemas y ajustar el plan de acción según sea necesario.
- Revisar y actualizar el plan de acción según el progreso y los cambios en las prioridades del proyecto.
