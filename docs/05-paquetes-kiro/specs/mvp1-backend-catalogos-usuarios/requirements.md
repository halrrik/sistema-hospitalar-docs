# Documento de Requisitos

## Introducción

Este documento define los requisitos para validar y estabilizar el módulo de catálogos y usuarios del backend del Sistema Hospitalar (MVP1). El alcance incluye la corrección de bugs detectados en los controladores de catálogos, la corrección de modelos con relaciones o atributos inválidos, la eliminación de rutas duplicadas no protegidas, y la garantía de que las operaciones CRUD de usuarios (pacientes, médicos, administrativos) y catálogos funcionen correctamente bajo protección Sanctum.

## Glosario

- **Sistema**: El backend Laravel 12 del Sistema Hospitalar.
- **Catálogo**: Tabla auxiliar con registros de referencia (perfiles, tipos_documentos, ocupaciones, distritos, convenios, especialidades). Cada registro tiene campos `id`, `nombre` y `active`.
- **Usuario**: Registro en la tabla `users` que representa un paciente, médico o usuario administrativo según su `id_perfil`.
- **Paciente**: Usuario con `id_perfil = 7`.
- **Médico**: Usuario con `id_perfil = 5`, que posee `codigo_profesional` y se asocia a especialidades mediante la tabla pivote `medicos_especialidades`.
- **Administrativo**: Usuario con `id_perfil` distinto de 5 y 7, que posee credenciales de acceso al sistema.
- **Perfil**: Registro en `perfiles` que define el rol de un usuario (médico, enfermera, paciente, admin, etc.).
- **MedicoEspecialidad**: Registro en la tabla pivote `medicos_especialidades` que asocia un médico a una especialidad.
- **Soft_Delete**: Patrón de eliminación lógica donde el campo `active` se establece en `false` en lugar de eliminar el registro.
- **Sanctum**: Sistema de autenticación basado en tokens de Laravel utilizado para proteger las rutas de la API.
- **CRUD**: Operaciones de Crear, Leer, Actualizar y Desactivar sobre un recurso.
- **Ruta_Duplicada**: Definición de ruta en `api.php` que existe fuera del middleware `auth:sanctum` duplicando una ruta ya definida dentro del grupo protegido.

## Requisitos

### Requisito 1: Listado de catálogos activos

**User Story:** Como usuario autenticado, quiero listar los registros activos de cada catálogo, para poder seleccionarlos como opciones válidas en formularios.

#### Criterios de Aceptación

1. WHEN el Sistema recibe una petición GET autenticada al endpoint de un Catálogo, THE Sistema SHALL retornar código HTTP 200 con un objeto JSON que contenga la clave `data` con un arreglo de únicamente los registros donde `active` es `true`, ordenados alfabéticamente por nombre.
2. THE Sistema SHALL exponer endpoints de listado para los siguientes catálogos: perfiles, tipos_documentos, ocupaciones, distritos, convenios y especialidades.
3. WHEN el Catálogo no tiene registros activos, THE Sistema SHALL retornar código HTTP 200 con la clave `data` conteniendo un arreglo vacío (`[]`).
4. IF la petición GET al endpoint de un Catálogo no incluye un token de autenticación válido, THEN THE Sistema SHALL retornar código HTTP 401 sin exponer datos del catálogo.
5. WHEN el Sistema retorna registros de un Catálogo, THE Sistema SHALL incluir como mínimo los campos `id` y `nombre` en cada objeto del arreglo `data`.

### Requisito 2: Operaciones CRUD de catálogos

**User Story:** Como administrador, quiero crear, consultar, actualizar y desactivar registros de catálogos, para mantener las opciones del sistema actualizadas.

#### Criterios de Aceptación

