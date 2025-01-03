# Informe de Proyecto

## Nivel de Acabado
Nuestra aplicación consta de un nivel avanzado de microservicio, abarcando todas las tareas esenciales para su desarrollo y operación. A continuación se detallan los componentes y procesos clave que hemos implementado:

### Definición de API
Hemos definido una API RESTful utilizando Spring Boot, que incluye todas las rutas necesarias para interactuar con los recursos del servicio. Cada endpoint está documentado y validado para asegurar la integridad de los datos que se reciben y se envían.

### Validaciones
Implementamos validaciones en los controladores y servicios para garantizar que los datos de entrada cumplan con los requisitos esperados. Para ello, hemos utilizado anotaciones de validación de Spring y Hibernate Validator para asegurar que los datos sean correctos antes de procesarlos.

### Imagen Docker
Se ha llevado a cabo la creación de una imagen Docker de nuestra aplicación, lo que facilita su despliegue en cualquier entorno que soporte contenedores. Dicha imagen Docker incluye todas las dependencias necesarias para su arranque.

### Test
Se han realizado pruebasde componente para asegurar que cada servicio de la aplicación funcione correctamente. Utilizamos frameworks de prueba como JUnit y Mockito para escribir y ejecutar nuestras pruebas. Además, hemos configurado pipelines de CI/CD para ejecutar las pruebas automáticamente en cada commit, asegurando que cualquier cambio en el código no rompa la funcionalidad existente.

Por otro lado, respecto a las características del microservicio avanzado se ha llevado a cabo:
- Implementar un frontend con rutas y navegación. 
- Implementar caché para que guarde los videos que busca para añadirlos al curso, por si se crea un curso el cual sea tenga un video en común.
- Consumir API externa en nuestro caso la de Youtube
- Implementar patrón circuit breaker, aplicado cuando se crea un curso, debido a que el método llama a la API de Youtube y mediante este patrón controlamos que, si falla la API, los usuarios no sigan mandado peticiones.
-Implementar un método de autenticación y autorización para comprobar que el usuario que realice nuestras peticiones sea administrador a través del token jwt, comprobando para ello si el rol es 'ADMIN'.

La justificación y explicación más en detalle de dichas características se encuentra más abajo en el apartado "Justificación de los Requisitos del Microservicio".
---

## Descripción de la Aplicación
La descripción de nuestro microservicio esta disponible en swagger: http://localhost:8081/swagger-ui/index.html#/
## Descomposición en Microservicios


### Microservicios Identificados
- **Microservicio de Certificación:** certifica que un estudiante a realizado un curso.
- **Microservicio de Foro:** Foro en el cual los estudiantes pueden hablar.
- **Microservicio de Cursos:** Gestión de cursos que ofrece la aplicación(Implementado por nosotros)
- **Microservicio de Estudiantes:** Gestión de los estudiantes logueados en la aplicación.
- **Microservicio de Valoración:** Permite a los estudiantes valorar los cursos.


## Customer Agreement
Incluye el acuerdo del cliente, especificando los requisitos y criterios de aceptación de la aplicación.

---

## Descripción del API REST del Microservicio
La descripción de nuestro microservicio esta disponible en swagger: http://localhost:8081/swagger-ui/index.html#/
---

## Justificación de los Requisitos del Microservicio

### Funcionalidades básicas

#### Requisito 1: Entidad Curso
- Definir la entidad curso con los atributos necesarios:

