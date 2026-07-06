# Documento de Diseño — MVP1 Backend Catálogos y Usuarios

## Overview

Este diseño describe las correcciones y estandarización del módulo de catálogos y usuarios del backend del Sistema Hospitalar. El alcance incluye:

1. **Corrección del bug de asignación vs comparación** en controladores de catálogos (`=` → `==`)
2. **Corrección de modelos** (Perfil, User, TipoDocumento) para eliminar relaciones inválidas y garantizar mass assignment correcto
3. **Estandarización de operaciones CRUD** en todos los catálogos con validaciones uniformes
4. **Eliminación de rutas duplicadas** no protegidas fuera del middleware `auth:sanctum`
5. **Corrección de `listarMedicos` y `medicosParaSelect`** para usar correctamente la relación belongsToMany `especialidades()`

No se modifican flujos de admisiones, consulta médica ni documentos. Se mantiene la arquitectura existente: Laravel 12, PHP 8.2+, MySQL, Sanctum.

---

## Architecture

### Diagrama de componentes

```mermaid
graph TD
    subgraph "Capa HTTP (routes/api.php)"
        PUB[Rutas Públicas<br>login, KPIs, admisión pública]
        AUTH[Middleware auth:sanctum]
    end

    subgraph "Controladores"
        CC[Controladores de Catálogos<br>Perfil, Convenio, Especialidad,<br>Ocupacion, Distrito, Diagnostico,<br>Medicamento, Examen, DestinoFinal,<br>MedicoEspecialidad]
        UC[UserController<br>CRUD pacientes, médicos, admins]
        AC[AuthController<br>login/logout]
    end

    subgraph "Modelos Eloquent"
        UM[User]
        PM[Perfil]
        TDM[TipoDocumento]
        CM[Catálogos genéricos<br>Convenio, Especialidad, etc.]
        MEM[MedicoEspecialidad<br>tabla pivote]
    end

    subgraph "Base de Datos MySQL"
        USERS[(users)]
        PERFILES[(perfiles)]
        TIPOS_DOC[(tipos_documentos)]
        CATALOGS[(convenios, especialidades,<br>ocupaciones, distritos, etc.)]
        PIVOT[(medicos_especialidades)]
    end

    PUB --> AC
    AUTH --> CC
    AUTH --> UC
    CC --> CM
    UC --> UM
    UC --> MEM
    UM --> USERS
    PM --> PERFILES
    TDM --> TIPOS_DOC
    CM --> CATALOGS
    MEM --> PIVOT
    UM -->|belongsTo id_perfil| PM
    UM -->|belongsToMany via pivot| MEM
```

### Decisiones de diseño

| Decisión | Razón |
|----------|-------|
| Usar `users.id_perfil` (belongsTo) para asignar perfil | La tabla `perfil_user` no se usa en MVP1. Es más simple y eficiente. |
| Usar `medicos_especialidades` (belongsToMany) para especialidades | Un médico podría tener múltiples especialidades; la columna `users.id_especialidad` no existe en BD. |
| Soft delete con `active = false` | No se usa `SoftDeletes` trait. El patrón ya está establecido en el proyecto. |
| Validación con `unique` rule de Laravel | Aprovecha las validaciones built-in del framework. |
| Estandarizar respuestas JSON con clave `data` | Consistencia con el contrato de API existente usado por el frontend. |

---

## Components and Interfaces

### 1. Controladores de Catálogos (patrón estandarizado)

Todos los controladores de catálogos (`PerfilController`, `ConvenioController`, `EspecialidadController`, `OcupacionController`, `DistritoController`, `DiagnosticoController`, `MedicamentoController`, `ExamenController`, `DestinoFinalController`) deben seguir el mismo patrón:

```php
// Patrón corregido para show()
public function show($id)
{
    $registro = Modelo::find($id);
    if (!$registro || $registro->active == false) { // == NO =
        return response()->json(['message' => 'Recurso no encontrado'], 404);
    }
    return response()->json(['data' => $registro], 200);
}

// Patrón corregido para update()
public function update(Request $request, $id)
{
    $registro = Modelo::find($id);
    if (!$registro || $registro->active == false) { // == NO =
        return response()->json(['message' => 'Recurso no encontrado'], 404);
    }
    $request->validate([
        'nombre' => 'required|string|max:150|unique:tabla,nombre,' . $id
    ]);
    $registro->update($request->only(['nombre', 'descripcion']));
    return response()->json(['data' => $registro], 200);
}
```

