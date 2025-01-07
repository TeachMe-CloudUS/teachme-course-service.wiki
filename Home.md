# Course-service

## Autores

* González Hernández, Jairo | jaigonher1@alum.us.es 

* López Ruz, Pedro | pelopruz@alum.us.es

## Descripción

**El microservicio de cursos** se encarga de gestionar los cursos disponibles en la aplicación. Este servicio centraliza la administración de los cursos a los que los usuarios pueden inscribirse. Además, permite a los usuarios acceder a los cursos, completarlos, y obtener un certificado que valide su progreso y conocimientos adquiridos.

El course-service ofrece las siguientes funcionalidades:

1. **Listar los cursos**: Muestra a los usuarios un listado de todos los cursos disponibles en la plataforma, incluyendo detalles como el título, descripción, categoría, duración, nivel, y otros atributos clave.

2. **Obtener cursos por categoría**: Filtra y muestra cursos según su categoría específica. Esto facilita al usuario la búsqueda de cursos que se relacionen con sus intereses.

3. **Crear un curso**: El administrador puede agregar nuevos cursos a la plataforma, especificando toda la información necesaria como nombre, descripción, categoría, nivel y duración.

4. **Actualizar un curso**: Permite al administrador la modificación de ciertos campos de un determinado curso, como título, descripción, duración, nivel y categoría.

5. **Eliminar un curso**: Permite al administrador la eliminación de cursos para que no puedan ser accesibles para el usuario.

En la lógica interna del microservicio se realiza una comunicación síncrona con otros módulos de la aplicación y está diseñado para integrarse en la arquitectura general de TeachMe, contribuyendo a la experiencia del usuario a la hora de proporcionar un servicio eficiente a la hora de que los usuarios puedan acceder y consumir los cursos disponibles en la aplicación.

## Nivel de acabado y evidencias

El nivel de acabado del **Course-service** está dirigido al nivel de hasta **9 puntos**, ya que se han desarrollado tanto las funcionalidades básicas como las características avanzadas definidas en los requisitos del proyecto. A continuación, se describen los niveles de acabado alcanzados:

### Funcionalidades básicas

Se ha implementado un sistema **CRUD** completo, que permite gestionar las valoraciones de manera eficiente:

* **GET**: Permite consultar todos los cursos creados en la aplicación, así como obtener un curso específico mediante su identificador. También permite obtener un listado de cursos según la categoría especificada.

* **POST**: El administrador puede crear un nuevo curso indicando campos como nombre, descripción, categoría, duración y nivel. De manera automática se asignan los videos de youtube a ese curso.

* **UPDATE**: Permite al administrador actualizar un curso existente, ya sea para actualizar el título, descripción, categoría, duración y Level.

* **DELETE**: Permite realizar la eliminación de cursos por parte del administrador.

### Características básicas:
- Implementación de la API REST con validaciones para todas las operaciones.
- Frontend que permite hacer todas las operaciones de la API.
- Creación de contenedores Docker y despliegue en entornos productivos.
- La API es accesible en una dirección bien versionada.
- Pruebas unitarias y de integración que aseguran la correcta operación de cada componente.
- Persistencia con base de datos NoSQL mediante MongoDB Atlas.
- Validación de campos antes de almacenar en base de datos.
- Integración continua configurada mediante GitHub Actions para automatizar pruebas y despliegues.
- Health Check configurado para monitorizar el estado del servicio.

### Características avanzadas:
- Implementar un frontend con rutas y navegación
- Implementar cachés
- Consumir API externa (Youtube API)
- Implementar el patrón "Circuit breaker"
- Implementar un mecanismo de autenticación y autorización basado en JWT

_La justificación tanto de las características básicas como avanzadas del microservicio se mostrarán posteriormente en el documento._

### Justificación funcionalidades básicas del microservicio

#### Definir entidad Curso
- En el fichero [Course.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/model/Course.java) se define la entidad Curso, que incluye los atributos necesarios para representar un curso de manera detallada. Estos atributos son: el nombre, la descripción, y la categoría del curso, con sus respectivas validaciones; además de la fecha de creación y modificación del curso, su duración, nivel, lista de videos y, finalmente, su valoración.

<div align="center">
<img src="https://github.com/user-attachments/assets/293e8ad9-02ee-44ee-b76e-9480b1e9e9be" width="600" />
</div>


