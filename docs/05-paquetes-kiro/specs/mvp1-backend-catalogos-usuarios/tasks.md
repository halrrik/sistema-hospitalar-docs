# Implementation Plan: MVP1 Backend Catálogos y Usuarios

## Overview

Correcciones y estandarización del módulo de catálogos y usuarios del backend del Sistema Hospitalar. Incluye fix de modelos, corrección del bug `=` vs `==`, estandarización CRUD, corrección de métodos de UserController, y limpieza de rutas duplicadas. No se modifican flujos de admisiones, consulta médica ni documentos.

## Tasks

- [ ] 1. Corregir modelos Eloquent (User, Perfil, TipoDocumento)
  - [ ] 1.1 Corregir modelo User — eliminar `id_especialidad` de `$fillable` y relación `especialidad()` belongsTo
    - Eliminar `id_especialidad` del arreglo `$fillable` en `app/Models/User.php`
    - Eliminar el método `especialidad()` que define la relación belongsTo
    - Mantener la relación `especialidades()` belongsToMany intacta
    - Corregir el accessor `getEspecialidadAttribute()` para usar `$this->especialidades()->first()` cuando `id_perfil == 5`, retornar `null` en caso contrario
    - _Requisitos: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ] 1.2 Corregir modelo Perfil — agregar `active` a `$fillable` y mantener relaciones
    - Agregar `'active'` al arreglo `$fillable` → `['nombre', 'descripcion', 'active']`
    - Mantener la relación `usuarios()` hasMany tal como está
    - Mantener la relación `users()` belongsToMany (reservada para futuro, no se invoca en MVP1)
    - _Requisitos: 4.1, 4.2, 4.3, 4.4, 15.1, 15.2, 15.3, 15.4_

  - [ ] 1.3 Corregir modelo TipoDocumento — eliminar método `users()` belongsToMany
    - Eliminar el método `users()` que referencia la tabla inexistente `tipo_documento_user`
    - Mantener la relación `usuarios()` hasMany intacta
    - _Requisitos: 6.1, 6.2, 6.3_

- [ ] 2. Corregir bug de comparación `=` vs `==` en controladores de catálogos
  - [ ] 2.1 Corregir PerfilController — métodos `show()` y `update()`
    - En `show()`: cambiar `$perfiles->active = false` a `$perfiles->active == false` (o usar `!$perfiles->active`)
    - En `update()`: cambiar `$perfil->active = false` a `$perfil->active == false` (o usar `!$perfil->active`)
    - Usar `find()` en lugar de `findOrFail()` y retornar 404 con `{ "message": "Recurso no encontrado" }` si no existe o está inactivo
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.2 Corregir ConvenioController — métodos `show()` y `update()`
    - Aplicar el mismo patrón: comparación `==` en lugar de asignación `=`
    - Retornar HTTP 404 con mensaje estandarizado si registro inactivo o inexistente
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.3 Corregir EspecialidadController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.4 Corregir OcupacionController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.5 Corregir DistritoController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.6 Corregir DiagnosticoController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.7 Corregir MedicamentoController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.8 Corregir ExamenController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.9 Corregir DestinoFinalController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

  - [ ] 2.10 Corregir MedicoEspecialidadController — métodos `show()` y `update()`
    - Aplicar el mismo patrón de comparación correcta
    - _Requisitos: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 3. Checkpoint — Verificar correcciones de modelos y bug de comparación
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 4. Estandarizar operaciones CRUD en controladores de catálogos
  - [ ] 4.1 Estandarizar PerfilController — CRUD completo con validaciones
    - `index()`: retornar solo registros activos con `where('active', true)`, ordenados por `nombre`, respuesta `200 { "data": [...] }`
    - `store()`: validar `nombre` required|string|max:150|unique:perfiles,nombre; crear con `active = true`; retornar `201 { "data": {...} }`
    - `show()`: buscar por id, verificar que exista y esté activo; retornar `200 { "data": {...} }` o `404`
    - `update()`: verificar existencia y activo; validar `nombre` required|string|max:150|unique:perfiles,nombre,{id}; retornar `200 { "data": {...} }`
    - `destroy()`: soft delete (`active = false`); retornar `200 { "data": {...} }`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.2 Estandarizar ConvenioController — CRUD completo con validaciones
    - Mismo patrón que 4.1 adaptado a tabla `convenios`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.3 Estandarizar EspecialidadController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `especialidades`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.4 Estandarizar OcupacionController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `ocupaciones`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.5 Estandarizar DistritoController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `distritos`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.6 Estandarizar DiagnosticoController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `diagnosticos`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.7 Estandarizar MedicamentoController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `medicamentos`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.8 Estandarizar ExamenController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `examenes`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [ ] 4.9 Estandarizar DestinoFinalController — CRUD completo con validaciones
    - Mismo patrón adaptado a tabla `destinos_finales`
    - _Requisitos: 1.1, 1.5, 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

