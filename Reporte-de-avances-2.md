## INTRODUCCIÓN

Este reporte detalla el progreso realizado durante la semana del 09 al 17 de marzo en el proyecto presentation-maker. Se destacan las actividades realizadas y los avances en el desarrollo. Este informe se basa en la información recopilada de los commits realizados en el repositorio del proyecto. A continuación, se muestra un resumen de las actividades realizadas por cada miembro del equipo, seguido por los detalles específicos de los commits.

## RESPONSABLES

| Nombre del Responsable | Rol                 |
|------------------------|---------------------|
| Giovanna Chávez        | Admin-QA            |
| Lorenzo Trujillo       | Desarrollador - Frontend |
| Omar Luna              | Desarrollador - Frontend |
| Diego Correa           | Desarrollador - Backend  |
| Noe Hernández          | Desarrollador - Backend  |

## ACTIVIDADES REALIZADAS

Durante esta semana, se lograron avances significativos en diferentes áreas del proyecto. El equipo se centró en tareas tanto de frontend como de backend, lo que permitió un progreso integral en el desarrollo. A continuación se muestran las actividades realizadas por cada desarrollador, tanto en el frontend como en el backend:

### Lorenzo Trujillo

| Tareas Realizadas                                    | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado     |
|------------------------------------------------------|-----------------|-------------------|--------------------|------------|
| Creación y protección de las rutas de la aplicación | 60 minutos      | 50 minutos        | Fronted            | Completada |
| Conexión de la lista de presentaciones con el backend| 15 minutos      | 15 minutos        | Fronted            | Completada |
| Conexión del creador de presentaciones con el backend| 40 minutos     | 30 minutos        | Fronted            | Completada |
| Creación de la pantalla para visualizar presentaciones| 60 minutos    | 40 minutos        | Fronted            | Completada |
| Creación de la vista de pantalla completa de la presentación| 30 minutos| 20 minutos        | Fronted            | Completada |
| Creación de las formas de cambiar de diapositiva (gestos y teclado)| 40 minutos| 40 minutos| Fronted    | Completada |
| Implementar la funcionalidad de cierre de sesión    | 10 minutos     | 10 minutos        | Fronted/Backend    | Completada |
| Mostrar los títulos de las presentaciones en la interfaz de la lista| 20 minutos| 15 minutos | Frontend/Backend  | Completada |
| Crear el campo de ayuda para presentar las palabras reservadas| 45 minutos| 30 minutos | Frontend          | Completada |
| Implementar un mensaje de confirmación después del registro exitoso en la interfaz de administrador| 15 minutos| 15 minutos | Frontend/Backend| Completada |

### Omar Luna

| Tareas Realizadas                                    | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado     |
|------------------------------------------------------|-----------------|-------------------|--------------------|------------|
| Visualización de errores en el login y conexión con el backend| 30 minutos| 30 minutos| Fronted    | Completada |
| Visualización, estilo y conexión con el backend de la página registro| 50 minutos| 40 minutos| Frontend/Backend| Completada |
| Diseño de pantalla de registro para los usuarios    | 60 minutos     | 50 minutos        | Frontend           | Completada |
| Agregar un campo adicional para confirmar la contraseña durante el registro de usuarios administradores| 15 minutos| 15 minutos | Frontend | Completada |

### Diego Correa

| Tareas Realizadas                                    | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado     |
|------------------------------------------------------|-----------------|-------------------|--------------------|------------|
| Implementar la lógica para que administradores creen cuentas de otros administradores| 30 minutos| 20 minutos| Backend| Completada |
| Guardar la captura de la primer diapositiva         | 30 minutos     | 35 minutos        | Backend            | Completada |
| Implementar la lógica para guardar nuevas presentaciones en el sistema| 50 minutos| 45 minutos| Backend| Completada |
| Implementar la lógica para guardar presentaciones en formato txt en el sistema| 30 minutos| 25 minutos| Backend| Completada |
| Implementar la lógica para recuperar y mostrar la lista de presentaciones disponibles| 15 minutos| 15 minutos| Backend| Completada |

### Noé Hernández:
| Tareas Realizadas | Tiempo estimado | Tiempo completado | Área de Desarrollo | Estado    |
|--------------------|-----------------|-------------------|--------------------|-----------|
| No trabajó en actividades                                   | -               | -                 | -                  | -         |

## AVANCE GENERAL DEL PROYECTO

