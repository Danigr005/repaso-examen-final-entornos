# Ejercicio 2 - Diagrama de Casos de Uso: Tienda de Belleza

## Tabla de Análisis

| Actor | Rol | Interno / Externo | Casos de uso asociados |
| :--- | :--- | :--- | :--- |
| **Cliente** | Realiza compras y gestiona su carrito | Interno | Registrarse, Iniciar sesión, Ver catálogo, Seleccionar producto, Añadir al carrito, Consultar resumen, Realizar pago |
| **Administrador** | Gestiona el catálogo y los pedidos | Interno | Gestionar productos, Revisar pedidos |
| **Banco** | Valida pagos con tarjeta | Externo | Validar pago con tarjeta |

## Pistas para resolverlo

- Un actor es quien interactúa con el sistema.
- Una función del sistema se representa como un caso de uso.
- Los casos de uso se dibujan con óvalos.
- Los actores se colocan fuera del sistema.
- El banco es un actor externo porque no pertenece a la tienda, pero participa en el pago.

## Diseño del Diagrama de Casos de Uso

```mermaid
useCaseDiagram
    actor "Cliente" as C
    actor "Administrador" as A
    actor "Banco" as B <<external>>

    package "Aplicación Tienda de Belleza" {
        usecase "Registrarse" as UC1
        usecase "Iniciar sesión" as UC2
        usecase "Ver catálogo" as UC3
        usecase "Seleccionar producto" as UC4
        usecase "Comprobar disponibilidad" as UC5
        usecase "Añadir al carrito" as UC6
        usecase "Consultar resumen de pedido" as UC7
        usecase "Realizar pago" as UC8
        usecase "Gestionar productos" as UC9
        usecase "Revisar pedidos" as UC10
        usecase "Validar pago con tarjeta" as UC11
    }

    C --> UC1
    C --> UC2
    C --> UC3
    C --> UC4
    C --> UC6
    C --> UC7
    C --> UC8
    
    A --> UC9
    A --> UC10
    
    UC4 ..> UC5 : <<include>>
    UC8 ..> UC11 : <<include>>
    UC11 -- B
```