1. WHEN el Sistema recibe una petición POST con un campo `nombre` no vacío, con longitud entre 1 y 150 caracteres, y que no exista previamente en el Catálogo correspondiente, THE Sistema SHALL crear el registro con `active = true` y retornar código HTTP 201 con los datos del registro creado.
2. WHEN el Sistema recibe una petición GET con un `id` de un registro activo, THE Sistema SHALL retornar los datos del registro con código HTTP 200.
3. IF el Sistema recibe una petición GET, PUT o DELETE con un `id` inexistente o de un registro inactivo (`active = false`), THEN THE Sistema SHALL retornar código HTTP 404 con un mensaje indicando que el recurso no fue encontrado.
4. WHEN el Sistema recibe una petición PUT con un campo `nombre` no vacío, con longitud entre 1 y 150 caracteres, para un registro activo, THE Sistema SHALL actualizar los campos proporcionados y retornar el registro actualizado con código HTTP 200.
5. WHEN el Sistema recibe una petición DELETE para un registro activo, THE Sistema SHALL establecer `active = false` (Soft Delete) y retornar el registro actualizado con código HTTP 200.
6. IF el campo `nombre` proporcionado en una petición POST o PUT ya existe en otro registro del mismo Catálogo, THEN THE Sistema SHALL retornar un error de validación con código HTTP 422 indicando que el nombre ya está en uso.
7. IF el campo `nombre` está ausente, vacío o excede 150 caracteres en una petición POST o PUT, THEN THE Sistema SHALL retornar un error de validación con código HTTP 422 indicando el motivo del rechazo.

### Requisito 3: Corrección del bug de comparación en controladores de catálogos

**User Story:** Como desarrollador, quiero que los controladores de catálogos comparen correctamente el campo `active`, para que los métodos `show()` y `update()` funcionen sin efectos secundarios.

#### Criterios de Aceptación

1. WHEN el controlador de un Catálogo ejecuta el método `show()`, THE Sistema SHALL evaluar el campo `active` del registro usando el operador de comparación (`==`) en lugar del operador de asignación (`=`), de modo que el valor de `active` en el modelo no sea modificado durante la evaluación.
2. WHEN el controlador de un Catálogo ejecuta el método `update()`, THE Sistema SHALL evaluar el campo `active` del registro usando el operador de comparación (`==`) en lugar del operador de asignación (`=`), de modo que el valor de `active` en el modelo no sea modificado durante la evaluación.
3. IF un registro de Catálogo tiene el campo `active` igual a `false` y se invoca `show()` o `update()` con su identificador, THEN THE Sistema SHALL retornar una respuesta HTTP con código 404 y un cuerpo JSON que incluya un mensaje indicando que el recurso no fue encontrado, sin modificar ningún dato del registro en base de datos.
4. WHEN un registro de Catálogo tiene el campo `active` igual a `true` y se invoca `show()` con su identificador, THE Sistema SHALL retornar una respuesta HTTP con código 200 y el objeto del registro en formato JSON.
5. THE Sistema SHALL aplicar la corrección del operador de comparación en los métodos `show()` y `update()` de todos los controladores de catálogos que presenten el bug: PerfilController, ConvenioController, EspecialidadController, OcupacionController, DistritoController, DiagnosticoController, MedicamentoController, ExamenController, DestinoFinalController y MedicoEspecialidadController.

### Requisito 4: Corrección del modelo Perfil

**User Story:** Como desarrollador, quiero que el modelo Perfil declare correctamente sus atributos y relaciones, para garantizar consistencia con la base de datos.

#### Criterios de Aceptación

1. THE Sistema SHALL incluir los campos `nombre`, `descripcion` y `active` en el arreglo `$fillable` del modelo Perfil.
2. THE Sistema SHALL definir la relación `usuarios()` como hasMany hacia User con clave foránea `id_perfil` en el modelo Perfil.
3. THE Sistema SHALL excluir la relación `users()` belongsToMany hacia la tabla pivote `perfil_user` del modelo Perfil, dado que dicha relación no forma parte del alcance de MVP1.
4. WHEN se asigne un valor al campo `active` del modelo Perfil mediante asignación masiva, THE Sistema SHALL permitir la operación sin lanzar excepción de MassAssignmentException.

### Requisito 5: Corrección del modelo User — eliminación de relación especialidad inválida

**User Story:** Como desarrollador, quiero que el modelo User refleje únicamente las relaciones existentes en la base de datos, para evitar errores en tiempo de ejecución.

#### Criterios de Aceptación