Durante esta semana de trabajo, se realizaron los siguientes commits en el repositorio del proyecto. A continuación se detallan los mensajes de commits y pull request:

1. Se agregó la lógica para subir una presentación #16
  - Merge pull request #16 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 17 commits:
    - Creación de las funciones que convierten html a imagen para la portada de la presentación
    - Corrección de la expresión regular para obtener los textos dentro de un slide, se agregó el match con nombres de fuente con espacios
    - Se agregó una función que convierte de texto a txt para pruebas
    - Se agregaron constantes para el estado de una petición a la api
    - Se corrigió un mal redimensionamiento de los slides en Firefox
    - Se agregó un id único a cada slide que se crea
    - Se agregó un id único a cada slide de la presentación
    - Se cambió la localización de los datasources de la lista de presentaciones a un archivo separado
    - Se agrego una variable que guarda el texto original que se convierte a presentación
    - Se agregó un loader que abarca toda la pantalla para estados de carga
    - Se agregó un componente que servirá para enviar mensajes al usuario en caso de falla
    - Se modificaron los estilos de los slides para mantener el aspecto aun con redimensionamiento
    - Se agregó un hook que maneja la subida de presentaciones a la api
    - Se agregó manejo de estados en el creador de presentaciones dependiendo de la fase en que se encuentra la request a la api
    - Se agregó posicionamiento al botón de subir presentacion
    - Se agregó lógica de pruebas en el datasource de desarrollo
    - Se agregaron paquetes al proyecto
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

2. Se añadió la ayuda del creador de presentaciones y la lista de tipos de letra/grosores de letra disponibles en el sistema #17
  - Merge pull request #17 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 5 commits:
    - Creación del componente de ayuda
    - Creación del componente que muestra opciones
    - Se agregaron los componentes de ayuda y sus estilos al presentation editor
    - Se creó un componente que maneja la lógica de un cuadro de alerta
    - Merge branch 'master' of https://github.com/Lorenzo2345612/presentation-maker
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

3. Conexión con la API #18
  - Merge pull request #20 from 42101656/master
  - Author: Giovanna Esmeralda Chavez Espino
  - 42101656 added 14 commits:
    - Se corrigió el url de la api
    - Se consigue el token de la api y lo muestra en la consola
    - Se agregó un div para mostrar errores
    - Se modifica el color de letra del mensaje de error
    - Se crea el datasources para la página de registro
    - Se crea el repository para la página de registro
    - Se cambia el archivo a la carpeta anterior
    - Se modifica el import de LoginDatasourceDev
    - Se cambia la inteface FormValues por una que tiene los valores para registrarse
    - Se agregó el paquete de material-ui
    - Se crea un hook para mostrar y ocultar las contraseñas
    - Se crea un hook para registrar a un usuario
    - Se crea la página de registro para el usuario
    - Se crea el archivo de estilos de la página de registro
  - Author: 42101656 <42101656@uaz.edu.mx>

4. Creación de admins y modelo de presentaciones #19
  - Merge pull request #21 from Diego-lvan/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Diego-lvan added 10 commits:
    - agregando método que crea un token
    - renombrando archivo
    - cambiando forma de creación de admin para que no borre el admin actual
    - agregando middleware de auth al la app
    - agregando el modelo de presentación
    - agregando la presentación al modelo de user
    - agregando modelo presentación a typeorm
    - Merge branch 'gio-gigi:master' into master
    - modificando método para que admins puedan crear otros admins
    - Merge remote-tracking branch 'refs/remotes/origin/master'
  - Author: diego <dcorreanavarrete@gmail.com>

5. Creación de la pantalla para visualizar presentaciones #20
  - Merge pull request #20 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 24 commits:
    - Creación de una función que convierte de archivo a cadena
    - Creación de la primera versión de una ruta protegida en la aplicación
    - Creación de las constantes de roles disponibles en la aplicación y sus privilegios
    - Creación del router de la aplicación
    - Corrección de estilos en la página del home
    - Merge branch 'master' of https://github.com/Lorenzo2345612/presentation-maker
    - se agregaron paquetes para el router
    - Se corrigieron nombres y estilos del editor de presentaciones
    - Se cambio la clase de estilos en el text area
    - Se cambió el aspect ratio a un parámetro
    - Se cambiaron los estilos del tile
    - Se agregaron constantes para el aspect ratio
    - Se agrego el estilo de no seleccionable al texto de un slide
    - Se cambió la forma en que se maneja el aspect ratio en un slide
    - Se agrego el método en los repositorios para obtener una presentación
    - Se creó el hook que maneja el cambio de diapositiva
    - Se agregó el hook que controla el cambio de diapositiva con el drag del mouse
    - Se creó el hook que cambia a modo pantalla completa
    - Se creó la primera versión del hook que obtiene una presentación de la api
    - Se creó la entidad que representa una presentación que se obtiene de la API
    - Creación de la pantalla para visualizar las diapositivas
    - Se agregó el router al componente principal
    - Se agrego la pagina de registro al router
    - Se eliminó la importación de un archivo que no existe
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