- [ ] 5. Checkpoint — Verificar estandarización CRUD de catálogos
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Corregir UserController — métodos `listarMedicos` y `medicosParaSelect`
  - [ ] 6.1 Corregir método `listarMedicos` — eager loading y acceso a colección
    - Cambiar `'especialidad:id,nombre'` por `'especialidades:id,nombre'` en el eager loading `with()`
    - Verificar que el mapeo usa `$medico->especialidades->first()->nombre ?? "Não informado"` (ya está correcto en el código actual pero con eager loading incorrecto)
    - Eliminar referencia a `$medico->id_especialidad` del mapeo (no existe en tabla `users`)
    - Asegurar que la respuesta incluye: id, nombre, apellido, nombre_completo, numero_documento, especialidad, codigo_profesional, email, active
    - _Requisitos: 16.1, 16.2, 16.3, 16.4_

  - [ ] 6.2 Corregir método `medicosParaSelect` — eager loading y acceso a first()
    - Cambiar `with('especialidad:id,nombre')` por `with('especialidades:id,nombre')`
    - Cambiar `$medico->especialidades?->nombre` por `$medico->especialidades->first()?->nombre ?? "Sin especialidad"`
    - Asegurar que la respuesta incluye: id, nombre_completo, especialidad, codigo_profesional, email, telefono
    - _Requisitos: 12.1, 12.2, 12.3, 12.4_

- [ ] 7. Corregir UserController — validaciones de store (paciente, médico, administrativo)
  - [ ] 7.1 Estandarizar validación de creación de paciente (id_perfil = 7)
    - Campos obligatorios: name (max:255), apellido (max:255), numero_documento (unique:users), email (email|unique:users)
    - Campos opcionales con validación FK: id_tipo_documento (exists:tipos_documentos,id), id_distrito (exists:distritos,id), id_convenio (exists:convenios,id), id_ocupacion (exists:ocupaciones,id)
    - Campos opcionales sin FK: sexo, fecha_nacimiento, telefono, celular
    - Contraseña auto-generada = bcrypt(numero_documento)
    - nombre_completo = trim(name + " " + apellido)
    - Respuesta: `201 { "message": "Paciente registrado exitosamente", "user": {...} }`
    - _Requisitos: 7.1, 7.2, 7.3, 7.4, 7.5, 7.6, 7.7, 7.8, 7.9_

  - [ ] 7.2 Estandarizar validación de creación de médico (id_perfil = 5)
    - Campos obligatorios: name (max:255), apellido (max:255), numero_documento (unique:users), email (email|unique:users), password (min:6), codigo_profesional (max:50), id_especialidad (exists:especialidades,id)
    - Crear registro en medicos_especialidades con active = true
    - nombre_completo = trim(name + " " + apellido)
    - Respuesta: `201 { "message": "Médico registrado exitosamente", "user": {...} }`
    - _Requisitos: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7, 8.8, 8.9_

  - [ ] 7.3 Estandarizar validación de creación de administrativo (id_perfil != 5 && != 7)
    - Campos obligatorios: name (max:255), apellido (max:255), numero_documento (max:20|unique:users), email (email|unique:users), password (min:6|max:128), id_perfil (exists:perfiles,id)
    - Contraseña cifrada con bcrypt
    - nombre_completo = trim(name + " " + apellido)
    - Respuesta: `201 { "message": "Usuario registrado exitosamente", "user": {...} }`
    - _Requisitos: 9.1, 9.2, 9.3, 9.4_

