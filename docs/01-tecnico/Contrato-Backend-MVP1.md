# Contrato Backend MVP1

## Stack oficial

- Laravel 12
- PHP 8.2+
- MySQL
- Laravel Sanctum
- API REST
- Desarrollo local con XAMPP, phpMyAdmin y PowerShell
- Producción futura en Hostinger

## Reglas de contrato

1. El backend es la fuente de verdad para reglas, validaciones, relaciones y persistencia.
2. El front consume la API, pero no debe definir la regla de negocio.
3. Las respuestas de API deben ser consistentes.
4. Kiro debe validar rutas existentes antes de crear rutas nuevas.
5. No se deben romper rutas usadas por el front sin registrar compatibilidad o migración.
6. La autenticación protegida debe mantenerse con Sanctum.

## Formato sugerido de respuesta API

### Éxito

```json
{
  "success": true,
  "message": "Operación realizada correctamente.",
  "data": {}
}
```

### Error de validación

```json
{
  "success": false,
  "message": "Datos inválidos.",
  "errors": {}
}
```

### Error controlado

```json
{
  "success": false,
  "message": "No fue posible completar la operación."
}
```

## Regla de compatibilidad

Si existe una ruta legacy usada por el front, Kiro no debe eliminarla en el primer paquete. Puede crear una ruta nueva estandarizada y mantener alias temporal, dejando nota técnica.