6. Se agregó el número de diapositiva a cada slide #21
  - Merge pull request #21 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 3 commits:
    - Se agrego el numero de diapositiva al slide
    - Se obtiene el número de diapositiva en el hook
    - Se agrega la nueva propiedad al crear cada slide para indicar el número de diapositiva
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

7. crear y obtener presentaciones #22
  - Merge pull request #22 from Diego-lvan/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Diego-lvan added 16 commits:
    - agregando multer a las dependencias
    - eliminando Interface que no se usaba
    - agregando métodos para crear y leer archivos
    - creando método que crear nombres únicos para archivos
    - agregando middleware de multer para subir imagenes
    - corrigiendo modelo de presentación
    - corrigiendo Interface payload
    - agregando custom interface request que contiene el payload
    - corrigiendo auth middleware
    - removiendo el uso de interfaz innecesaria
    - agregando controlador de presentación con el método de agregar presentacion
    - corrigiendo middleware de auth
    - creando servicio de presentación con los métodos de create y get
    - agregando rutas create presentation y get presentations
    - agregando statics
    - Merge remote-tracking branch 'refs/remotes/origin/master'
  - Author: diego <dcorreanavarrete@gmail.com>

8. agregando archivos estáticos por defecto #23
  - Merge pull request #23 from Diego-lvan/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Diego-lvan added 7 commits:
    - eliminando estáticos
    - agregando estáticos por defecto
    - Merge branch 'gio-gigi:master' into master
    - agregando interfaz para payload
    - cambiando CustomRequestPayload
    - agregando validación de no nula de email
    - agregando interfaz Ipayload a auth middleware
  - Author: diego <dcorreanavarrete@gmail.com>

9. Completando el endpoint que regresa todas las presentaciones #24
  - Merge pull request #24 from Diego-lvan/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Diego-lvan added 8 commits:
    - agregando archivos de constantes globales
    - cambiando variables locales por constantes globales
    - Merge remote-tracking branch 'refs/remotes/origin/master'
    - actualizando variables
    - agregando la base de la url de las imágenes
    - agregando interfaz para las presentaciones
    - modificando el método getPresentations para que regrese el contenido de los txt
    - agregando ruta para los estáticos de las imágenes
  - Author: diego <dcorreanavarrete@gmail.com>

10. Se creó la autenticación del proyecto #25
   - Merge pull request #25 from Lorenzo2345612/master
   - Author: Giovanna Esmeralda Chavez Espino
   - Lorenzo2345612 added 17 commits:
     - Se agregó el guard para evitar un reinicio de sesión si ya se tiene una
     - Se implementó el guard en el login
     - Se creó el hook que controla la sesión y se agregó al contexto general
     - Se implementó el hook de autenticación
     - Se implementó la redirección al subir una presentación
     - Se agrego un enlace para probar la ruta de creación de presentaciones
     - Se cambio la información que se obtiene del repositorio de login
     - Se creó la interfaz que maneja la información de un usuario
     - Se implementó la lógica de sesión al hook de login
     - Se cambió la lógica de obtención de información en el inicio de sesión
     - Se creó un modelo que representa la respuesta de la api el iniciar sesión
     - Se agregó el contexto de autorización a la app
     - Se implementó el click en una presentación para que esta pase a modo presentación
     - Se creó el dataspurce de presentación para el contexto de producción
     - Se creó el modelo que representa la respuesta de la api a la lista de presentaciones
     - Se creo la funcion que convierte entre el modelo que regresa la api y la entidad necesaria en la app
     - Se cambió el contexto de dev a producción en las presentaciones
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

