# Ruta de Aprendizaje

Planificador de aprendizaje de ocho semanas con módulos editables, temario, recursos, certificados y seguimiento del progreso.

## Vista previa

![Panel con mapa de ocho semanas y progreso de un perfil ficticio](vista-real.png)

Captura de la interfaz en ejecución con datos de demostración.

## Funcionalidades

- Organiza temas y recursos por módulo.
- Marca el progreso y adjunta enlaces o certificados.
- Ajusta el perfil y la apariencia de la interfaz.

## Arquitectura y datos

```mermaid
flowchart LR
  Persona --> App[Interfaz web]
  App --> Cache[Almacenamiento local]
  App --> Estado[(Supabase: ruta_state)]
  App --> Archivos[Supabase Storage: ruta-files]
```

La tabla `ruta_state` guarda el estado en JSON, con un identificador y fecha de actualización. El bucket `ruta-files` almacena archivos. La interfaz usa HTML, CSS y JavaScript.

## Cómo probarlo

Abre [index.html](index.html) con un servidor estático. Para probar la sincronización, usa una instancia Supabase dedicada y revisa el esquema de [supabase_setup.sql](supabase_setup.sql). Ese archivo define políticas para acceso anónimo y un bucket público. Usa datos y certificados ficticios en la demostración.

```mermaid
sequenceDiagram
  actor U as Persona
  participant A as Aplicación
  participant L as Almacenamiento local
  participant S as Supabase
  U->>A: Marcar un tema
  A->>L: Guardar el progreso local
  opt Sincronización activa
    A->>S: Actualizar el estado
  end
  A-->>U: Mostrar el progreso actualizado
```