**Interfaz estándar de respuestas:**

| Método | Éxito | Error |
|--------|-------|-------|
| `index()` | `200 { "data": [...] }` | - |
| `store()` | `201 { "data": {...} }` | `422 { "message": "...", "errors": {...} }` |
| `show($id)` | `200 { "data": {...} }` | `404 { "message": "Recurso no encontrado" }` |
| `update($id)` | `200 { "data": {...} }` | `404` / `422` |
| `destroy($id)` | `200 { "data": {...} }` | `404` |

### 2. MedicoEspecialidadController

Sigue el mismo patrón de catálogos pero con validaciones específicas:

```php
$request->validate([
    'id_medico' => 'required|exists:users,id',
    'id_especialidad' => 'required|exists:especialidades,id'
]);
```

### 3. UserController

**Métodos principales afectados:**

- `store()`: Lógica condicional por `id_perfil` (5=médico, 7=paciente, otro=admin)
- `listarMedicos()`: Corregir eager loading de `especialidad` → `especialidades`
- `medicosParaSelect()`: Corregir acceso a colección `->first()->nombre`

**Interfaz de creación de usuario:**

```
POST /api/users  (o /api/pacientes, /api/medicos)
Headers: Authorization: Bearer {token}

// Paciente (id_perfil = 7)
{
  "id_perfil": 7,
  "name": "string|required|max:255",
  "apellido": "string|required|max:255",
  "numero_documento": "string|required|unique:users",
  "email": "email|required|unique:users",
  // opcionales: id_tipo_documento, sexo, fecha_nacimiento, telefono, celular, id_distrito, id_convenio, id_ocupacion
}

// Médico (id_perfil = 5)
{
  "id_perfil": 5,
  "name": "string|required|max:255",
  "apellido": "string|required|max:255",
  "numero_documento": "string|required|unique:users",
  "email": "email|required|unique:users",
  "password": "string|required|min:6",
  "codigo_profesional": "string|required|max:50",
  "id_especialidad": "integer|required|exists:especialidades,id"
}

// Administrativo (id_perfil != 5 && != 7)
{
  "id_perfil": "integer|required|exists:perfiles,id",
  "name": "string|required|max:255",
  "apellido": "string|required|max:255",
  "numero_documento": "string|required|max:20|unique:users",
  "email": "email|required|unique:users",
  "password": "string|required|min:6|max:128"
}
```

### 4. Corrección de Modelos

#### User (app/Models/User.php)

- **Eliminar** `id_especialidad` del `$fillable`
- **Eliminar** relación `especialidad()` belongsTo
- **Mantener** relación `especialidades()` belongsToMany
- **Corregir** accessor `getEspecialidadAttribute()` para usar `especialidades()->first()`

#### Perfil (app/Models/Perfil.php)

- **Agregar** `active` al `$fillable` → `['nombre', 'descripcion', 'active']`
- **Mantener** `usuarios()` hasMany
- **Mantener** `users()` belongsToMany (reservado para uso futuro, NO se invoca en MVP1)

#### TipoDocumento (app/Models/TipoDocumento.php)

- **Eliminar** método `users()` belongsToMany (la tabla `tipo_documento_user` no existe)
- **Mantener** `usuarios()` hasMany

### 5. Rutas (routes/api.php)

**Acción:** Eliminar todas las definiciones de rutas de catálogos que existen en el bloque superior (fuera del grupo `auth:sanctum` interno), dejando solo las definiciones dentro del grupo protegido.

**Rutas públicas que se mantienen:**
- `POST /api/login`
- `GET /api/contadormedicos`
- `GET /api/contarpacientes`
- `GET /api/contadorenfermeras`
- `GET /api/contaradmisiones`
- `GET /api/registraradmisiones`
- `GET /api/admisiones/registrar/data`
- `POST /api/admisiones/store-front`

---

## Data Models

### Tabla `users`

