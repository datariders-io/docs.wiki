# Diagrama ER (Entidad-Relación)

Este diagrama ER ilustra la estructura del modelo de base de datos dimensional implementado en este proyecto. Es una herramienta clave para comprender las relaciones entre las distintas entidades y cómo se organizan los datos.

## Diagrama ER

```mermaid
erDiagram
    FactTable {
        int id "Llave primaria"
        int dimension1_id
        int dimension2_id
        float metric1
        float metric2
    }

    Dimension1 {
        int id "Llave primaria"
        string name
        string description
    }

    Dimension2 {
        int id "Llave primaria"
        string category
        string details
    }

    FactTable ||--o{ Dimension1 : "Contiene"
    FactTable ||--o{ Dimension2 : "Contiene"
```

## Descripción

1. **FactTable**:
   - Contiene las métricas principales y claves foráneas que conectan con las dimensiones.
   - Ejemplo de métricas: `metric1`, `metric2`.

2. **Dimension1**:
   - Representa una dimensión del análisis.
   - Contiene atributos como `name` y `description`.

3. **Dimension2**:
   - Representa otra dimensión del análisis.
   - Contiene atributos como `category` y `details`.

## Usos del Diagrama

- **Comprensión del Modelo**: Ayuda a visualizar cómo las tablas están relacionadas entre sí.
- **Diseño y Modificación**: Proporciona una referencia para ajustar el modelo según las necesidades.

---

Si tienes preguntas o necesitas más detalles sobre el modelo, consulta la sección de [Primeros Pasos](./Inicio) o abre un issue en el repositorio principal.
