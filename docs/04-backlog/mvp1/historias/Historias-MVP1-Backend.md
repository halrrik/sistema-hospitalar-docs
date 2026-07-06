# Historias MVP1 Backend

## MVP1-CAT-US-001 - Mantener catálogos base

Como administrador o usuario autorizado, quiero listar, crear y editar catálogos base para que el sistema tenga datos válidos para usuarios y admisiones.

**Criterios de aceptación:**

- Los catálogos MVP1 responden por API.
- No se crean duplicados evidentes por nombre.
- Los registros inactivos no deben aparecer en selects operativos, salvo endpoint administrativo.

## MVP1-USR-US-001 - Registrar paciente

Como recepción, quiero registrar un paciente para crear admisiones y mantener su histórico.

**Criterios de aceptación:**

- El paciente se guarda en `users`.
- El número de documento debe ser único.
- Se asocian tipo de documento, ocupación, distrito, convenio y perfil paciente.
- El nombre completo se genera o se expone de forma consistente.

## MVP1-USR-US-002 - Buscar paciente

Como recepción, quiero buscar un paciente por número de documento o nombre para evitar duplicidad.

**Criterios de aceptación:**

- La búsqueda permite encontrar paciente por `numero_documento`.
- La búsqueda permite encontrar paciente por nombre o apellido.
- Si no existe, el sistema permite crear nuevo paciente.

## MVP1-USR-US-003 - Registrar médico y especialidades

Como administrador, quiero registrar médicos y asociarlos a especialidades para asignarlos a admisiones.

**Criterios de aceptación:**

- El médico se guarda en `users` con perfil médico.
- Se puede asociar una o más especialidades.
- El médico activo aparece en listas de selección.

## MVP1-ADM-US-001 - Crear admisión o agendamiento

Como recepción, quiero crear una admisión para atención inmediata o programada.

**Criterios de aceptación:**

- La admisión tiene paciente, médico, especialidad, convenio, fecha y hora.
- La admisión nace con estado inicial definido para MVP1.
- La admisión queda disponible para triagem.

## MVP1-TRI-US-001 - Registrar signos vitales

Como triagem, quiero registrar signos vitales de una admisión para que el médico los vea durante la consulta.

**Criterios de aceptación:**

- Los signos vitales quedan asociados a la admisión.
- Se permite actualizar signos vitales si hay corrección.
- El IMC se guarda o calcula de forma consistente.

## MVP1-MED-US-001 - Listar admisiones del médico

Como médico, quiero ver mis admisiones o pacientes del día para iniciar atención.

**Criterios de aceptación:**

- El médico ve solo las admisiones asignadas a él o según permiso definido.
- La lista muestra paciente, hora, especialidad y estado.

## MVP1-MED-US-002 - Iniciar consulta

Como médico, quiero iniciar una consulta para registrar el comienzo del atendimento.

**Criterios de aceptación:**

- Se registra `inicio_at`.
- No se debe duplicar consulta para la misma admisión.
- La admisión cambia a estado compatible con atención en curso.

## MVP1-MED-US-003 - Registrar datos clínicos opcionales

Como médico, quiero registrar diagnóstico, anotaciones, receta, exámenes o encaminamiento según corresponda.

**Criterios de aceptación:**

- Ningún bloque clínico es obligatorio salvo que se defina regla específica.
- El médico puede guardar uno, varios o ninguno.
- Los datos quedan asociados a la admisión.

## MVP1-MED-US-004 - Finalizar consulta

Como médico, quiero finalizar la consulta para cerrar el atendimento y liberar documentos.

**Criterios de aceptación:**

- Se registra `fin_at`.
- Se calcula duración desde `inicio_at` hasta `fin_at`.
- La admisión queda cerrada o completada según regla MVP1.
- Los documentos aplicables quedan disponibles.

## MVP1-DOC-US-001 - Generar documentos con layout común

Como sistema, quiero generar documentos clínicos con layout común para impresión o PDF.

**Criterios de aceptación:**

- Todos los documentos usan HTML/CSS compartido.
- El documento incluye datos de paciente, médico, fecha, identificación de admisión y cuerpo.
- El documento se puede imprimir desde navegador.

## MVP1-HIS-US-001 - Consultar histórico del paciente

Como médico, quiero consultar el histórico del paciente para revisar atenciones anteriores.

**Criterios de aceptación:**

- El histórico se obtiene por paciente o número de documento.
- Incluye admisiones y datos clínicos asociados.
- No depende de una tabla formal de historia clínica para MVP1.
