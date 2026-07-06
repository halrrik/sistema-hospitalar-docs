# Flujo de Usuario MVP1

## Flujo principal

```text
Paciente llega presencialmente o llama para agendar.
Recepción busca al paciente por número de documento o nombre.
Si el paciente no existe, recepción lo registra.
Recepción crea una admisión o agendamiento.
Paciente pasa por triagem.
Se registran signos vitales.
Médico ve su lista de pacientes/admisiones.
Médico inicia consulta.
Sistema registra inicio de atención.
Médico registra información clínica.
Médico puede emitir diagnóstico, receta, solicitud de exámenes o encaminamiento.
Médico finaliza consulta.
Sistema registra fin de atención y duración.
Atención queda disponible en el histórico del paciente.
Documentos quedan disponibles para impresión o PDF.
```

## Identificador funcional del prontuario

Por solicitud del cliente, el `numero_documento` del paciente será usado como identificador visible de la historia clínica o prontuario.

Recomendación técnica:

- usar `users.id` como clave interna;
- usar `users.numero_documento` como identificador funcional, índice de búsqueda y referencia visible;
- no usar `numero_documento` como llave técnica principal de todas las relaciones.

## Histórico del paciente para MVP1

Mientras no exista una tabla formal de historia clínica, el histórico se reconstruye desde:

```text
users
admisiones
consultas
signos_vitales
admisiones_diagnosticos
recetas_admision
admision_examen
admision_encaminamiento
admision_anotaciones
```

## Roles del flujo

### Recepción

Busca o registra pacientes y crea admisiones/agendamientos.

### Enfermería o triagem

Registra signos vitales asociados a la admisión.

### Médico

Visualiza sus admisiones, inicia consulta, registra datos clínicos y finaliza atención.

### Administración

Consulta información operativa y reportes básicos.
