# Diagramas

Esta página contiene diagramas para visualizar la estructura y flujo de datos del proyecto.

## Diagrama de Clases

```mermaid
classDiagram
class Usuario {
    +String nombre
    +String email
    +void iniciarSesion()
}
class Producto {
    +String nombre
    +float precio
    +int stock
    +void actualizarStock()
}
class Pedido {
    +Date fecha
    +List<Producto> productos
    +float calcularTotal()
}
Usuario "1" --> "*" Pedido
Pedido "1" --> "*" Producto
```

## Diagrama de Secuencia

```mermaid
sequenceDiagram
participant Usuario
participant Sistema
participant BaseDeDatos

Usuario->>Sistema: Inicia sesión
Sistema->>BaseDeDatos: Verifica credenciales
BaseDeDatos-->>Sistema: Credenciales válidas
Sistema-->>Usuario: Inicio de sesión exitoso

Usuario->>Sistema: Realiza un pedido
Sistema->>BaseDeDatos: Registra pedido
BaseDeDatos-->>Sistema: Pedido registrado
Sistema-->>Usuario: Confirmación del pedido
