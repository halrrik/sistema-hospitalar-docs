# Checklist Homologación Backend MVP1

## Catálogos

- [ ] Perfiles listan correctamente.
- [ ] Tipos de documento listan correctamente.
- [ ] Ocupaciones listan correctamente.
- [ ] Distritos listan correctamente.
- [ ] Convenios listan correctamente.
- [ ] Especialidades listan correctamente.
- [ ] Diagnósticos listan correctamente.
- [ ] Exámenes listan correctamente.
- [ ] Medicamentos listan correctamente.
- [ ] Destinos finales listan correctamente.

## Usuarios

- [ ] Crear paciente.
- [ ] Crear médico.
- [ ] Crear usuario administrativo.
- [ ] Buscar paciente por número de documento.
- [ ] Buscar paciente por nombre/apellido.
- [ ] Asociar médico a especialidad.
- [ ] No duplicar número de documento.

## Admisión

- [ ] Crear admisión inmediata.
- [ ] Crear admisión programada.
- [ ] Listar admisiones.
- [ ] Ver detalle de admisión.
- [ ] Editar admisión.
- [ ] Estado inicial definido.
- [ ] Admisión asignada aparece para el médico correcto.

## Triagem

- [ ] Registrar signos vitales.
- [ ] Editar signos vitales.
- [ ] Ver signos vitales en admisión.
- [ ] Ver signos vitales en consulta médica.
- [ ] IMC consistente.

## Consulta médica

- [ ] Médico lista sus admisiones.
- [ ] Médico inicia consulta.
- [ ] Sistema registra `inicio_at`.
- [ ] Médico guarda anotaciones.
- [ ] Médico guarda diagnóstico.
- [ ] Médico guarda receta simple.
- [ ] Médico solicita exámenes.
- [ ] Médico registra encaminamiento.
- [ ] Médico puede finalizar sin emitir documentos.
- [ ] Sistema registra `fin_at`.
- [ ] Sistema calcula duración.
- [ ] Estado final de admisión consistente.

## Documentos

- [ ] Resumen de atención usa layout común.
- [ ] Receta usa layout común.
- [ ] Solicitud de exámenes usa layout común.
- [ ] Encaminamiento usa layout común.
- [ ] Documentos se imprimen desde navegador.
- [ ] Documentos son compatibles con PDF.

## Histórico

- [ ] Histórico se consulta por paciente.
- [ ] Histórico se consulta por número de documento.
- [ ] Histórico muestra admisiones cerradas.
- [ ] Histórico muestra datos clínicos asociados.

## Seguridad mínima

- [ ] Rutas protegidas usan Sanctum cuando corresponde.
- [ ] No se exponen endpoints sensibles sin autenticación.
- [ ] No se cambia la estrategia de autenticación sin aprobación.

## Cierre de homologación

- [ ] No hay cambios fuera de alcance.
- [ ] No se rompió contrato usado por el front.
- [ ] Las refactorizaciones están justificadas.
- [ ] Las deudas técnicas restantes están documentadas.
