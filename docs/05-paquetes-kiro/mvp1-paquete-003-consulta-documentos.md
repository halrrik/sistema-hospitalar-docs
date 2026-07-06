# Paquete Kiro 003 - Consulta Médica y Documentos

## Objetivo

Estabilizar el inicio, registro y cierre de consulta médica, incluyendo emisión de documentos clínicos básicos.

## Alcance

- Lista de admisiones del médico.
- Inicio de consulta.
- Registro de anotaciones.
- Registro de diagnóstico.
- Registro de receta simple.
- Solicitud de exámenes.
- Encaminamiento médico.
- Finalización de consulta.
- Documentos HTML/CSS para impresión/PDF.
- Histórico del paciente.

## Tablas involucradas

- `consultas`
- `admision_anotaciones`
- `admisiones_diagnosticos`
- `recetas_admision`
- `admision_examen`
- `admision_encaminamiento`
- `admisiones`
- `users`

## Reglas funcionales

- El médico puede registrar diagnóstico, receta, exámenes, encaminamiento o ninguno.
- El sistema no debe obligar todos los documentos.
- Al finalizar consulta, se registra `fin_at`.
- La duración se calcula entre `inicio_at` y `fin_at`.
- Los documentos registrados quedan disponibles para impresión o PDF.

## Tareas para Kiro

1. Validar que una admisión tenga una única consulta activa/finalizada en MVP1.
2. Validar creación de `consulta` con `inicio_at`.
3. Validar cierre de consulta con `fin_at`.
4. Validar persistencia de anotaciones, diagnósticos, receta, exámenes y encaminamiento.
5. Elegir y mantener estructura simple de receta para MVP1: `recetas_admision`.
6. Crear o validar layout común HTML/CSS para documentos.
7. Garantizar histórico del paciente desde datos existentes.

## Criterios de aceptación

- Médico inicia consulta.
- Médico guarda datos clínicos opcionales.
- Médico finaliza consulta.
- Sistema calcula duración.
- Documentos aplicables pueden visualizarse o imprimirse.
- Histórico del paciente muestra la atención cerrada.

## Fuera de alcance

- Firma digital avanzada.
- Prescripción médica formal compleja.
- Resultados de laboratorio.
- Notificaciones automáticas.
