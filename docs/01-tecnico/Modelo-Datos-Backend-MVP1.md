# Modelo de Datos Backend MVP1

**Proyecto:** Sistema Hospitalar  
**Repositorio backend:** `halrrik/sistema-hospitalar`  
**Tipo:** Documento técnico de referencia  
**Estado:** Borrador inicial para discovery backend  

## Objetivo

Visualizar el modelo relacional base del backend para identificar el núcleo funcional del MVP1, posibles redundancias y componentes que pueden quedar fuera del primer paquete de estabilización.

Este documento no reemplaza las migraciones reales del backend. Debe ser usado como mapa de lectura, discusión y priorización.

## Modelo relacional MVP1 propuesto

```mermaid
erDiagram

    USERS {
        bigint id PK
        string name
        string apellido
        string nombre_completo
        string numero_documento
        bigint id_tipo_documento FK
        bigint id_perfil FK
        bigint id_ocupacion FK
        bigint id_distrito FK
        bigint id_convenio FK
        string telefono
        string celular
        string email
        string sexo
        date fecha_nacimiento
        string codigo_profesional
        boolean active
    }

    PERFILES {
        bigint id PK
        string nombre
        boolean active
    }

    TIPOS_DOCUMENTOS {
        bigint id PK
        string nombre
        boolean active
    }

    OCUPACIONES {
        bigint id PK
        string nombre
        boolean active
    }

    DISTRITOS {
        bigint id PK
        string nombre
        boolean active
    }

    CONVENIOS {
        bigint id PK
        string nombre
        boolean active
    }

    ESPECIALIDADES {
        bigint id PK
        string nombre
        boolean active
    }

    MEDICOS_ESPECIALIDADES {
        bigint id PK
        bigint id_medico FK
        bigint id_especialidad FK
        boolean active
    }

    ADMISIONES {
        bigint id PK
        bigint id_paciente FK
        bigint id_medico FK
        bigint id_usuario FK
        bigint id_convenio FK
        bigint id_especialidad FK
        date fecha_admision
        time hora_admision
        string estado
        boolean codigo_rojo
        text sintomas
        bigint id_destino_final FK
        text motivo_destino
    }

    SIGNOS_VITALES {
        bigint id PK
        bigint id_admision FK
        string presion_arterial
        int frecuencia_cardiaca
        int frecuencia_respiratoria
        decimal temperatura
        int saturacion_oxigeno
        decimal peso
        decimal talla
        decimal imc
    }

    CONSULTAS {
        bigint id PK
        bigint admision_id FK
        timestamp inicio_at
        timestamp fin_at
    }

    ADMISION_ANOTACIONES {
        bigint id PK
        bigint admision_id FK
        text texto
    }

    DIAGNOSTICOS {
        bigint id PK
        string nombre
        boolean active
    }

    ADMISIONES_DIAGNOSTICOS {
        bigint id PK
        bigint id_admision FK
        bigint id_diagnostico FK
        text indicaciones_medicas
    }

    EXAMENES {
        bigint id PK
        string nombre
        boolean active
    }

    ADMISION_EXAMEN {
        bigint id PK
        bigint admision_id FK
        bigint examen_id FK
        text observacion
    }

    MEDICAMENTOS {
        bigint id PK
        string nombre
        boolean active
    }

    RECETAS_ADMISION {
        bigint id PK
        bigint admision_id FK
        bigint remedio_id FK
        text dosis
    }

    DESTINOS_FINALES {
        bigint id PK
        string nombre
        boolean active
    }

    USERS ||--o{ ADMISIONES : "paciente"
    USERS ||--o{ ADMISIONES : "medico"
    USERS ||--o{ ADMISIONES : "usuario_registra"

    PERFILES ||--o{ USERS : "define perfil"
    TIPOS_DOCUMENTOS ||--o{ USERS : "tipo documento"
    OCUPACIONES ||--o{ USERS : "ocupacion"
    DISTRITOS ||--o{ USERS : "distrito"
    CONVENIOS ||--o{ USERS : "convenio actual"

    USERS ||--o{ MEDICOS_ESPECIALIDADES : "medico"
    ESPECIALIDADES ||--o{ MEDICOS_ESPECIALIDADES : "especialidad"

    CONVENIOS ||--o{ ADMISIONES : "convenio"
    ESPECIALIDADES ||--o{ ADMISIONES : "especialidad"
    DESTINOS_FINALES ||--o{ ADMISIONES : "destino final"

    ADMISIONES ||--o| SIGNOS_VITALES : "triage"
    ADMISIONES ||--o| CONSULTAS : "consulta"
    ADMISIONES ||--o| ADMISION_ANOTACIONES : "anotaciones"

    ADMISIONES ||--o{ ADMISIONES_DIAGNOSTICOS : "diagnosticos"
    DIAGNOSTICOS ||--o{ ADMISIONES_DIAGNOSTICOS : "catalogo"

    ADMISIONES ||--o{ ADMISION_EXAMEN : "examenes solicitados"
    EXAMENES ||--o{ ADMISION_EXAMEN : "catalogo"

    ADMISIONES ||--o{ RECETAS_ADMISION : "receta simple"
    MEDICAMENTOS ||--o{ RECETAS_ADMISION : "medicamento"
```