- [ ] 8. Corregir UserController — búsqueda de pacientes y sincronización de especialidad
  - [ ] 8.1 Verificar endpoint de búsqueda de pacientes (index)
    - Confirmar que filtra solo `active = true`
    - Confirmar que parámetro `only=pacientes` filtra `id_perfil = 7`
    - Confirmar coincidencia parcial case-insensitive en numero_documento, nombre_completo, email
    - Confirmar orden por nombre_completo
    - Retornar arreglo vacío en `data` si no hay coincidencias
    - _Requisitos: 10.1, 10.2, 10.3, 10.4, 10.5, 10.6_

  - [ ] 8.2 Verificar sincronización de especialidad en update de médico
    - Confirmar que al actualizar un usuario con id_perfil = 5 y proporcionar id_especialidad, se ejecuta `sync()` en medicos_especialidades
    - La especialidad anterior se reemplaza por la nueva con active = true
    - _Requisitos: 11.1, 11.2, 11.3_

- [ ] 9. Checkpoint — Verificar correcciones de UserController
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 10. Limpiar rutas duplicadas en `routes/api.php`
  - [ ] 10.1 Eliminar bloque de rutas duplicadas fuera del middleware auth:sanctum
    - Eliminar las rutas de diagnosticos, distritos, examenes, medicamentos, ocupaciones, perfiles, tipodocumentos y signosvitales que están definidas en el primer bloque `Route::middleware('auth:sanctum')` externo (líneas ~50-190 del archivo actual)
    - Eliminar también las rutas de destinofinal duplicadas del primer bloque externo
    - Mantener SOLO las definiciones dentro del segundo grupo `auth:sanctum` interno (que tiene rutas limpias con DELETE correcto)
    - NO modificar rutas públicas (login, KPIs, admisiones públicas)
    - NO modificar rutas de admisiones, consulta médica, dashboard ni médico dentro del bloque protegido
    - _Requisitos: 13.1, 13.2, 13.3, 13.4_

  - [ ] 10.2 Agregar rutas `destroy` faltantes en catálogos dentro del bloque protegido
    - Agregar `Route::delete('/examenes/{id}', ...)` si no existe
    - Agregar `Route::delete('/medicamentos/{id}', ...)` si no existe
    - Agregar `Route::delete('/ocupaciones/{id}', ...)` si no existe
    - Agregar `Route::delete('/especialidades/{id}', ...)` si no existe
    - Asegurar que cada catálogo tiene las 5 operaciones: index, store, show, update, destroy dentro de auth:sanctum
    - _Requisitos: 13.1, 13.2_

  - [ ] 10.3 Verificar que rutas públicas se mantienen correctas
    - Confirmar que `POST /login` está fuera de auth:sanctum
    - Confirmar que los 4 KPIs públicos están fuera de auth:sanctum
    - Confirmar que las 3 rutas de admisión pública están fuera de auth:sanctum
    - _Requisitos: 14.1, 14.2, 14.3, 14.4_

- [ ] 11. Checkpoint final — Verificar rutas y protección Sanctum
  - Ensure all tests pass, ask the user if questions arise.