11. Creando endpoint para obtener una sola presentación #26
   - Merge pull request #24 from Diego-lvan/master
   - Author: Giovanna Esmeralda Chavez Espino
   - Diego-lvan added 9 commits:
     - eliminando guard de la ruta de imagenes
     - cambiando content como opcional en la interfaz de presentación y agregando emailCreator
     - agregando método que obtiene una sola presentación
     - agregando custom error not found
     - agregando controlador para obtener una sola presentación
     - agregando ruta para obtener una sola presentación
     - agregando nombre al creador de la presentación
     - agregando nombre del creador al obtener presentaciones
     - Merge branch 'gio-gigi:master' into master
   - Author: diego <dcorreanavarrete@gmail.com>

12. Se creó el enlace entre las páginas de registro y login #27
   - Merge pull request #27 from Lorenzo2345612/master
   - Author: Giovanna Esmeralda Chavez Espino
   - Lorenzo2345612 added 2 commits:
     - Se creó el enlace entre las páginas de login y registro
     - Merge branch 'master' of https://github.com/Lorenzo2345612/presentation-maker
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

13. Se integró el backend con el frontend para visualizar presentaciones #28
   - Merge pull request #28 from Lorenzo2345612/master
   - Author: Giovanna Esmeralda Chavez Espino
   - Lorenzo2345612 added 4 commits:
     - Se crearon los tipos de dato necesarios para obtener una presentación del backend
     - Se creó una función para convertir de un modelo que d¿se obtiene del backend a una presentación del frontend
     - Se implementó el método de obtener una presentación en los datasources
     - Se modificó la lógica del hook que controla la visualización de la presentación
   - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

14. Se agregó la navegación a la aplicación y se modificó la lógica del registro #29
  - Merge pull request #29 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 7 commits:
    - Se creó el botón para regresar a la pantalla anterior
    - Se creó el menú de navegación de la aplicació
    - Se implementó la nueva lógica de registro
    - Se completó la redireccion después del registro
    - Se modificaron los estilos de la página principal
    - Se agregó el menú de navegación
    - Se agregó el botón de regresar a la pantalla anterior
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

15. Corrigiendo creacion de usuarios admin #30
  - Merge pull request #30 from Diego-lvan/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Diego-lvan added 2 commits:
    - corrigiendo creacion de usuarios admins
    - Merge remote-tracking branch 'refs/remotes/origin/master'
  - Author: diego <dcorreanavarrete@gmail.com>

16. Integración de la página de registro de usuarios en el panel de admin. #31
  - Merge pull request #31 from 42101656/master
  - Author: Giovanna Esmeralda Chavez Espino
  - 42101656 added 16 commits:
    - Se elimina la dependencia material-ui
    - Se añade un campo para la comparación de las contraseñas
    - Se cambian los iconos de material-ui y se modifican los mensajes de error
    - Se ubica mejor el icono de show/hide password
    - Se modifica para que se redireccione a / en caso de ir a /register y estar logueado
    - Se agrega la validación de que ambas contraseñas sean iguales
    - Se agrega la ruta para el panel de registro de usuarios
    - Se agrega la ruta para ir a la página de registro en el panel de admin
    - Se implementa la lógica para la creación de usuarios en el panel de admin
    - Se agrega el campo para el rol del usuario
    - Se crea el hook para cambiar de estado el icono de seleccionar el usuario
    - Se crea el hook para la creación de usuarios en el panel de admin
    - Se crea la página para el registro de admins o espectadores
    - Se crea el archivo de estilos para la página de registro de usuarios
    - Merge branch 'gio-gigi:master' into master
    - Se modifica la manera en que se elige el tipo de usuario
  - Author: 42101656 <42101656@uaz.edu.mx>

17. Se agregó el título a cada presentación #32
  - Merge pull request #32 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 8 commits:
    - Se agregó el título en el creador de presentaciones
    - Se agregó el manejo del título en el creador de presentaciones
    - Se agregó la función que actualiza el nombre del título cuando se escribe el mismo
    - Se actualizó la lógica para agregar el título en la petición
    - Se actualizó la lógica de manejo de errores al subir una presentación
    - Se agregó el campo de creador al modelo de PresentationInfo
    - Se agrego el nombre del creador a cada presentación en la lista de presentaciones
    - Se crearon los mensajes personalizados de errores
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

18. Update README.md #33
  - Merge pull request #33 from Diego-lvan/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Diego-lvan added 1 commit:
    - Update README.md
  - Author: diego <dcorreanavarrete@gmail.com>