## Componentes recomendados para MVP1

Mantener en el alcance inicial:

- `users`
- `perfiles`
- `tipos_documentos`
- `ocupaciones`
- `distritos`
- `convenios`
- `especialidades`
- `medicos_especialidades`
- `admisiones`
- `signos_vitales`
- `consultas`
- `admision_anotaciones`
- `diagnosticos`
- `admisiones_diagnosticos`
- `examenes`
- `admision_examen`
- `medicamentos`
- `recetas_admision`
- `destinos_finales`

## Componentes candidatos a diferir o revisar

### `perfil_user`

Permite múltiples perfiles por usuario. Puede resolver el caso futuro de un médico que también sea paciente, pero para MVP1 agrega complejidad. En MVP1 se recomienda mantener `users.id_perfil` como perfil principal.

### `recetas_medicas` y `recetas_medicamentos`

Existe una estructura más formal de receta médica. Para MVP1 se recomienda usar `recetas_admision` como receta simple por admisión, medicamento y dosis. La estructura formal puede quedar para evolución posterior si se requiere prescripción más robusta.

### `resultados_examenes`

Solicitar exámenes puede ser parte de MVP1. Registrar resultados de exámenes puede diferirse a MVP2, salvo que la clínica necesite registrar resultados desde el primer uso operativo.

### `historial_convenios`

El convenio actual del paciente es suficiente para MVP1. El historial de cambios de convenio puede ser diferido.

### Dashboards avanzados

Para MVP1 se recomienda dashboard básico. Métricas avanzadas por especialidad, médico, períodos históricos o tendencias pueden quedar para MVP2.

## Deudas técnicas detectadas

- Validar campos usados en Models pero no confirmados en migrations leídas, como `active`, `nombre_completo`, `id_especialidad`, `created_by` y `updated_by`.
- Revisar mezcla de nombres de foreign keys: `id_admision` vs `admision_id`, `id_medico` vs `medico_id`.
- Revisar relación `SignoVital::users()`, porque el nombre del método no coincide con la relación declarada.
- Definir una única estructura oficial para recetas en MVP1.
- Confirmar si `perfil_user` queda fuera del MVP1 o si será activado como modelo oficial de múltiples perfiles.

## Decisión operativa inicial

El MVP1 debe priorizar el flujo clínico mínimo estable:

1. Registro de usuario/paciente/médico.
2. Catálogos básicos.
3. Admisión o agendamiento.
4. Registro de signos vitales.
5. Inicio y cierre de consulta.
6. Diagnóstico, anotaciones, exámenes solicitados y receta simple.
7. Destino final de la admisión.
