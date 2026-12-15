# Evaluación técnica: Entrevista para desarrollador/a Backend con FastAPI

**Reto:** Has superado la primera fase de selección para formar parte
del equipo backend de una plataforma educativa. En esta entrevista
técnica evaluaremos tu capacidad para comprender la arquitectura de una
API, identificar responsabilidades y tomar decisiones de diseño.

**Instrucciones** - Lee cada escenario con atención y selecciona **una
sola respuesta**. - Cada pregunta tiene cuatro opciones: A, B, C y D. -
No consultes la clave de respuestas hasta terminar. - Al final
encontrarás las respuestas correctas con una breve justificación para
comparar tu desempeño.

**Candidato/a:**
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\
**Fecha:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\
**Puntuación:** \_\_\_\_\_\_ / 25

------------------------------------------------------------------------

## Fase 1. Comunicación: ¿cómo conversa el sistema?

### 1. El primer reto: conectar dos mundos

El equipo frontend necesita consultar los cursos disponibles. ¿Qué papel
cumple la API en esta comunicación?

A. Es el lugar donde se guardan físicamente todos los cursos.\
B. Es una interfaz que permite que el cliente y el backend intercambien
información mediante un contrato de comunicación.\
C. Es el lenguaje de programación que utiliza el navegador.\
D. Es una herramienta que reemplaza por completo a la base de datos.

### 2. Una solicitud con dirección

El equipo acuerda que la consulta de cursos estará disponible en
`GET /cursos`. ¿Qué representa `/cursos` en esta solicitud?

A. Una tabla de PostgreSQL.\
B. Una dirección o ruta de la API que identifica la operación o recurso
solicitado.\
C. El nombre de una clase Pydantic.\
D. Un código de estado HTTP.

### 3. El método correcto

Un usuario quiere registrar un curso nuevo enviando sus datos al
servidor. ¿Qué método HTTP es el más apropiado?

A. GET\
B. DELETE\
C. POST\
D. OPTIONS

### 4. La respuesta del servidor

El backend recibe una solicitud válida y crea un curso. ¿Qué código HTTP
expresa normalmente que el recurso fue creado correctamente?

A. 201 Created\
B. 404 Not Found\
C. 500 Internal Server Error\
D. 401 Unauthorized

------------------------------------------------------------------------

## Fase 2. Persistencia: que los datos no desaparezcan

### 5. El curso que se esfuma

Durante una demostración, el equipo guarda cursos en una lista de
Python. Todo funciona hasta que reinician el servidor y los cursos
desaparecen. ¿Cuál es la causa más probable?

A. GET elimina los datos automáticamente.\
B. Los datos estaban en la memoria del proceso y no en un almacenamiento
persistente.\
C. FastAPI no permite conservar listas.\
D. JSON no admite guardar cursos.

### 6. Elegir dónde conservar la información

La plataforma necesita conservar cursos y estudiantes incluso cuando la
API se detiene. ¿Qué solución responde mejor a esa necesidad?

A. Guardar los datos en variables globales.\
B. Enviar los datos al navegador y confiar en que permanezcan allí.\
C. Utilizar una base de datos persistente, por ejemplo PostgreSQL.\
D. Crear un endpoint adicional para cada curso.

### 7. Operaciones sobre los datos

El equipo necesita implementar las operaciones básicas para administrar
cursos: crear, consultar, actualizar y eliminar. ¿Cómo se conoce
comúnmente este conjunto de operaciones?

A. CRUD\
B. CORS\
C. ORM\
D. JWT

------------------------------------------------------------------------

## Fase 3. Validación: calidad antes de procesar

### 8. Un dato sospechoso

La API recibe este contenido para crear un curso:
`{"nombre": "", "duracion": -10}`. ¿Qué componente permite definir y
comprobar reglas sobre la estructura y los valores de los datos
recibidos?

A. APIRouter\
B. Pydantic, mediante modelos o schemas\
C. PostgreSQL por sí solo\
D. Middleware de registro

### 9. ¿Schema o modelo de base de datos?

Una compañera afirma: "El schema de Pydantic y el modelo ORM son
exactamente lo mismo". ¿Cuál es la mejor respuesta?

A. Tiene razón: ambos siempre representan la misma responsabilidad.\
B. El schema define principalmente la estructura y validación de los
datos de entrada o salida; el modelo ORM representa entidades vinculadas
a la persistencia.\
C. El schema se encarga de ejecutar consultas SQL.\
D. El modelo ORM define los métodos HTTP.