1. WHEN el modelo User es cargado, THE Sistema SHALL no incluir `id_especialidad` en el arreglo `$fillable` del modelo User, dado que dicha columna no existe en la tabla `users`.
2. THE Sistema SHALL no definir la relación `especialidad()` belongsTo en el modelo User, dado que la columna `id_especialidad` no existe en la tabla `users`.
3. THE Sistema SHALL mantener la relación `especialidades()` belongsToMany del modelo User que opera mediante la tabla pivote `medicos_especialidades` con las columnas pivote `active` y timestamps.
4. WHEN se accede al atributo `especialidad` de un User cuyo `id_perfil` es igual a 5, THEN THE Sistema SHALL retornar la primera instancia de Especialidad obtenida mediante la relación `especialidades()` belongsToMany, o `null` si el usuario no tiene especialidades asociadas.
5. IF el `id_perfil` del User es diferente de 5, THEN THE Sistema SHALL retornar `null` al acceder al atributo `especialidad`.
6. WHEN se ejecutan las pruebas de integración contra la base de datos, THE Sistema SHALL no producir errores de tipo "column not found" ni "undefined relationship" al acceder a propiedades de especialidad del modelo User.

### Requisito 6: Corrección del modelo TipoDocumento

**User Story:** Como desarrollador, quiero que el modelo TipoDocumento no declare relaciones hacia tablas inexistentes, para evitar errores de consulta.

#### Criterios de Aceptación

1. THE Sistema SHALL no contener el método `users()` en el modelo `TipoDocumento`, de modo que no exista ninguna relación `belongsToMany` que referencie la tabla `tipo_documento_user`.
2. THE Sistema SHALL mantener en el modelo `TipoDocumento` la relación `usuarios()` definida como `hasMany(User::class, 'id_tipo_documento')`, que retorna la colección de usuarios asociados mediante la columna `id_tipo_documento` de la tabla `users`.
3. WHEN se elimina el método `users()` del modelo `TipoDocumento`, THE Sistema SHALL no presentar referencias a `TipoDocumento::users()` ni a la relación `users` mediante carga dinámica en controladores, rutas ni otros modelos de la aplicación.

### Requisito 7: Creación de paciente

**User Story:** Como usuario administrativo, quiero registrar un paciente con sus datos personales y demográficos, para que pueda ser atendido en el sistema.

#### Criterios de Aceptación

1. WHEN el Sistema recibe una petición POST para crear un Usuario con `id_perfil = 7`, THE Sistema SHALL crear el Paciente con los campos obligatorios: `name` (máximo 255 caracteres), `apellido` (máximo 255 caracteres), `numero_documento` (único en tabla `users`), `email` (formato email válido, único en tabla `users`); y los campos opcionales: `id_tipo_documento`, `sexo`, `fecha_nacimiento`, `telefono`, `celular`, `id_distrito`, `id_convenio`, `id_ocupacion`.
2. WHEN se crea un Paciente, THE Sistema SHALL generar el campo `nombre_completo` concatenando `name` y `apellido` separados por un espacio, eliminando espacios al inicio y al final del resultado.
3. WHEN se crea un Paciente, THE Sistema SHALL asignar automáticamente una contraseña igual al valor de `numero_documento` cifrada con bcrypt.
4. WHEN se crea un Paciente exitosamente, THE Sistema SHALL retornar código HTTP 201 con el objeto del usuario creado y el mensaje "Paciente registrado exitosamente".
5. IF el `numero_documento` ya existe en la tabla `users`, THEN THE Sistema SHALL rechazar la creación y retornar código HTTP 422 con un mensaje de error de validación indicando que el documento ya está registrado.
6. IF el `email` proporcionado ya existe en la tabla `users`, THEN THE Sistema SHALL rechazar la creación y retornar código HTTP 422 con un mensaje de error de validación indicando que el email ya está registrado.
7. IF la petición no incluye alguno de los campos obligatorios (`name`, `apellido`, `numero_documento`, `email`), THEN THE Sistema SHALL rechazar la creación y retornar código HTTP 422 con un mensaje de error de validación indicando los campos faltantes.
8. IF el campo `email` no tiene un formato de correo electrónico válido, THEN THE Sistema SHALL rechazar la creación y retornar código HTTP 422 con un mensaje de error de validación indicando que el formato de email es inválido.
9. IF algún campo de referencia opcional (`id_tipo_documento`, `id_distrito`, `id_convenio`, `id_ocupacion`) contiene un identificador que no existe en su tabla correspondiente, THEN THE Sistema SHALL rechazar la creación y retornar código HTTP 422 con un mensaje de error de validación indicando la referencia inválida.

### Requisito 8: Creación de médico

**User Story:** Como usuario administrativo, quiero registrar un médico con su código profesional y especialidad, para que pueda atender consultas.