| Campo | Tipo | Restricción |
|-------|------|-------------|
| id | bigint (PK) | auto_increment |
| name | varchar(255) | NOT NULL |
| apellido | varchar(255) | nullable |
| nombre_completo | varchar(511) | computed |
| numero_documento | varchar(20) | UNIQUE |
| email | varchar(255) | UNIQUE |
| password | varchar(255) | hashed |
| id_perfil | int (FK → perfiles.id) | nullable |
| id_tipo_documento | int (FK → tipos_documentos.id) | nullable |
| id_ocupacion | int (FK → ocupaciones.id) | nullable |
| id_distrito | int (FK → distritos.id) | nullable |
| id_convenio | int (FK → convenios.id) | nullable |
| codigo_profesional | varchar(50) | nullable |
| sexo | varchar(10) | nullable |
| fecha_nacimiento | date | nullable |
| telefono | varchar(20) | nullable |
| celular | varchar(20) | nullable |
| estado_civil | varchar(50) | nullable |
| nacionalidad | varchar(100) | nullable |
| alergias | text | nullable |
| active | boolean | default true |

> **Nota:** NO existe columna `id_especialidad` en la tabla `users`.

### Tabla `medicos_especialidades` (pivote)

| Campo | Tipo | Restricción |
|-------|------|-------------|
| id | bigint (PK) | auto_increment |
| id_medico | int (FK → users.id) | NOT NULL |
| id_especialidad | int (FK → especialidades.id) | NOT NULL |
| active | boolean | default true |
| created_at | timestamp | |
| updated_at | timestamp | |

### Tablas de catálogos (patrón genérico)

Aplica a: `perfiles`, `tipos_documentos`, `convenios`, `especialidades`, `ocupaciones`, `distritos`, `diagnosticos`, `examenes`, `medicamentos`, `destinos_finales`

| Campo | Tipo | Restricción |
|-------|------|-------------|
| id | bigint (PK) | auto_increment |
| nombre | varchar(150) | NOT NULL, UNIQUE por tabla |
| descripcion | varchar(255) | nullable |
| active | boolean | default true |
| created_at | timestamp | |
| updated_at | timestamp | |

---

## Correctness Properties

*Una propiedad es una característica o comportamiento que debe cumplirse en todas las ejecuciones válidas de un sistema — esencialmente, una declaración formal sobre lo que el sistema debe hacer. Las propiedades sirven como puente entre especificaciones legibles por humanos y garantías de correctitud verificables por máquinas.*

### Property 1: Filtrado de registros activos en catálogos

*Para cualquier* catálogo con una mezcla arbitraria de registros activos e inactivos, el endpoint `index()` SHALL retornar únicamente los registros con `active = true`, y la longitud del resultado debe ser igual al conteo de registros activos en base de datos.

**Validates: Requirements 1.1, 1.3**

### Property 2: Invariante de soft delete

*Para cualquier* registro activo de catálogo o usuario, al ejecutar `destroy()`, el campo `active` en la base de datos debe cambiar a `false` sin lanzar excepciones de MassAssignment, y el registro debe seguir existiendo en la tabla (no se elimina físicamente).

**Validates: Requirements 2.5, 15.1, 15.4**

### Property 3: Unicidad de nombre en catálogos

*Para cualquier* nombre que ya existe en un catálogo dado, intentar crear (POST) o actualizar (PUT) otro registro con el mismo nombre SHALL resultar en un código HTTP 422, y el número de registros con ese nombre en la base de datos permanece en exactamente uno.

**Validates: Requirements 2.6**

### Property 4: Validación de nombre — longitud y presencia

*Para cualquier* string vacío, null, o con longitud mayor a 150 caracteres proporcionado como campo `nombre` en una operación POST o PUT de catálogo, el sistema SHALL rechazar con HTTP 422, y el estado de la base de datos no cambia.

**Validates: Requirements 2.7**

### Property 5: Corrección del operador de comparación — idempotencia de show/update en inactivos

*Para cualquier* registro de catálogo con `active = false`, invocar `show()` o `update()` con su id SHALL retornar HTTP 404 Y el registro en base de datos debe mantener exactamente los mismos valores que tenía antes de la invocación (sin efecto secundario de asignación).

