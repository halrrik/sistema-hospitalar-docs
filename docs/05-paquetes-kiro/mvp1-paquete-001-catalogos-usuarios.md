# Paquete Kiro 001 - Catálogos y Usuarios

## Objetivo

Validar y estabilizar la raíz del backend para permitir cadastro de pacientes, médicos y usuarios administrativos.

## Alcance

- Catálogos base.
- Tabla `users`.
- Perfiles simples por `users.id_perfil`.
- Relación médico-especialidad.
- Búsqueda de paciente por número de documento y nombre.

## Tablas involucradas

- `users`
- `perfiles`
- `tipos_documentos`
- `ocupaciones`
- `distritos`
- `convenios`
- `especialidades`
- `medicos_especialidades`

## Tareas para Kiro

1. Revisar migrations y Models de las tablas del alcance.
2. Confirmar campos usados en Models y existencia en base de datos.
3. Validar CRUDs existentes.
4. Corregir inconsistencias sin cambiar regla funcional.
5. Garantizar búsqueda de paciente por `numero_documento`, nombre y apellido.
6. Garantizar que médicos puedan asociarse a especialidades.
7. Mantener `perfil_user` fuera del flujo MVP1, salvo validación explícita.

## Criterios de aceptación

- Se puede crear paciente.
- Se puede crear médico.
- Se puede listar pacientes.
- Se puede buscar paciente por documento.
- Se puede asociar médico a especialidad.
- Los catálogos necesarios aparecen como opciones válidas.

## Fuera de alcance

- Múltiples perfiles por usuario.
- Portal del paciente.
- Permisos granulares avanzados.
