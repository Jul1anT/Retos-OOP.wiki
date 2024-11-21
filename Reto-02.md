## Diagrama de Clases

El siguiente diagrama representa la relación entre las clases `Persona`, `Empleado`, `Proveedor`, `Producto`, `Caja`, `Venta` y `Devolución` en un sistema de caja de una tienda.

```mermaid
classDiagram
    direction TB
    class Persona{
        +id
        +nombre
        +direccion
    }
    class Empleado{
        +Cargo
        +vender()
    }
    class Proveedor{
        +telefono
        +modificar_stock()
    }
    class Producto{
        +id_producto
        +nombre
        +precio
        +descripcion
        +stock
        +actualizar_stock()
    }
    class Caja{
        +monto
        +fecha
        +registra()
    }
    class Venta{
        +id_venta
        +fecha
        +cantidad_producto
        +cantidad
        +total
        +calcular_total()
    }
    class Devolucion{
        +motivo
        +fecha_devolucion
        +revierte_venta()
    }

    Persona <|-- Empleado
    Persona <|-- Proveedor
    Devolucion <|-- Venta

    Empleado "1" --> "*" Venta : vende()
    Empleado "1" --> "*" Devolucion : revierte_venta()
    Proveedor "1" --> "*" Producto : modifica_stock()
    Venta "1" --> "1" Caja : registra()
    Venta "1" --> "*" Producto : contiene()
    Devolucion "1" --> "1" Caja : registra()
    Devolucion "1" --> "1" Producto : modifica_stock()

```