**Validates: Requirements 3.3, 3.4**

### Property 6: Generación de nombre_completo

*Para cualquier* par de strings `name` y `apellido` (incluyendo strings con espacios extra al inicio/final), al crear un usuario el campo `nombre_completo` almacenado SHALL ser exactamente `trim(name + " " + apellido)`.

**Validates: Requirements 7.2, 8.3, 9.3**

### Property 7: Contraseña de paciente = numero_documento cifrado

*Para cualquier* paciente creado (id_perfil = 7) con un `numero_documento` dado, `Hash::check(numero_documento, user.password)` SHALL retornar `true`.

**Validates: Requirements 7.3**

### Property 8: Unicidad de email y numero_documento

*Para cualquier* par (email, numero_documento) que ya exista en la tabla `users`, intentar crear otro usuario con el mismo email O el mismo numero_documento SHALL resultar en HTTP 422, sin crear un nuevo registro.

**Validates: Requirements 7.5, 7.6, 8.5, 8.7**

### Property 9: Validación de referencias FK inválidas

*Para cualquier* identificador de FK (id_tipo_documento, id_distrito, id_convenio, id_ocupacion, id_especialidad, id_perfil) que no exista en su tabla referenciada, el sistema SHALL rechazar la creación del usuario con HTTP 422.

**Validates: Requirements 7.9, 8.6, 9.4**

### Property 10: Creación de médico genera registro en medicos_especialidades

*Para cualquier* médico creado con un `id_especialidad` válido, SHALL existir un registro en `medicos_especialidades` con `id_medico = user.id`, `id_especialidad = valor proporcionado`, y `active = true`.

**Validates: Requirements 8.2, 11.1**

### Property 11: Accessor de especialidad por tipo de perfil

*Para cualquier* usuario, acceder al atributo `especialidad` SHALL retornar la primera especialidad asociada vía `medicos_especialidades` si `id_perfil == 5`, o `null` si `id_perfil != 5`.

**Validates: Requirements 5.4, 5.5**

### Property 12: Búsqueda retorna solo usuarios activos y coincidentes

*Para cualquier* término de búsqueda `q` y cualquier conjunto de usuarios en BD, el resultado del endpoint de búsqueda SHALL contener únicamente usuarios donde `active = true` Y al menos uno de (numero_documento, nombre_completo, email) contiene `q` como substring (case-insensitive). Además, los resultados deben estar ordenados por `nombre_completo`.

**Validates: Requirements 10.1, 10.2, 10.3, 10.6**

### Property 13: Estructura de respuesta de listado de médicos

*Para cualquier* médico retornado por `listarMedicos` o `medicosParaSelect`, la respuesta SHALL incluir los campos requeridos (id, nombre_completo, especialidad, codigo_profesional, email), y el campo `especialidad` debe ser el `nombre` de la primera especialidad activa asociada o el texto por defecto ("Não informado" / "Sin especialidad") si no tiene ninguna.

**Validates: Requirements 12.2, 12.3, 12.4, 16.2, 16.3, 16.4**

### Property 14: Sincronización de especialidad al actualizar médico

*Para cualquier* médico existente con especialidad A, al actualizar con `id_especialidad = B`, la tabla `medicos_especialidades` SHALL contener únicamente el registro con `id_especialidad = B` y `active = true` para ese médico (reemplaza la anterior).

**Validates: Requirements 11.1**

---

## Error Handling

### Respuestas de error estandarizadas

| Código HTTP | Escenario | Cuerpo |
|-------------|-----------|--------|
| 401 | Sin token o token inválido | `{ "message": "Unauthenticated." }` |
| 404 | Registro no encontrado o inactivo | `{ "message": "Recurso no encontrado" }` |
| 422 | Validación fallida | `{ "message": "...", "errors": { "campo": ["detalle"] } }` |
| 500 | Error interno inesperado | `{ "message": "Error interno del servidor" }` |

### Manejo del bug de asignación (=)

**Problema actual:** En `show()` y `update()` de catálogos, la condición `if ($modelo->active = false)` asigna `false` a `active` en memoria, lo que:
- Siempre evalúa la condición como `false` (por el valor de la asignación)
- Modifica el estado del modelo en memoria (potencial efecto secundario si se guarda después)