En el archivo [level.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/model/Level.java) se define una enumeración que establece los valores posibles para el atributo nivel del curso, los cuales son: beginner (principiante), advanced (avanzado) y professional (profesional).

<div align="center">
<img src="https://github.com/user-attachments/assets/0badd6a4-2b01-425f-83f6-bdf9e5af50c6" width="600" />
</div>

Por último, en [Video.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/model/Video.java) se define la entidad Video, que incluye los campos que componen un video dentro del curso, tales como: ID, titulo, descripción y URL.

<div align="center">
<img src="https://github.com/user-attachments/assets/700c266b-00b1-46de-8a1e-6c63afef9906" width="600" />
</div>

#### Funcionalidad 1: Listar Cursos
Este requisito consiste en devolver todos los cursos creados.

<div align="center">
<img src="https://github.com/user-attachments/assets/37a17307-e599-4f54-a5a5-110c053ea2b4" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite obtener todos los cursos al ejecutar "getAllCourse" el cual es una función del servicio CourseService alojado en [CourseService](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CourseService.java).

En la imagen siguiente se muestra cómo luciría esta funcionalidad integrada en la interfaz de usuario desde la perspectiva de un usuario estudiante.

<div align="center">
<img src="https://github.com/user-attachments/assets/21c53e40-00da-4399-bfa3-044cf01d55d9" width="600" />
</div>

#### Funcionalidad 2: Listar Cursos por ID
Este requisito consiste en devolver el curso cuyo id corresponda al pasado por parámetro.

<div align="center">
<img src="https://github.com/user-attachments/assets/d552fd3a-fd5e-42c5-836f-15869b59241b" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite obtener el curso al ejecutar "getCourseByID" el cual es una función del servicio CourseService alojado en [CourseService](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CourseService.java).

#### Funcionalidad 3: Listar Cursos por Categoria
Este requisito consiste en devolver los cursos cuya categoría corresponda al pasado por parámetro.

