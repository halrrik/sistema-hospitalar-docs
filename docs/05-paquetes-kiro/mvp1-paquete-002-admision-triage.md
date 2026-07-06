# Paquete Kiro 002 - Admisión y Triagem

## Objetivo

Estabilizar el flujo desde la creación de admisión/agendamiento hasta el registro de signos vitales.

## Alcance

- Crear admisión.
- Listar admisiones.
- Editar datos básicos de admisión.
- Registrar signos vitales.
- Mostrar signos vitales en detalle de admisión o consulta.

## Tablas involucradas

- `admisiones`
- `signos_vitales`
- `users`
- `convenios`
- `especialidades`
- `destinos_finales`

## Reglas funcionales

- La admisión puede representar atención inmediata o programada.
- Debe tener paciente, médico, especialidad, convenio, fecha y hora.
- Los signos vitales pertenecen a una admisión.
- El médico debe poder ver los signos vitales durante la consulta.

## Tareas para Kiro

1. Validar relación `Admision -> paciente`.
2. Validar relación `Admision -> médico`.
3. Validar relación `Admision -> signoVital`.
4. Revisar estados de admisión existentes.
5. Validar endpoints de creación, listado, edición y detalle.
6. Validar que signos vitales se guarden y se recuperen correctamente.
7. Revisar relación incorrecta o confusa en `SignoVital::users()`.

## Criterios de aceptación

- Recepción puede crear una admisión.
- Una admisión aparece en la lista correspondiente.
- Triagem puede registrar signos vitales.
- Signos vitales aparecen vinculados a la admisión.
- No se pierden datos al editar signos vitales.

## Fuera de alcance

- Resultado de exámenes.
- Facturación.
- Portal del paciente.