#### Criterios de Aceptación

1. WHEN el Sistema recibe una petición POST para crear un Usuario con `id_perfil = 5`, THE Sistema SHALL requerir los campos: name (máximo 255 caracteres), apellido (máximo 255 caracteres), numero_documento, email (formato válido de correo electrónico), password (mínimo 6 caracteres), codigo_profesional (máximo 50 caracteres) e id_especialidad.
2. WHEN se crea un Médico, THE Sistema SHALL crear un registro en la tabla `medicos_especialidades` asociando al médico con la especialidad proporcionada con `active = true`.
3. WHEN se crea un Médico, THE Sistema SHALL generar el campo `nombre_completo` concatenando `name` y `apellido` separados por un espacio en blanco.
4. WHEN se crea un Médico, THE Sistema SHALL retornar código HTTP 201 con el mensaje "Médico registrado exitosamente".
5. IF el `numero_documento` ya existe en la tabla `users`, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422.
6. IF la `id_especialidad` proporcionada no existe en la tabla `especialidades`, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422.
7. IF el `email` proporcionado ya existe en la tabla `users`, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422.
8. IF el `email` proporcionado no tiene un formato válido de correo electrónico, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422.
9. IF el `password` proporcionado tiene menos de 6 caracteres, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422.

### Requisito 9: Creación de usuario administrativo

**User Story:** Como administrador del sistema, quiero registrar usuarios administrativos con credenciales de acceso, para que puedan operar el sistema.

#### Criterios de Aceptación

1. WHEN el Sistema recibe una petición POST para crear un Usuario con `id_perfil` distinto de 5 y 7, THE Sistema SHALL requerir los campos: name (máximo 255 caracteres), apellido (máximo 255 caracteres), numero_documento (máximo 20 caracteres, único entre usuarios existentes), email (formato email válido, único entre usuarios existentes), password (entre 6 y 128 caracteres) e id_perfil (entero existente en la tabla `perfiles`).
2. IF alguno de los campos requeridos no cumple su formato o restricción de unicidad, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422 indicando los campos que fallaron.
3. WHEN se crea un Administrativo con datos válidos, THE Sistema SHALL generar el campo `nombre_completo` concatenando `name` y `apellido` separados por un espacio, almacenar la contraseña de forma cifrada (no en texto plano), y retornar el usuario creado con código HTTP 201.
4. IF el `id_perfil` proporcionado no existe en la tabla `perfiles`, THEN THE Sistema SHALL rechazar la creación y retornar un error de validación con código HTTP 422.

### Requisito 10: Búsqueda de pacientes

**User Story:** Como usuario autenticado, quiero buscar pacientes por número de documento o nombre, para localizar registros rápidamente.

#### Criterios de Aceptación

1. WHEN el Sistema recibe una petición GET con el parámetro de búsqueda `q` con al menos 1 carácter no vacío (después de recortar espacios), THE Sistema SHALL filtrar usuarios cuyo `numero_documento`, `nombre_completo` o `email` contengan el término proporcionado mediante coincidencia parcial sin distinción de mayúsculas/minúsculas.
2. WHEN el Sistema recibe una petición GET con el parámetro `only=pacientes`, THE Sistema SHALL retornar únicamente usuarios con `id_perfil = 7`.
3. THE Sistema SHALL retornar solo usuarios con `active = true` en todas las búsquedas realizadas a través de este endpoint.
4. WHEN no se encuentran usuarios que coincidan con los criterios de búsqueda, THE Sistema SHALL retornar un arreglo vacío en la clave `data` de la respuesta JSON.
5. WHEN el Sistema recibe una petición GET sin el parámetro `q` o con `q` vacío (solo espacios en blanco), THE Sistema SHALL retornar todos los usuarios activos ordenados alfabéticamente por `nombre_completo`.
6. THE Sistema SHALL ordenar los resultados alfabéticamente por `nombre_completo`.

### Requisito 11: Asociación médico-especialidad

**User Story:** Como usuario administrativo, quiero asociar un médico a una especialidad, para que el sistema refleje correctamente su área de atención.

#### Criterios de Aceptación