**Solución:** Cambiar a `if ($modelo->active == false)` o preferiblemente `if (!$modelo->active)`.

### Validación de datos

- Las validaciones de Laravel (`$request->validate()`) lanzan `ValidationException` automáticamente con HTTP 422
- Para FK inexistentes se usa la regla `exists:tabla,columna`
- Para unicidad se usa `unique:tabla,campo,excepto_id`
- El framework se encarga de formatear las respuestas de error

---

## Testing Strategy

### Enfoque dual: Unit Tests + Property-Based Tests

**Librería PBT recomendada:** No existe un equivalente maduro de QuickCheck para PHP/Laravel. Se utilizará un enfoque de **data providers con Faker** en PHPUnit para simular property-based testing con mínimo 100 iteraciones por propiedad.

Configuración:
```php
// Cada test de propiedad usa un data provider con 100+ iteraciones
/** @dataProvider provideRandomCatalogData */
public function test_property_X_description(string $nombre, bool $active): void
{
    // Feature: mvp1-backend-catalogos-usuarios, Property N: descripción
    // ... assertions
}

public static function provideRandomCatalogData(): array
{
    $faker = \Faker\Factory::create('es_PE');
    $cases = [];
    for ($i = 0; $i < 100; $i++) {
        $cases["iteration_$i"] = [$faker->unique()->word(), $faker->boolean()];
    }
    return $cases;
}
```

### Tests de propiedad (mínimo 100 iteraciones cada uno)

| Propiedad | Tag |
|-----------|-----|
| Property 1 | `Feature: mvp1-backend-catalogos-usuarios, Property 1: Filtrado de registros activos` |
| Property 2 | `Feature: mvp1-backend-catalogos-usuarios, Property 2: Invariante de soft delete` |
| Property 3 | `Feature: mvp1-backend-catalogos-usuarios, Property 3: Unicidad de nombre` |
| Property 4 | `Feature: mvp1-backend-catalogos-usuarios, Property 4: Validación de nombre` |
| Property 5 | `Feature: mvp1-backend-catalogos-usuarios, Property 5: Corrección operador comparación` |
| Property 6 | `Feature: mvp1-backend-catalogos-usuarios, Property 6: nombre_completo` |
| Property 7 | `Feature: mvp1-backend-catalogos-usuarios, Property 7: Password paciente` |
| Property 8 | `Feature: mvp1-backend-catalogos-usuarios, Property 8: Unicidad email/documento` |
| Property 9 | `Feature: mvp1-backend-catalogos-usuarios, Property 9: FK inválidas` |
| Property 10 | `Feature: mvp1-backend-catalogos-usuarios, Property 10: Médico crea pivot` |
| Property 11 | `Feature: mvp1-backend-catalogos-usuarios, Property 11: Accessor especialidad` |
| Property 12 | `Feature: mvp1-backend-catalogos-usuarios, Property 12: Búsqueda activos` |
| Property 13 | `Feature: mvp1-backend-catalogos-usuarios, Property 13: Estructura listado médicos` |
| Property 14 | `Feature: mvp1-backend-catalogos-usuarios, Property 14: Sync especialidad` |

### Tests unitarios / de ejemplo

- Verificar que cada ruta de catálogo responde 401 sin token
- Verificar creación exitosa de paciente con datos mínimos → 201
- Verificar creación exitosa de médico → 201 + registro pivote
- Verificar que `login` responde sin auth
- Verificar que KPIs responden sin auth
- Verificar que `medicosParaSelect` no lanza error con médico sin especialidades

### Tests de integración

- Flujo completo: crear usuario → buscar → actualizar → soft delete → verificar no aparece
- Flujo de rutas: verificar que las rutas duplicadas ya no existen
- Verificar que no se ejecutan queries sobre `perfil_user` durante operaciones MVP1

### Tests de humo (smoke)

- Verificar que `id_especialidad` NO está en `User::$fillable`
- Verificar que `Perfil::$fillable` contiene `active`
- Verificar que no existe método `users()` en TipoDocumento
- Verificar que todas las rutas CRUD de catálogos están dentro de `auth:sanctum`
