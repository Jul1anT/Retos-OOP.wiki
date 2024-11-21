```mermaid
classDiagram
    Persona <|-- Empleado
    Persona <|-- Proveedor
    Devolucion <|-- Venta

    class Persona{
        +id
    }
    class Empleado{
        +Cargo
    }
    class Proveedor{
        +telefono
    }
    class Producto{
        +id_producto
        +stock
    }
    class Caja{
        +monto
        +fecha
    }
    class Venta{
        +fecha
        +num_producto
        +cantidad
    }
    class Devolucion{
        +motivo
    }

    Empleado "1" --> "*" Venta : vende()
    Empleado "1" --> "*" Devolucion : revierte_venta()
    Proveedor "1" --> "*" Producto : modifica_stock()
    Venta "1" --> "1" Caja : registra()
    Venta "1" --> "*" Producto : modifica_stock()
    Devolucion "1" --> "1" Caja : registra()
    Devolucion "1" --> "1" Producto : modifica_stock()
```