- [ ]* 12. Tests de propiedad y unitarios
  - [ ]* 12.1 Escribir test de propiedad: Filtrado de registros activos en catálogos
    - **Property 1: Filtrado de registros activos**
    - Crear registros con mezcla de active true/false; verificar que index() retorna solo los activos
    - **Validates: Requisitos 1.1, 1.3**

  - [ ]* 12.2 Escribir test de propiedad: Invariante de soft delete
    - **Property 2: Invariante de soft delete**
    - Ejecutar destroy() sobre registro activo; verificar que active = false y registro no fue eliminado físicamente
    - **Validates: Requisitos 2.5, 15.1, 15.4**

  - [ ]* 12.3 Escribir test de propiedad: Unicidad de nombre en catálogos
    - **Property 3: Unicidad de nombre**
    - Intentar crear/actualizar con nombre duplicado; verificar HTTP 422 y que no se creó el duplicado
    - **Validates: Requisitos 2.6**

  - [ ]* 12.4 Escribir test de propiedad: Validación de nombre
    - **Property 4: Validación de nombre — longitud y presencia**
    - Probar con string vacío, null, y >150 caracteres; verificar HTTP 422 sin cambio en BD
    - **Validates: Requisitos 2.7**

  - [ ]* 12.5 Escribir test de propiedad: Corrección del operador — idempotencia en inactivos
    - **Property 5: Corrección del operador de comparación**
    - Invocar show()/update() en registro con active=false; verificar HTTP 404 y que no se modificó el registro
    - **Validates: Requisitos 3.3, 3.4**

  - [ ]* 12.6 Escribir test de propiedad: Generación de nombre_completo
    - **Property 6: Generación de nombre_completo**
    - Crear usuario con name/apellido con espacios extra; verificar que nombre_completo = trim(name + " " + apellido)
    - **Validates: Requisitos 7.2, 8.3, 9.3**

  - [ ]* 12.7 Escribir test de propiedad: Contraseña de paciente
    - **Property 7: Contraseña de paciente = numero_documento cifrado**
    - Crear paciente; verificar Hash::check(numero_documento, user.password) === true
    - **Validates: Requisitos 7.3**

  - [ ]* 12.8 Escribir test de propiedad: Unicidad de email y numero_documento
    - **Property 8: Unicidad de email y numero_documento**
    - Intentar crear usuario con email/documento duplicado; verificar HTTP 422 sin nuevo registro
    - **Validates: Requisitos 7.5, 7.6, 8.5, 8.7**

  - [ ]* 12.9 Escribir test de propiedad: FK inválidas
    - **Property 9: Validación de referencias FK inválidas**
    - Crear usuario con FK inexistentes; verificar HTTP 422
    - **Validates: Requisitos 7.9, 8.6, 9.4**

  - [ ]* 12.10 Escribir test de propiedad: Médico crea registro en pivot
    - **Property 10: Creación de médico genera registro en medicos_especialidades**
    - Crear médico con especialidad válida; verificar registro en pivot con active=true
    - **Validates: Requisitos 8.2, 11.1**

  - [ ]* 12.11 Escribir test de propiedad: Accessor de especialidad por perfil
    - **Property 11: Accessor de especialidad por tipo de perfil**
    - Verificar que acceder a `especialidad` retorna primera especialidad si id_perfil==5, null si no
    - **Validates: Requisitos 5.4, 5.5**

  - [ ]* 12.12 Escribir test de propiedad: Búsqueda retorna solo activos
    - **Property 12: Búsqueda retorna solo usuarios activos y coincidentes**
    - Buscar con término; verificar que todos los resultados tienen active=true y coinciden con el término
    - **Validates: Requisitos 10.1, 10.2, 10.3, 10.6**

  - [ ]* 12.13 Escribir test de propiedad: Estructura de respuesta listado médicos
    - **Property 13: Estructura de respuesta de listado de médicos**
    - Verificar que cada médico retornado tiene los campos requeridos y especialidad por defecto si no tiene
    - **Validates: Requisitos 12.2, 12.3, 12.4, 16.2, 16.3, 16.4**

  - [ ]* 12.14 Escribir test de propiedad: Sincronización de especialidad
    - **Property 14: Sincronización de especialidad al actualizar médico**
    - Actualizar médico con nueva especialidad; verificar que pivot solo tiene la nueva con active=true
    - **Validates: Requisitos 11.1**

  - [ ]* 12.15 Escribir tests unitarios de humo para modelos corregidos
    - Verificar que `id_especialidad` NO está en User::$fillable
    - Verificar que `Perfil::$fillable` contiene `active`
    - Verificar que TipoDocumento no tiene método `users()`
    - Verificar que rutas CRUD de catálogos retornan 401 sin token
    - _Requisitos: 5.1, 4.1, 6.1, 13.3_

## Notes

- Las tareas marcadas con `*` son opcionales y pueden omitirse para avanzar más rápido
- Cada tarea referencia requisitos específicos para trazabilidad
- Los checkpoints permiten validación incremental
- Los tests de propiedad usan data providers con Faker (mínimo 100 iteraciones)
- NO se modifican controladores ni rutas de admisiones, consulta médica ni documentos
- El patrón de soft delete usa `active = false` (no el trait SoftDeletes de Laravel)

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2", "1.3"] },
    { "id": 1, "tasks": ["2.1", "2.2", "2.3", "2.4", "2.5", "2.6", "2.7", "2.8", "2.9", "2.10"] },
    { "id": 2, "tasks": ["4.1", "4.2", "4.3", "4.4", "4.5", "4.6", "4.7", "4.8", "4.9"] },
    { "id": 3, "tasks": ["6.1", "6.2"] },
    { "id": 4, "tasks": ["7.1", "7.2", "7.3"] },
    { "id": 5, "tasks": ["8.1", "8.2"] },
    { "id": 6, "tasks": ["10.1"] },
    { "id": 7, "tasks": ["10.2", "10.3"] },
    { "id": 8, "tasks": ["12.1", "12.2", "12.3", "12.4", "12.5", "12.6", "12.7", "12.8", "12.9", "12.10", "12.11", "12.12", "12.13", "12.14", "12.15"] }
  ]
}
```
