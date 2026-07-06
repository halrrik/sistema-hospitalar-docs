# Features MVP1 Backend

## MVP1-BE-FEAT-001 - Catálogos base

**Objetivo:** mantener datos auxiliares necesarios para registrar usuarios, pacientes, médicos y admisiones.

**Incluye:** perfiles, tipos de documento, ocupaciones, distritos, convenios, especialidades, destinos finales, diagnósticos, exámenes y medicamentos.

**Criterio de aceptación:** cada catálogo definido para MVP1 debe permitir listar, crear, editar y desactivar o eliminar según el patrón actual del backend.

## MVP1-BE-FEAT-002 - Usuarios, pacientes y médicos

**Objetivo:** registrar personas del sistema usando `users` como tabla base.

**Incluye:** pacientes, médicos, recepcionistas, administradores y relación médico-especialidad.

**Criterio de aceptación:** un paciente puede ser buscado por número de documento o nombre; un médico puede ser asociado a una o más especialidades.

## MVP1-BE-FEAT-003 - Admisión y agendamiento

**Objetivo:** crear una admisión para atención inmediata o programada.

**Incluye:** paciente, médico, especialidad, convenio, fecha, hora, usuario que registra, estado y motivo/síntomas iniciales.

**Criterio de aceptación:** una admisión debe quedar disponible para triagem y para la lista del médico correspondiente.

## MVP1-BE-FEAT-004 - Triagem y signos vitales

**Objetivo:** registrar signos vitales asociados a una admisión.

**Incluye:** presión arterial, frecuencia cardíaca, frecuencia respiratoria, temperatura, saturación de oxígeno, peso, talla e IMC.

**Criterio de aceptación:** los signos vitales se guardan, se pueden actualizar y se muestran en la atención médica.

## MVP1-BE-FEAT-005 - Consulta médica

**Objetivo:** permitir que el médico inicie, registre y finalice una atención.

**Incluye:** inicio, fin, duración, anotaciones, diagnóstico, receta, exámenes, encaminamiento y cierre.

**Criterio de aceptación:** al finalizar, el sistema registra `fin_at`, calcula duración y deja la atención en el histórico.

## MVP1-BE-FEAT-006 - Documentos emitidos

**Objetivo:** generar documentos clínicos desde datos registrados.

**Incluye:** resumen de atención, receta simple, solicitud de exámenes y encaminamiento.

**Criterio de aceptación:** los documentos usan layout HTML/CSS común compatible con impresión y PDF.

## MVP1-BE-FEAT-007 - Histórico del paciente

**Objetivo:** visualizar atenciones previas del paciente.

**Incluye:** admisiones, consultas, signos vitales, diagnósticos, recetas, exámenes y encaminamientos.

**Criterio de aceptación:** se puede recuperar el histórico usando el paciente o su número de documento.