<div align="center">
<img src="https://github.com/user-attachments/assets/6306421f-3ba9-43f0-8450-f89dce04416a" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [CourseController.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite obtener el curso al ejecutar "getCourseByCategory" el cual es una función del servicio CourseService alojado en [CourseService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CourseService.java).

<div align="center">
<img src="https://github.com/user-attachments/assets/801e13bd-99ee-4018-8537-e2a419df26f4" width="600" />
</div>

#### Funcionalidad 4: Crear Cursos
Este requisito establece la necesidad de permitir la creación de nuevos cursos, asegurándose de que únicamente los administradores estén autorizados para realizar esta acción.

<div align="center">
<img src="https://github.com/user-attachments/assets/9d3685f8-c24a-478b-bf2a-32f16466847f" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite crear un curso si el usuario es administrador. Para ello en primer lugar elimina los espacios del token jwt pasado por parámetro y obtine el userid llamando al método extractUserId en la carpeta [/courservice/service/Userservice.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/UserService.java)

<div align="center">
<img src="https://github.com/user-attachments/assets/d2863a04-e026-4a7c-bf52-82b4658e21e3" width="600" />
</div>

En este método comprueba de nuevo que el formato del token sea correcto, posteriormente descodifica el token y a partir del payload obtiene el userId
Tras esto se llama a la función getUserRoleById en [/courservice/service/Userservice.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/UserService.java) donde obtenemos el rol del usuario obtenido.

<div align="center">
<img src="https://github.com/user-attachments/assets/5b4020ce-1b51-4a3e-b5ac-c573d8ebbb15" width="600" />
</div>

El método realiza una consulta al microservicio de autenticación al método que devuelve el rol del usuario.
Si obtenemos el rol, el controlador comprueba que dicho rol es del administrador y procedemos a realizar la consulta de videos a través de la función searchVideos en [Videoservice](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/VideoService.java).

<div align="center">
<img src="https://github.com/user-attachments/assets/80d61c22-3e02-4346-95ac-89ea884df7a3" width="600" />
</div>

En este método se realiza una llamada a la API de Youtube para obtener los videos asociados a la descripción pasada por parámetro. Además como se puede observar, se ha implementado una cache para que si se realiza posteriormente una consulta de videos con una descripción relacionada ponga esos videos antes de llamar a la API.

Si la llamada ha sido exitosa se obtiene los video y se guarda el cursos con los atributos correctos.

Si durante la ejecución de este método se produce un fallo, el patrón Circuit breaker entrará en acción devolviendo el mensaje de error necesario.

En la interfaz de usuario, en la ventana de cursos se encuentra un botón en la parte superior derecha que, al ser presionado, abre una ventana modal para realizar la creación de un nuevo curso.

<div align="center">
<img src="https://github.com/user-attachments/assets/49ad3fce-aa84-4a2c-a373-34d1f0d8ff43" height="200" />
</div>
<div align="center">
<img src="https://github.com/user-attachments/assets/7b7629df-06d2-4615-a00b-fa90dc6bbdcb" width="400" />
</div>


#### Funcionalidad 5: Actualizar Cursos
Este requisito consiste en actualizar cursos comprobando que sea el administrador el que lo haga dado un ID.

<div align="center">
<img src="https://github.com/user-attachments/assets/2f6b0387-2896-4b6b-ba90-4e07912f96ac" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [/controller/CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite actualizar un curso si el usuario es administrador. El flujo es el mismo al de crear un curso donde se llama a los métodos para obtener el id de usurio y posteriormente obtener el rol y comprobar que es administrador.
Si es administrador actualiza el curso con los atributos correctos.

En la interfaz de usuario, cada curso cuenta con un botón que, al ser presionado, abre una ventana modal para realizar actualizaciones si es necesario.
<div align="center">
<img src="https://github.com/user-attachments/assets/898b04b7-9b55-4872-b729-87eee743d16a"/>
</div>
<div align="center">
<img src="https://github.com/user-attachments/assets/0c615e45-dc5c-4355-8b8e-f0519b181244" width="400" />
</div>

#### Funcionalidad 6: Actualizar valoración
Este requisito actualiza el atributo de valoración del curso cuyo id sea igual del parámetro de entrada. Esta funcionalidad es llamada por el microservicio de Rating a la hora de que cuando se publiquen nuevos ratings se actualicen de forma automática en el curso.

<div align="center">
<img src="https://github.com/user-attachments/assets/60423d02-69c4-4fe8-806c-9ac7ce5fd994" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [/controller/CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite actualizar la valoración de un curso. Este método está pensado para ser utilizado por el microservicio de Rating.

#### Funcionalidad 7: Eliminar Cursos
Este requisito consiste en eliminar cursos comprobando que sea el administrador el que lo haga dado un ID.

<div align="center">
<img src="https://github.com/user-attachments/assets/b9688b86-d279-4f7d-bab9-dca6b005a908" width="600" />
</div>

Esta imagen corresponde al método del controlador en la carpeta [/controller/CourseController](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que permite eliminar un curso si el usuario es administrador. El flujo es el mismo al de crear un curso donde se llama a los métodos para obtener el id de usuario y posteriormente obtener el rol y comprobar que es administrador.
Si es administrador elimina el cursos con los atributos correctos.

### Características básicas del microservicio

#### La API debe tener un mecanismo de autenticación

Se emplea un token que se valida mediante la API Gateway. A partir de este token, se obtiene el userId utilizando el método extractUserId(String token) localizado en el archivo [UserService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/UserService.java). 
Con el userId extraído, se realizan verificaciones de seguridad para asegurar que unicamente el administrador sea que ejecuta las operaciones PUT, POST o DELETE .

#### Debe estar desplegado y ser accesible desde la nube

Nuestro servicio ha sido desplegado utilizando Microsoft Dev Box, servicio de Azure para entornos de desarrollo que garantiza un rendimiento óptimo, escalabilidad y seguridad.

#### La API debe ser accesible en una dirección bien versionada
La dirección del recurso es `/api/v1/courses`.

#### Se debe tener una documentación de todas las operaciones de la API incluyendo las posibles peticiones y las respuestas recibidas. 

Se ha implementado Swagger para este propósito. Dado que se trata de uno de los requisitos avanzados, su evidencia puede verse en la siguiente URL:
http://localhost:8081/swagger-ui/index.html#/.

En el frontend se encuentra la llamada en `\src\pages\Swagger.tsx`. Asimismo, es accesible desde el botón agregado en frontend, visualizándose de la siguiente manera:

<div align="center">
<img src="https://github.com/user-attachments/assets/8002eb03-fe8c-4335-a3e0-645e55ee4b0f" width="600" />
</div>

#### Debe tener persistencia utilizando MongoDB u otra base de datos no SQL

Se ha utilizado MongoDB Atlas como base de datos.

<div align="center">
<img src="https://github.com/user-attachments/assets/87a3e4ef-2c76-4b7a-b905-fbe72f634d0f" width="600" />
</div>

#### Deben validarse los datos antes de almacenarlos en la base de datos

Para garantizar la integridad y consistencia de los datos, hemos utilizado los paquetes de **Jakarta Validation** para definir y aplicar las reglas de negocio directamente en las entidades del modelo. De este modo, nuestro servicio se asegura que los datos cumplen con los requisitos antes de proceder con su almacenamiento.

<div align="center">
<img src="https://github.com/user-attachments/assets/d14cbe28-e373-4adb-8e15-c065c7815521" width="600" />
</div>

En nuestro caso hemos establecido que tanto el nombre, descripción, categoría, duración y nivel sean obligatorios. Además tanto para el Name y la Descripción hemos limitado su numero de caracteres. Esto se puede ver en [/model/Course.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/Dockerfile)

Por otro lado, para comprobar que los datos introduccidos en el controller sean validos hemos utilizado la anotación @Valid que proporciona jakarta que devuelve una excepción si los datos introducidos no cumple con las reglas anteriores.

<div align="center">
<img src="https://github.com/user-attachments/assets/09afc4c8-9fd2-4e23-96b9-72ebe8428462" width="600" />
</div>

Esta imagen en un ejemplo de la utilización del el @Valid en el método de actualización de cursos del controller.

También hemos especificado dentro del service de creación de cursos, la comprobación de que un curso no se pueda crear si hay otro con el mismo nombre.

<div align="center">
<img src="https://github.com/user-attachments/assets/5afe36f6-1d2e-4f0c-82b7-626c2ee3c6b1" width="600" />
</div>

#### Se debe utilizar gestión del código fuente y mecanismos de integración continua
Para la gestión del código, se ha hecho uso de un repositorio de github: **Teachme-CloudUS/teachme-course-service**. Además, se utiliza una estructura de ramas basada en GitFlow, que incluye las siguientes ramas: main, hotfix, release, develop y feat.

<div align="center">
<img src="https://github.com/user-attachments/assets/a7c336a9-c420-4b42-a1c4-26091df89a23" width="600" />
</div>

Además, se emplea GitHub Actions para implementar la integración continua. Esto está configurado en la carpeta .github/workflows, donde se encuentran dos archivos: ci.yml.

#### Debe haber definida una imagen Docker del proyecto 

En la raíz del proyecto se encuentra un archivo llamado [Dockerfile](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/Dockerfile). Este archivo de texto contiene una serie de instrucciones que Docker sigue para crear una imagen. Estas instrucciones definen el entorno necesario, las dependencias requeridas y los pasos específicos para ensamblar y configurar la aplicación dentro de un contenedor.

<div align="center">
<img src="https://github.com/user-attachments/assets/13230b3b-f6b2-4ccb-b73e-9ac560d50e42" width="300" />
</div>
<div align="center">
<img src="https://github.com/user-attachments/assets/5045c479-0c33-40cb-9987-2657451c208f" width="500" />
</div>

#### Pruebas de Componente para el Código del Backend

Para asegurar la calidad y el correcto funcionamiento del código del backend, hemos implementado pruebas de componente. Estas pruebas se encuentran en las siguientes clases de pruebas unitarias: [CourseComponentTest.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/test/java/us/cloud/teachme/courseservice/CourseComponentTest.java) y
[CourseserviceApplicationTests.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/test/java/us/cloud/teachme/courseservice/CourseserviceApplicationTests.java).
En estas clases, hemos definido diversos métodos de prueba para verificar el comportamiento de las clases implementadas en diferentes escenarios, tanto positivos como negativos. Estas pruebas aseguran que cada componente del sistema funcione correctamente y maneje adecuadamente los casos de uso esperados y los errores.

<div align="center">
<img src="https://github.com/user-attachments/assets/e11dbaf1-182a-4f44-bd3e-ff26556abbfb" width="500" />
</div>

#### Pruebas de integración con la base de datos

El archivo [CourseServiceIntegrationTest.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/test/java/us/cloud/teachme/courseservice/CourseServiceIntegrationTest.java) se encuentra implementada las pruebas de integración que verifica el comportamiento del servicio de cursos en un entorno de prueba. Utiliza Testcontainers para proporcionar una instancia de MongoDB en contenedores, lo que permite realizar pruebas de integración con una base de datos real sin afectar la base de datos de producción. La clase está anotada con `@SpringBootTest` para cargar el contexto completo de la aplicación y `@ActiveProfiles("test")` para utilizar el perfil de configuración de pruebas. Se inyecta el repositorio de cursos (CourseRepository) para interactuar con la base de datos durante las pruebas. 

En resumen, la clase contiene varios métodos de prueba que validan la creación, actualización, eliminación y búsqueda de cursos, asegurando que las operaciones de persistencia funcionen correctamente.

<div align="center">
<img src="https://github.com/user-attachments/assets/eb53a370-13c0-4dbd-b943-8ce30eb1766c" width="500" />
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/fe79cc34-9251-45c0-accf-affb2601bd26" width="500" />
</div>

## Características avanzadas del microservicios

### Implementar un frontend con rutas y navegación

En el archivo [routes.ts](https://github.com/TeachMe-CloudUS/teachme-frontend/blob/main/src/constants/routes.ts) hemos definido las rutas de la aplicación utilizando un enumerado llamado [AppRoute]. Este enumerado contiene todas las rutas importantes de la aplicación relacionada con nuestro microservicio de cursos, como la lista de cursos, los detalles de un curso específico, y más.

<div align="center">
<img src="https://github.com/user-attachments/assets/3433864f-dc51-4a64-a883-6c940db52d8d" width="300" />
</div>

En el caso del microservicio de cursos, /courses, se relaciona con la siguiente vista de la interfaz de usuario:
<div align="center">
<img src="https://github.com/user-attachments/assets/bac7bfa3-476a-466a-bcb3-f78a22478bbe" />
</div>


En el archivo [App.tsx](https://github.com/TeachMe-CloudUS/teachme-frontend/blob/main/src/App.tsx), hemos configurado las rutas utilizando React Router. Cada ruta está protegida por un componente ProtectedRoute que asegura que solo los usuarios autenticados puedan acceder a ciertas páginas, como las páginas de los cursos.

<div align="center">
<img src="https://github.com/user-attachments/assets/4408c080-542c-4702-9a95-ebb2ea284d7b" width="600" />
</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/45124332-4ea1-42da-ab4d-f6cb32d5b482" width="600" />
</div>


### Implementar cachés

Hemos implementado un sistema de caché en nuestro servicio para mejorar el rendimiento y reducir la carga en la API externa de Youtube, cuando se realiza un update de cursos y se modifica algun atributo asociado. Para dicha implementación, hemos utilizado Caffeine, una biblioteca de caché en memoria para Java para la gestión de la caché. 
Esta implementación se puede encontrar en los archivos [VideoService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/VideoService.java) y [CacheInspector.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/CacheInspector.java), ubicados en el directorio src/main/java/service.


En VideoService.java hemos usado la anotación @Cacheable de Spring en un método llamado searchVideo de modo que nos permite almacenar en caché los resultados de las búsquedas de videos. 

<div align="center">
<img src="https://github.com/user-attachments/assets/c0fae90e-1ca9-450c-8743-66cd20ef29d1" width="600" />
</div>

Además, la caché se identifica con el nombre "videosCache" y utiliza el término de búsqueda como clave para asegurar que las búsquedas repetidas con el mismo término se sirvan desde la caché. Con esto se reduce el número de solicitudes a la API de Youtube lo que produce una mejora del rendimiento.

<div align="center">
<img src="https://github.com/user-attachments/assets/addb8114-88c6-4283-a628-e34cd59e94f5" width="600" />
</div>

Por otro lado, en el archivo CacheInspector.java hemos implementado un servicio que permite inspeccionar el contenido de las cachés. Este servicio utiliza CacheManager para acceder a las cachés configuradas en la aplicación.

<div align="center">
<img src="https://github.com/user-attachments/assets/388e9ca8-4c01-413c-a978-ca1467793225" width="600" />
</div>

A continuación, se muestra una imagen extraída de Postman donde se muestra el resultado de ejecutar la función que inspeccione los videos que se encuentran dento de la caché.

<div align="center">
<img src="https://github.com/user-attachments/assets/388e9ca8-4c01-413c-a978-ca1467793225" width="600" />
</div>

### Consumir API externa

Hemos implementado el consumo de una API externa, que en nuestro caso ha sido la **API de YouTube**, para buscar y obtener videos relacionados con cada curso. Esta implementación se encuentra en el archivo  [VideoService.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service/VideoService.java), ubicado en el directorio [service](https://github.com/TeachMe-CloudUS/teachme-course-service/tree/main/courseservice/src/main/java/us/cloud/teachme/courseservice/service).

En el archivo VideoService, hemos utilizado WebClient de Spring para realizar solicitudes HTTP a la API de YouTube. Para ello, el WebClient se configura con la base URL de la API de YouTube (https://www.googleapis.com/youtube/v3) y se inyecta mediante el constructor de la clase VideoService.
Dicha clave de la API de YouTube se obtiene de las propiedades de la aplicación mediante la anotación @Value("${youtube.api.key}").

<div align="center">
<img src="https://github.com/user-attachments/assets/52467c05-9f1e-4786-9e79-33389a193111" width="600" />
</div>

De esta manera, aseguramos que cada curso cuente con una colección de 10 videos de YouTube relacionados con su temática, disponibles para que los estudiantes los visualicen al acceder al curso.

<div align="center">
<img src="https://github.com/user-attachments/assets/a4b5d2b0-02a7-4ccd-86a8-403e0c4edf29" width="600" />
</div>

### Implementar el patrón "Circuit breaker"
Para la implementación del Circuit breaker hemos hecho uso de paquete **resilence4j**, aplicado sobre el método de creación de cursos, para que actue en el caso de que la API de Youtube deje de funcionar. En primer lugar hemos especificado los atributos necesarios para configurarlo, desde el tiempo de ejecución del circuit breaker hasta el número de llamadas necesarias para su ejecución.

<div align="center">
<img src="https://github.com/user-attachments/assets/9f006d9f-569c-4660-bac0-452670544aa1" width="600" />
</div>

Posteriormente se añade el @CircuitBreaker, como hemos visto anteriormente, en el controlador de creación de cursos y se añade el controllerFlashback dentro de [/controller/CourseController.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java), que en caso de activarse el circuit breaker aparecerá en pantalla un error indicando la activación del mismo y el motivo.

<div align="center">
<img src="https://github.com/user-attachments/assets/55d350f0-defb-42a2-b4f6-4f943e05b551" width="600" />
</div>

### Implementar un mecanismo de autenticación y autorización basado en JWT

Para la implementación del mecanismo de autenticación y autorización basado en JWT, hemos seguido el sistema utilizado en la creación, actualización y eliminación de cursos visto anteriormente. La idea es restringir el acceso a usuarios cuyo rol no sea administrador. Para ello, realizamos un método para obtener el id del usuario autenticado, que esta encapsulado en el token JWT pasado por parámetro. Una vez obtenido el id, haciendo uso de otro método obtenemos la información del usuario, de donde obtenemos su rol. Si dicho rol es ADMIN se le permite realizar la acción y si no lo es se deniega.
La implementación de este mecanismo se puede ver en [/controller/CourseController.java](https://github.com/TeachMe-CloudUS/teachme-course-service/blob/main/courseservice/src/main/java/us/cloud/teachme/courseservice/controller/CourseController.java)

<div align="center">
<img src="https://github.com/user-attachments/assets/e0054517-66a9-4ade-97cb-93c6cc9a67dc" width="600" />
</div>

## Análisis de Esfuerzos
Para el análisis de esfuerzos, se ha elaborado a partir de los registros de Clockify, se detallan las horas dedicadas al desarrollo del proyecto. Se incluye un desglose de las principales actividades realizadas y el tiempo asignado a cada una.

A continuación, se proporciona el enlace directo al proyecto en Clockify:

https://app.clockify.me/shared/677d15ea385de95e563df8cc

## Aclaraciones de análisis de esfuerzos

Destacar que la mayoría de las funcionalidades del microservicio han sido desarrolladas en colaboración por ambos integrantes del equipo. Como resultado, muchos de los commits pueden estar atribuidos a uno u otro miembro del equipo, pero todos los cambios fueron implementados conjuntamente.

