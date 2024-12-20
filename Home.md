# Informe de Proyecto

## Nivel de Acabado
Nuestra aplicación consta de nivel básico de microservicio con todas las tareas que esta incluia, desde definir la api con sus validaciones, al despliegue, imagen docker y test.
Por otro lado, respecto a las caracteristicas del microservicio avanzado se ha llevado a cabo:
- Implementar un frontend con rutas y navegación. 
- Implementar pruebas en la interfaz del usuario.
- Implementar caché para que guarde los videos que busca para añadirlos al curso, por si se crea un curso el cual sea tenga un video en común.
- Consumir API externa en nuestro caso la de Youtube
- Implementar patrón circuit breaker, aplicado cuando se crea un curso, debido a que el método llama a la API de Youtube y mediante este patrón controlamos que si falla la API los usuarios no sigan mandado peticiones.


---

## Descripción de la Aplicación

## Descomposición en Microservicios

### Microservicios Identificados
- **Microservicio de Certificación:** certifica que un estudiante a realizado un curso.
- **Microservicio de Foro:** Foro en el cual los estudiantes pueden hablar.
- **Microservicio de Cursos:** Gestión de cursos.(Implementado por nosotros)
- **Microservicio de Estudiantes:** Gestión de los estudiantes.
- **Microservicio de Valoración:** Permite a los estudiantes valorar los cursos.


## Customer Agreement
Incluya el acuerdo del cliente, especificando los requisitos y criterios de aceptación de la aplicación.

---

## Descripción del API REST del Microservicio

---

## Justificación de los Requisitos del Microservicio
Por cada requisito del microservicio, justifique cómo se ha conseguido, indicando detalles sobre el código y su ubicación:

### Requisito 1: Listar Cursos
- Este requisisto consiste en devolver todos los cursos creados.
(Foto servicio)
(Foto Controlador)

### Requisito 1: Listar Cursos
- Este requisisto consiste en devolver todos los cursos creados.
(Foto servicio)
(Foto Controlador)

### Requisito 1: Listar Cursos
- Este requisisto consiste en devolver todos los cursos creados.
(Foto servicio)
(Foto Controlador)

### Requisito 2: Listar Cursos por Categoria
- Este requisisto consiste en devolver todos los cursos que tienen una categoria en común dado un parámetro categoria.
(Foto servicio)
(Foto Controlador)

### Requisito 3: Crear Cursos
- Este requisisto consiste crear cursos comprobando que sea el administrador el que lo haga.
(Foto servicio)
(Foto Controlador)

### Requisito 4: Actualizar Cursos
- Este requisisto consiste en actualizar cursos comprobando que sea el administrador el que lo haga.
(Foto servicio)
(Foto Controlador)

### Requisito 5: Actualizar valoración
- Este requisito actualiza el atributo de valoración del curso cuyo id sea igual del parámetro de entrada.
(Foto servicio)
(Foto Controlador)

### Requisito 6: Eliminar Cursos
- Este requisisto consiste en eliminar cursos comprobando que sea el administrador el que lo haga.
(Foto servicio)
(Foto Controlador)

## Análisis de Esfuerzos
(url del Clockfy)


