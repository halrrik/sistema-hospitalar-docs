# Brechas y Redundancias Backend MVP1

## Redundancias detectadas

### `users.id_perfil` vs `perfil_user`

Para MVP1 se recomienda usar `users.id_perfil` como perfil principal. La tabla `perfil_user` queda como candidata futura para múltiples perfiles por usuario.

Riesgo: activar ambas estrategias al mismo tiempo puede generar reglas inconsistentes.

### `recetas_admision` vs `recetas_medicas` + `recetas_medicamentos`

Para MVP1 se recomienda usar `recetas_admision` como receta simple vinculada directamente a la admisión.

La estructura `recetas_medicas` + `recetas_medicamentos` puede quedar como evolución futura si se necesita prescripción formal más robusta.

### `resultados_examenes`

Solicitar exámenes puede ser MVP1. Registrar resultados de exámenes puede ser MVP2, salvo necesidad inmediata de la clínica.

### `historial_convenios`

El convenio actual del paciente es suficiente para MVP1. El historial puede diferirse.

## Brechas técnicas

- Confirmar si todos los campos usados en Models existen en migrations.
- Revisar mezcla entre `id_admision` y `admision_id`.
- Revisar relación incorrecta o confusa en `SignoVital::users()`.
- Definir estado final exacto de admisión después de finalizar consulta.
- Definir si los documentos emitidos se guardan como registros o se generan bajo demanda.

## Regla para Kiro

No corregir todas las brechas en un único cambio masivo. Separar en paquetes pequeños y homologables.