1. WHEN se actualiza un Usuario con `id_perfil = 5` y se proporciona `id_especialidad`, THE Sistema SHALL sincronizar la tabla `medicos_especialidades` reemplazando la asociación anterior con la nueva especialidad con `active = true`.
2. THE Sistema SHALL utilizar la relación belongsToMany `especialidades()` del modelo User para gestionar la asociación médico-especialidad.
3. WHEN el controlador lista médicos, THE Sistema SHALL cargar la especialidad desde la relación `especialidades()` (belongsToMany) y presentar el nombre de la primera especialidad activa.

### Requisito 12: Corrección de método medicosParaSelect

**User Story:** Como desarrollador, quiero que el método `medicosParaSelect` acceda correctamente a la colección de especialidades, para evitar errores al tratar una colección como un modelo único.

#### Criterios de Aceptación

1. WHEN el Sistema ejecuta el método `medicosParaSelect`, THE Sistema SHALL cargar la relación `especialidades` (belongsToMany) con eager loading en lugar de la relación `especialidad` (belongsTo).
2. WHEN el Sistema formatea los datos de un médico para el select, THE Sistema SHALL obtener el nombre de la especialidad mediante `$medico->especialidades->first()->nombre` accediendo al primer elemento de la colección en lugar de tratar la colección como un modelo único con `$medico->especialidades?->nombre`.
3. IF un médico no tiene especialidades asociadas en la colección (colección vacía o nula), THEN THE Sistema SHALL retornar el texto "Sin especialidad" como valor del campo `especialidad` en la respuesta.
4. WHEN el Sistema retorna los datos formateados de cada médico, THE Sistema SHALL incluir los campos: `id`, `nombre_completo`, `especialidad` (nombre de la primera especialidad o texto por defecto), `codigo_profesional`, `email` y `telefono`.

### Requisito 13: Eliminación de rutas duplicadas no protegidas

**User Story:** Como equipo de seguridad, quiero que las rutas de catálogos y recursos no estén expuestas fuera del middleware Sanctum, para garantizar que todas las operaciones requieran autenticación.

#### Criterios de Aceptación

1. THE Sistema SHALL proteger bajo el middleware `auth:sanctum` todas las rutas CRUD (index, store, show, update, destroy) de los siguientes catálogos: perfiles, tipos_documentos, ocupaciones, distritos, convenios, especialidades, diagnosticos, examenes, medicamentos, signosvitales y destinos_finales.
2. THE Sistema SHALL registrar cada combinación de método HTTP y path de catálogos o recursos en una única definición de ruta dentro del grupo `auth:sanctum`, eliminando cualquier definición con el mismo método HTTP y path que exista fuera de dicho grupo para los recursos: diagnosticos, distritos, ocupaciones, perfiles, tipodocumentos, examenes, medicamentos y signosvitales.
3. IF un usuario realiza una petición sin token de autenticación válido a cualquier endpoint protegido por `auth:sanctum`, THEN THE Sistema SHALL retornar código HTTP 401 con un cuerpo JSON que contenga un mensaje indicando que la autenticación es requerida, sin revelar detalles internos del sistema.
4. THE Sistema SHALL mantener como públicas (sin middleware `auth:sanctum`) únicamente las rutas de login (`POST /login`), los contadores KPI públicos (`GET /contadormedicos`, `GET /contarpacientes`, `GET /contadorenfermeras`, `GET /contaradmisiones`), y las rutas del formulario de admisión pública (`GET /registraradmisiones`, `GET /admisiones/registrar/data`, `POST /admisiones/store-front`).

### Requisito 14: Protección de rutas de login y KPIs públicos

**User Story:** Como usuario del sistema, quiero que el endpoint de login sea accesible públicamente, para poder autenticarme sin un token previo.

#### Criterios de Aceptación

1. WHEN un usuario envía una petición POST a `/api/login` sin incluir encabezado de autorización ni token, THE Sistema SHALL procesar la solicitud y responder con código HTTP 200 si las credenciales son válidas, o código HTTP 401 si las credenciales son inválidas, sin rechazar la petición por falta de autenticación previa.
2. WHEN un usuario envía una petición GET a cualquiera de los endpoints de contadores KPI (`/api/contadormedicos`, `/api/contarpacientes`, `/api/contadorenfermeras`, `/api/contaradmisiones`) sin incluir encabezado de autorización ni token, THE Sistema SHALL responder con código HTTP 200 y un objeto JSON que contenga la propiedad `success` con valor `true`.
3. WHEN un usuario envía una petición a un endpoint protegido sin incluir un token de autenticación válido, THE Sistema SHALL rechazar la solicitud con código HTTP 401 y no revelar datos del recurso solicitado.
4. IF el endpoint POST `/api/login` recibe un cuerpo de solicitud sin los campos `email` o `password`, THEN THE Sistema SHALL responder con código HTTP 422 indicando los campos faltantes, sin requerir autenticación previa para emitir dicha respuesta.