### 10. Validación no significa regla de negocio

El nombre y la duración de un curso cumplen las restricciones de
Pydantic, pero el negocio no permite registrar dos cursos con el mismo
nombre. ¿Dónde debería implementarse principalmente esa regla?

A. En la capa de servicios, coordinando la comprobación necesaria con el
acceso a datos.\
B. En el navegador del usuario exclusivamente.\
C. En el nombre del endpoint.\
D. En el middleware de CORS.

------------------------------------------------------------------------

## Fase 4. Lógica de negocio y organización

### 11. El cerebro de la operación

Al registrar una matrícula, el sistema debe verificar que el estudiante
exista, que el curso esté activo y que todavía tenga cupos. ¿Qué
componente es el lugar adecuado para coordinar estas reglas?

A. El router, concentrando toda la lógica allí.\
B. La capa de servicios (Services).\
C. El archivo `.env`.\
D. El esquema de respuesta HTTP.

### 12. Un archivo que ya no cabe

El archivo `main.py` tiene decenas de endpoints para cursos, estudiantes
y profesores. ¿Qué mecanismo de FastAPI ayuda a organizar las rutas por
módulos o funcionalidades?

A. APIRouter\
B. BaseModel\
C. SQLAlchemy Session\
D. HTTPException, exclusivamente

### 13. ¿Qué debería hacer un endpoint bien organizado?

¿Cuál de estas responsabilidades describe mejor el papel habitual de un
endpoint o función de ruta en una arquitectura por capas?

A. Concentrar todas las reglas de negocio y todas las consultas SQL.\
B. Recibir la solicitud, trabajar con los datos de entrada, delegar la
operación correspondiente y producir la respuesta HTTP.\
C. Reemplazar a PostgreSQL.\
D. Administrar directamente las credenciales de todos los usuarios.

------------------------------------------------------------------------

## Fase 5. Acceso a datos: responsabilidades bien separadas

### 14. El servicio no debería saberlo todo

El equipo quiere evitar que los servicios contengan consultas SQL y
detalles de persistencia. ¿Qué patrón o componente puede encapsular las
operaciones de acceso a datos?

A. Repository\
B. Middleware\
C. APIRouter\
D. CORS

### 15. El traductor entre objetos y tablas

El proyecto utiliza clases de Python para representar entidades y
trabajar con tablas relacionales sin escribir manualmente cada consulta
SQL. ¿Qué tecnología o enfoque está utilizando?

A. JSON\
B. ORM, por ejemplo SQLAlchemy\
C. HTTP\
D. Swagger UI

### 16. Una consulta reutilizable

Varios servicios necesitan obtener un curso por su identificador. ¿Qué
diseño favorece la reutilización y mantiene separado el acceso a datos?

A. Copiar la misma consulta en cada endpoint.\
B. Crear una operación en el repositorio que pueda ser utilizada por los
servicios.\
C. Guardar el resultado en una variable del frontend.\
D. Crear un middleware diferente para cada curso.

------------------------------------------------------------------------

## Fase 6. Componentes transversales

### 17. El curso no existe

Un cliente solicita `GET /cursos/999`, pero ese curso no está
registrado. El equipo quiere responder con un error HTTP 404 de forma
controlada. ¿Qué mecanismo puede utilizar?

A. Exception Handler o manejo de excepciones apropiado.\
B. Un modelo ORM adicional.\
C. Una variable global.\
D. Un método POST.

### 18. Un proceso para todas las solicitudes

El equipo necesita medir el tiempo de cada solicitud HTTP, sin repetir
ese código en todos los endpoints. ¿Qué componente resulta apropiado?

A. Middleware\
B. Repository\
C. Schema\
D. Modelo ORM

### 19. Compartir recursos y verificaciones

Muchos endpoints necesitan una sesión de base de datos y, más adelante,
información del usuario autenticado. ¿Qué mecanismo de FastAPI permite
proporcionar esos recursos de manera reutilizable?

A. Dependency Injection mediante `Depends`.\
B. APIRouter, sin ninguna dependencia.\
C. El método HTTP PATCH.\
D. Una respuesta JSON estática.

------------------------------------------------------------------------

## Fase 7. Seguridad y configuración

