# Paquete de Documentación MVP1 Backend - Sistema Hospitalar

**Uso:** paquete base para Kiro, desarrollo, validación, refactorización controlada y homologación.  
**Alcance:** backend Laravel 12, PHP 8.2+, MySQL, API REST, Sanctum.  
**Idioma del proyecto:** español.

## Cómo usar este paquete

1. Leer primero `00-indice.md`.
2. Revisar el modelo de datos en `docs/01-tecnico/Modelo-Datos-Backend-MVP1.md`.
3. Validar flujo de usuario en `docs/02-discovery-y-brechas/Flujo-Usuario-MVP1.md`.
4. Ejecutar por paquetes Kiro, no por cambios masivos.
5. Usar el checklist de homologación antes de aprobar cambios.

## Regla principal

Kiro no debe rediseñar el producto. Debe validar, corregir y refactorizar donde sea necesario respetando el flujo MVP1 aprobado.

Refactorización permitida: limpiar duplicaciones, corregir relaciones, estandarizar respuestas, mejorar validaciones y reducir riesgo sin cambiar la regla de negocio.

Refactorización no permitida sin aprobación: cambiar flujo funcional, cambiar contratos de API usados por el front, eliminar campos existentes, crear tablas nuevas innecesarias o reemplazar el modelo de autenticación.