### Requisito 15: Inclusión del campo active en el modelo Perfil

**User Story:** Como desarrollador, quiero que el modelo Perfil permita asignar y actualizar el campo `active` mediante mass assignment, para que la operación de Soft_Delete funcione correctamente.

#### Criterios de Aceptación

1. WHEN se ejecuta una operación de Soft_Delete sobre un Perfil, THE Sistema SHALL actualizar el campo `active` a `false` mediante mass assignment sin lanzar una excepción de tipo `MassAssignmentException`.
2. WHEN se crea un nuevo Perfil sin incluir el campo `active` en el arreglo de datos de entrada, THE Sistema SHALL asignar el valor `true` como valor por defecto al campo `active`.
3. WHEN se crea un nuevo Perfil incluyendo el campo `active` en el arreglo de datos de entrada, THE Sistema SHALL permitir asignar el valor proporcionado siempre que sea de tipo booleano.
4. WHEN se ejecuta una operación de actualización sobre un Perfil existente, THE Sistema SHALL permitir modificar el campo `active` mediante mass assignment sin lanzar una excepción de tipo `MassAssignmentException`.

### Requisito 16: Corrección del método listarMedicos

**User Story:** Como usuario autenticado, quiero listar médicos con su información de especialidad correcta, para tener datos confiables al seleccionar un médico.

#### Criterios de Aceptación

1. WHEN el Sistema ejecuta el método `listarMedicos`, THE Sistema SHALL cargar la relación `especialidades` (belongsToMany a través de la tabla `medicos_especialidades`) en el eager loading, reemplazando la carga de `especialidad` (belongsTo singular) para evitar queries N+1.
2. WHEN el Sistema formatea los datos de cada médico en `listarMedicos`, THE Sistema SHALL obtener el nombre de especialidad mediante `$medico->especialidades->first()->nombre`, y si la colección `especialidades` está vacía o el primer elemento no tiene `nombre`, THE Sistema SHALL devolver el valor de texto por defecto "Não informado" en el campo `especialidad` de la respuesta.
3. IF el método `listarMedicos` se ejecuta y un médico no tiene ningún registro activo en la tabla `medicos_especialidades`, THEN THE Sistema SHALL incluir al médico en la respuesta con el campo `especialidad` igual a "Não informado" sin generar errores ni excepciones.
4. WHEN el Sistema retorna la respuesta de `listarMedicos`, THE Sistema SHALL devolver un JSON con la estructura `{ "success": true, "data": [...] }` donde cada elemento del array contiene al menos los campos: `id`, `nombre`, `apellido`, `nombre_completo`, `numero_documento`, `especialidad`, `codigo_profesional`, `email` y `active`.

### Requisito 17: Exclusión de la tabla perfil_user del flujo MVP1

**User Story:** Como equipo de arquitectura, quiero asegurar que la tabla `perfil_user` no sea utilizada en el flujo MVP1, para mantener la simplicidad del modelo de perfiles basado en `users.id_perfil`.

#### Criterios de Aceptación

1. WHEN el Sistema asigna, consulta o muestra el perfil de un usuario en MVP1, THE Sistema SHALL resolver el perfil exclusivamente mediante el campo `users.id_perfil` y la relación belongsTo `perfil()` del modelo User.
2. THE Sistema SHALL no ejecutar consultas SQL que referencien la tabla `perfil_user` en ningún controlador, servicio o middleware del flujo MVP1.
3. IF un desarrollador introduce código en MVP1 que invoque la relación belongsToMany `users()` del modelo Perfil o ejecute una consulta sobre la tabla `perfil_user`, THEN THE Sistema SHALL fallar la revisión de código por violar la restricción arquitectónica de MVP1.
4. THE Sistema SHALL mantener la definición del método `users()` belongsToMany en el modelo Perfil sin eliminarlo, reservándolo para uso futuro fuera del alcance de MVP1.