### 20. ¿Quién eres y qué puedes hacer?

Una persona inicia sesión correctamente, pero el sistema debe determinar
si puede eliminar un curso. ¿Cuál afirmación distingue correctamente los
dos conceptos?

A. Autenticación determina qué puede hacer; autorización identifica
quién es.\
B. Autenticación verifica la identidad; autorización determina qué
acciones o recursos tiene permitidos.\
C. Ambas significan exclusivamente validar JSON.\
D. Son responsabilidades exclusivas de PostgreSQL.

### 21. Un secreto que no debe publicarse

El equipo encuentra la contraseña de PostgreSQL escrita directamente en
el código fuente. ¿Qué práctica es más adecuada?

A. Publicarla en el repositorio para que todo el equipo la conozca.\
B. Guardarla en una variable global del router.\
C. Gestionar credenciales y parámetros sensibles mediante variables de
entorno y configuración segura.\
D. Enviarla en cada solicitud GET.

### 22. El acceso según el perfil

En la plataforma, los estudiantes pueden consultar cursos, los
profesores pueden administrar los propios y los administradores pueden
gestionar todos. ¿Qué mecanismo expresa esta restricción?

A. Autorización basada en roles o permisos.\
B. Serialización JSON.\
C. Persistencia en memoria.\
D. Un endpoint sin validación.

------------------------------------------------------------------------

## Fase 8. Pensamiento arquitectónico: el reto final

### 23. Sigue el recorrido de una petición

Un cliente envía `POST /cursos` con los datos de un curso. En una
arquitectura por capas, ¿qué secuencia representa mejor el recorrido
habitual?

A. Base de datos → cliente → router → schema → service.\
B. Router → validación de entrada mediante schema → service → repository
→ persistencia; después se construye la respuesta.\
C. Service → cliente → PostgreSQL → router.\
D. Middleware → base de datos → frontend, sin pasar por la lógica de la
aplicación.

### 24. Detecta el error de diseño

Un endpoint contiene validación de entrada, reglas de negocio, consultas
SQL, generación de reportes y envío de correos. ¿Cuál es el principal
problema?

A. El endpoint tiene demasiados parámetros HTTP.\
B. Se están mezclando demasiadas responsabilidades en un único
componente.\
C. FastAPI no permite enviar correos.\
D. PostgreSQL no puede almacenar cursos.

### 25. Tu recomendación como candidato/a

El equipo te pregunta por qué conviene separar routers, schemas,
services y repositories. ¿Cuál respuesta demuestra mejor criterio
arquitectónico?

A. Porque tener más carpetas hace que cualquier API sea más rápida.\
B. Porque es una obligación de FastAPI para que la aplicación arranque.\
C. Porque permite separar responsabilidades, facilitar el mantenimiento,
favorecer la reutilización y hacer más comprensible la evolución del
sistema.\
D. Porque elimina la necesidad de probar el software.

------------------------------------------------------------------------

# Clave de respuestas y retroalimentación