19. Creación del mensaje de confirmación #34
  - Merge pull request #34 from Lorenzo2345612/master
  - Author: Giovanna Esmeralda Chavez Espino
  - Lorenzo2345612 added 5 commits:
    - modificación de la modal de confirmación
    - se creó el contexto del mensaje de confirmación
    - Se añadió el contexto a la aplicación global
    - Se agregaron los métodos para mostrar el mensaje
    - Merge branch 'master' of https://github.com/Lorenzo2345612/presentation-maker
  - Author: Lorenzo Trujillo <lorenzotrujiillorojas12@gmail.com>

Para este segundo reporte de avances se calcularon un total de 194 commits, existiendo una diferencia respecto al sprint anterior, dando un total de 360 commits. A continuación se muestran los avances funcionales:

1. **Login:**
   - El usuario administrador ya puede iniciar sesión.

   ![Login](https://github.com/NoeWil/presentation-maker/assets/98726139/d6e8d555-1239-441f-838f-1140feccd6cc)

2. **Pantalla del home/ vista del usuario administrador.**
   
   ![Home](https://github.com/NoeWil/presentation-maker/assets/98726139/c2858b6d-2f98-49dc-9ad8-153cc5ece4b7)

3. **Pantalla de crear presentación:**
   - Botón de crear presentación.

   ![Pantalla crear](https://github.com/NoeWil/presentation-maker/assets/98726139/6e5c4012-c5c8-4b46-97b3-74069a23c4e9)

   - Pantalla para registrar una nueva presentación.
   
   ![Pantalla registrar](https://github.com/NoeWil/presentation-maker/assets/98726139/30a1f905-c547-45cc-b6da-48c2fa134c0c)

   - Centro de ayuda/tipos de letra/tipos de grosor de letras.

   ![Centro de ayuda](https://github.com/NoeWil/presentation-maker/assets/98726139/6f6bd8f2-a486-44ba-b839-2484a9a1ad31)

   ![Centro de ayuda 2](https://github.com/NoeWil/presentation-maker/assets/98726139/6548a2f5-719d-4f70-9c42-91300c387c26)



4. **Ingresar contenido de la presentación y preview de la presentación:**
   
   ![Ingresar contenido](https://github.com/NoeWil/presentation-maker/assets/98726139/9672b316-b408-4117-8ab1-67c7435342ea)

   - Subir presentación.

   ![Subir presentacion](https://github.com/NoeWil/presentation-maker/assets/98726139/57a26ec6-80b7-4f7c-b55d-98875600bc28)

   - Lista de presentaciones realizadas.

   
   ![Lista de presentaciones](https://github.com/NoeWil/presentation-maker/assets/98726139/443cf185-4f70-43d9-a725-69e1080564c1)
   
   - Visualizar presentaciones de la lista de presentaciones.

   
   ![Visualizar presentaciones](https://github.com/NoeWil/presentation-maker/assets/98726139/5d348e32-feb7-4284-b351-e55c26fad337)

   - Visualizar presentación en pantalla completa.
   
   ![Visualizar completa](https://github.com/NoeWil/presentation-maker/assets/98726139/e591705b-e6b5-4eb0-b672-6916d334f675)

5. **Registro de usuarios:**
   - Espectador/Administrador.

   ![Espectador - Administrador](https://github.com/NoeWil/presentation-maker/assets/98726139/fd6eb9cd-444b-4708-a859-ef1d261bdd34)

   ![Admin](https://github.com/NoeWil/presentation-maker/assets/98726139/43096d18-70de-4bc3-9bf0-6d3684cba677)

   - Ejemplo de un registro de usuario espectador.

   ![Ejemplo registro](https://github.com/NoeWil/presentation-maker/assets/98726139/e040545c-59c2-4050-91a2-d5f92a358cd0)

   - Mensaje de confirmación al registrar un usuario.

   ![Confirmacion registro](https://github.com/NoeWil/presentation-maker/assets/98726139/d4e3ad91-65ad-4b3f-b200-5fe38cdec101)

   - Vista/Panel del usuario espectador.

   ![Vista panel}](https://github.com/NoeWil/presentation-maker/assets/98726139/f830f1f5-f791-4151-accc-aa4aa1998f39)

6. **Funcionalidad de cierre de sesión.**

   ![Cierre sesion](https://github.com/NoeWil/presentation-maker/assets/98726139/95d00f78-3387-4486-952e-958a25ecb77e)