![image](https://github.com/user-attachments/assets/293e8ad9-02ee-44ee-b76e-9480b1e9e9be)
Este consta del nombre, descripción y categoria del curso con sus validaciones correspondientes, la fecha de creación y modificación, la duración, el nivel del mismo distinguiendose beginner, advance y professional, la lista de videos asociada a cada video donde se establece el titulo, descripción y url y finalmente la valoración.

#### Requisito 1: Listar Cursos
Este requisisto consiste en devolver todos los cursos creados.

![image](https://github.com/user-attachments/assets/37a17307-e599-4f54-a5a5-110c053ea2b4)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite obtener todos los cursos al ejecutar "getAllCourse" el cual es una función del servicio CourseService alojado en courseservice/src/main/java/us/cloud/teachme/courservice/service/CourseService

#### Requisito 2: Listar Cursos por ID
Este requisito consiste en devolver el curso cuyo id corresponda al pasado por parámetro.

![image](https://github.com/user-attachments/assets/d552fd3a-fd5e-42c5-836f-15869b59241b)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite obtener el curso al ejecutar "getCourseByID" el cual es una función del servicio CourseService alojado en courseservice/src/main/java/us/cloud/teachme/courservice/service/CourseService

#### Requisito 3: Listar Cursos por Categoria
Este requisito consiste en devolver los cursos cuya categoría corresponda al pasado por parámetro.
![image](https://github.com/user-attachments/assets/6306421f-3ba9-43f0-8450-f89dce04416a)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite obtener el curso al ejecutar "getCourseByCategory" el cual es una función del servicio CourseService alojado en courseservice/src/main/java/us/cloud/teachme/courservice/service/CourseService.

#### Requisito 4: Crear Cursos
Este requisito establece la necesidad de permitir la creación de nuevos cursos, asegurándose de que únicamente los administradores estén autorizados para realizar esta acción.

![image](https://github.com/user-attachments/assets/9d3685f8-c24a-478b-bf2a-32f16466847f)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite crear un curso si el usuario es administrador. Para ello en primer lugar elimina los espacios del token jwt pasado por parámetro y obtine el userid llamando al método extractUserId en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/service/Userservice
![image](https://github.com/user-attachments/assets/d2863a04-e026-4a7c-bf52-82b4658e21e3)

En este método comprueba de nuevo que el formato del token sea correcto, posteriormente descodifica el token y a partir del payload obtiene el userId
Tras esto se llama a la función getUserRoleById en courseservice/src/main/java/us/cloud/teachme/courservice/service/Userservice donde obtnemos el rol del usuario obtenido.
![image](https://github.com/user-attachments/assets/5b4020ce-1b51-4a3e-b5ac-c573d8ebbb15)

El método realiza una consulta al microservicio de autenticacion al método que devuelve el rol del usuario.
Si obtenemos el rol, en el controlador se comprueba que dicho rol es del administrador y procedemos a realizar la consulta de videos a través de la función searchVideos en courseservice/src/main/java/us/cloud/teachme/courservice/service/Videoservice.
![image](https://github.com/user-attachments/assets/80d61c22-3e02-4346-95ac-89ea884df7a3)

En este método se realiza una llamada a la API de Youtube para obtener los videos asociados a la descripción pasada por parámetro. Además como se puede observar, se ha implementado una cache para que si se realiza posteriormente una consulta de videos con una descripción relacionada ponga esos videos antes de llamar a la API.

Si la llamada ha sido exitosa se obtine los video y se guarda el cursos con los atributos correctos.

Si durante la ejecución de este método se produce un fallo, el patron circuit breaker entrará en acción devolviendo el mensaje de error necesario.

#### Requisito 4: Actualizar Cursos
Este requisisto consiste en actualizar cursos comprobando que sea el administrador el que lo haga dado un ID.
![image](https://github.com/user-attachments/assets/2f6b0387-2896-4b6b-ba90-4e07912f96ac)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite actualizar un curso si el usuario es administrador. El flujo es el mismo al de crear un curso donde se llama a los métodos para obtener el id de usurio y posteriormente obtener el rol y comprobar que es administrador.
Si es administrador actualiza el curso con los atributos correctos.

#### Requisito 5: Actualizar valoración
Este requisito actualiza el atributo de valoración del curso cuyo id sea igual del parámetro de entrada.
![image](https://github.com/user-attachments/assets/60423d02-69c4-4fe8-806c-9ac7ce5fd994)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite actualizar la valoración de un curso. Este método está pensado que sea utilizado por el rating microserviceService

#### Requisito 6: Eliminar Cursos
Este requisito consiste en eliminar cursos comprobando que sea el administrador el que lo haga dado un ID.

![image](https://github.com/user-attachments/assets/b9688b86-d279-4f7d-bab9-dca6b005a908)

Esta imagen corresponde al método del controlador en la carpeta courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que permite eliminar un curso si el usuario es administrador. El flujo es el mismo al de crear un curso donde se llama a los métodos para obtener el id de usurio y posteriormente obtener el rol y comprobar que es administrador.
Si es administrador elimina el cursos con los atributos correctos.

### Implementar un frontend con rutas y navegación

En el archivo [routes.ts], ubicado en [routes.ts], hemos definido las rutas de la aplicación utilizando un enumerado llamado [AppRoute]. Este enumerado contiene todas las rutas importantes de la aplicación relacionada con nuestro microservicio de cursos, como la lista de cursos, los detalles de un curso específico, y más.

![image](https://github.com/user-attachments/assets/3433864f-dc51-4a64-a883-6c940db52d8d)

En el archivo App.tsx, hemos configurado las rutas utilizando React Router. Cada ruta está protegida por un componente ProtectedRoute que asegura que solo los usuarios autenticados puedan acceder a ciertas páginas, como las páginas de los cursos.

![image](https://github.com/user-attachments/assets/4408c080-542c-4702-9a95-ebb2ea284d7b)

### Implementar cachés

Hemos implementado un sistema de caché en nuestro servicio para mejorar el rendimiento y reducir la carga en las API externa de Youtube. Para dicha implementación, hemos utilizado Caffeine, una biblioteca de caché en memoria para Java para la gestión de la caché. 
Esta implementación se puede encontrar en los archivos VideoService.java y CacheInspector.java, ubicados en el directorio /src/main/java/service.

En VideoService.java hemos usado la anotación @Cacheable de Spring en un método llamado searchVideo de modo que nos permite almacenar en caché los resultados de las búsquedas de videos. 

![image](https://github.com/user-attachments/assets/c0fae90e-1ca9-450c-8743-66cd20ef29d1)

Además, la caché se identifica con el nombre "videosCache" y utiliza el término de búsqueda como clave para asegurar que las búsquedas repetidas con el mismo término se sirvan desde la caché. Con esto se reduce el número de solicitudes a la API de Youtube lo que produce una mejora del rendimiento.

![image](https://github.com/user-attachments/assets/addb8114-88c6-4283-a628-e34cd59e94f5)

Por otro lado, en el archivo CacheInspector.java hemos implementado un servicio que permite inspeccionar el contenido de las cachés. Este servicio utiliza CacheManager para acceder a las cachés configuradas en la aplicación.

![image](https://github.com/user-attachments/assets/388e9ca8-4c01-413c-a978-ca1467793225)

### Consumir API externa
Hemos implementado el consumo de una API externa, que en nuestro caso ha sido la API de YouTube, para buscar y obtener videos relacionados con cada curso. Esta implementación se encuentra en el archivo [VideoService.java], ubicado en el directorio [service].

En el archivo [VideoService.java], hemos utilizado WebClient de Spring para realizar solicitudes HTTP a la API de YouTube. Para ello, el WebClient se configura con la base URL de la API de YouTube (https://www.googleapis.com/youtube/v3) y se inyecta mediante el constructor de la clase [VideoService].
Dicha clave de la API de YouTube se obtiene de las propiedades de la aplicación mediante la anotación @Value("${youtube.api.key}").

![image](https://github.com/user-attachments/assets/52467c05-9f1e-4786-9e79-33389a193111)

### Implementar el patrón "Circuit breaker"
Para la implementación del Circuit breaker hemos hecho uso de paquete resilence4j, aplicado sobre el método de creación de cursos, para que actue en el caso de que la API de Youtube deje de funcionar. En primer lugar hemos especificado los atributos necesarios para configurarlo, desde el tiempo de ejecución del circuit breaker hasta el número de llamadas necesarias para su ejecución.

![image](https://github.com/user-attachments/assets/9f006d9f-569c-4660-bac0-452670544aa1)

Posteriormente se añade el @CircuitBreaker, como hemos visto anteriormente, en el controlador de creación de cursos y se añade el controllerFlashback dentro de courseservice/src/main/java/us/cloud/teachme/courservice/controller/CourseController, que en caso de activarse el circuit breaker aparecerá en pantalla un error indicando la activación del mismo y el motivo.

![image](https://github.com/user-attachments/assets/55d350f0-defb-42a2-b4f6-4f943e05b551)

### Implementar un mecanismo de autenticación y autorización basado en JWT

Para la implementación del mecanismo de autenticación y autorización basado en JWT, hemos seguido el sistema utilizado en la creación, actualización y eliminación de cursos visto anteriormente. Explicandolo de nuevo de forma resumida, la idea es restringir el acceso a usuarios cuyo rol no sea administrador para ello realizamos un método para obtener el id del usuario autenticado, que esta encapsulado en el token jwt pasado por parámetro. Una vez obtenido el id, con otro método se obtine la información del usuario centrandonos en nuestro caso en el rol. Si el rol es ADMIN se le permite realizar la acción.
## Análisis de Esfuerzos
(url del Clockfy)