**¡Terminó la entrevista!** Compara tus respuestas con la clave. No te
limites a contar los aciertos: revisa también la explicación para
comprender el razonamiento arquitectónico.

  -------------------------------------------------------------------------
                      N.º           Respuesta           Justificación
  ----------------------- ----------------------------- -------------------
                        1             **B**             La API define una
                                                        interfaz de
                                                        comunicación entre
                                                        sistemas.

                        2             **B**             La ruta identifica
                                                        el recurso u
                                                        operación expuesta
                                                        por la API.

                        3             **C**             POST se utiliza
                                                        habitualmente para
                                                        crear recursos.

                        4             **A**             HTTP 201 indica que
                                                        el recurso fue
                                                        creado.

                        5             **B**             La memoria del
                                                        proceso no ofrece
                                                        persistencia tras
                                                        reiniciar la
                                                        aplicación.

                        6             **C**             PostgreSQL permite
                                                        almacenar
                                                        información de
                                                        forma persistente.

                        7             **A**             CRUD significa
                                                        Create, Read,
                                                        Update y Delete.

                        8             **B**             Pydantic permite
                                                        definir estructuras
                                                        y restricciones
                                                        para los datos.

                        9             **B**             Los schemas y los
                                                        modelos ORM tienen
                                                        responsabilidades
                                                        diferentes.

                       10             **A**             La unicidad del
                                                        curso es una regla
                                                        de negocio, aunque
                                                        también puede
                                                        reforzarse con una
                                                        restricción en la
                                                        base de datos.

                       11             **B**             El servicio
                                                        coordina las reglas
                                                        y operaciones
                                                        propias del
                                                        negocio.

                       12             **A**             APIRouter permite
                                                        modularizar y
                                                        agrupar endpoints.

                       13             **B**             El endpoint recibe
                                                        la solicitud,
                                                        delega el trabajo y
                                                        gestiona la
                                                        respuesta HTTP.

                       14             **A**             Repository
                                                        encapsula las
                                                        operaciones de
                                                        acceso a los datos.

                       15             **B**             Un ORM como
                                                        SQLAlchemy
                                                        relaciona objetos
                                                        de Python con
                                                        estructuras
                                                        relacionales.

                       16             **B**             El repositorio
                                                        permite reutilizar
                                                        las operaciones de
                                                        persistencia.

                       17             **A**             El manejo de
                                                        excepciones permite
                                                        generar respuestas
                                                        de error
                                                        controladas.

                       18             **A**             Middleware permite
                                                        ejecutar procesos
                                                        transversales en
                                                        solicitudes y
                                                        respuestas.

                       19             **A**             `Depends` permite
                                                        inyectar
                                                        dependencias y
                                                        recursos
                                                        reutilizables.

                       20             **B**             Autenticación
                                                        identifica;
                                                        autorización
                                                        determina permisos.

                       21             **C**             Las variables de
                                                        entorno y la
                                                        configuración
                                                        segura evitan
                                                        exponer
                                                        credenciales en el
                                                        código.

                       22             **A**             La autorización por
                                                        roles o permisos
                                                        restringe las
                                                        operaciones
                                                        disponibles.

                       23             **B**             Es el flujo
                                                        habitual desde la
                                                        entrada HTTP hasta
                                                        la persistencia y
                                                        la respuesta.

                       24             **B**             El endpoint
                                                        concentra
                                                        responsabilidades
                                                        que deberían
                                                        distribuirse entre
                                                        componentes.

                       25             **C**             Separar
                                                        responsabilidades
                                                        facilita el
                                                        mantenimiento y la
                                                        evolución del
                                                        software.
  -------------------------------------------------------------------------

------------------------------------------------------------------------

## Evaluación del desempeño

Utiliza esta escala para interpretar tu resultado:

  ------------------------------------------------------------------------
                      Aciertos Nivel                 Interpretación
  ---------------------------- --------------------- ---------------------
                        23--25 Excelente             Comprendes los
                                                     fundamentos
                                                     arquitectónicos y
                                                     puedes justificar
                                                     decisiones de diseño.

                        19--22 Muy bien              Tienes una buena
                                                     comprensión de los
                                                     componentes y sus
                                                     responsabilidades.

                        15--18 En desarrollo         Reconoces los
                                                     componentes, pero
                                                     debes reforzar cómo
                                                     interactúan.

                        10--14 Necesitas practicar   Conviene repasar las
                                                     necesidades que
                                                     resuelve cada
                                                     componente.

                          0--9 Primeros pasos        Necesitas reconstruir
                                                     el flujo de una API
                                                     desde la comunicación
                                                     hasta la
                                                     persistencia.
  ------------------------------------------------------------------------

## Pregunta adicional de entrevista: sin opciones

Imagina que has sido contratado/a para desarrollar la API de una
plataforma educativa.

Un estudiante intenta matricularse en un curso. El sistema debe:

-   Identificar al estudiante.
-   Verificar que tenga permiso para matricularse.
-   Comprobar que el curso exista y esté activo.
-   Verificar que haya cupos disponibles.
-   Registrar la matrícula en PostgreSQL.
-   Devolver una respuesta clara al cliente.

**Explica qué componentes arquitectónicos participarían en esta
operación, qué responsabilidad tendría cada uno y en qué orden
colaborarían.**

No basta con nombrar los componentes: debes justificar por qué
interviene cada uno.

------------------------------------------------------------------------

**Criterio de evaluación profesional:** Un buen desarrollador backend no
es quien simplemente conoce los nombres de las herramientas. Es quien
comprende qué problema resuelve cada componente, sabe dónde ubicar una
responsabilidad y puede explicar por qué eligió esa arquitectura.
