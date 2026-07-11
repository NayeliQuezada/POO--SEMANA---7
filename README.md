# 🍽️ Sistema de Restaurante

## Autor
Nayeli Quezada

## Descripción

Este proyecto implementa un sistema básico de gestión de restaurante utilizando Programación Orientada a Objetos (POO) en Python.

El sistema permite registrar, listar y buscar productos y clientes mediante un menú interactivo en consola.

## Características

- Registrar productos.
- Listar productos registrados.
- Buscar productos por nombre.
- Registrar clientes.
- Listar clientes registrados.
- Buscar clientes por ID.
- Uso de clases y objetos.
- Implementación de `@property` y `@setter`.
- Uso de `@dataclass`.

## Estructura del Proyecto

```text
restaurante_app/
│
├── modelos/
│   ├── __init__.py
│   ├── producto.py
│   └── cliente.py
│
├── servicios/
│   ├── __init__.py
│   └── restaurante.py
│
└── main.py
```

## Clases Implementadas

### Producto

Representa un producto dentro del sistema Restaurante.

**Atributos:**
- nombre
- categoria
- precio
- disponible

**Métodos principales:**
- mostrar_informacion()

---

### Cliente

Representa un cliente registrado en el sistema.

**Atributos:**
- nombre
- correo
- id_cliente

**Métodos principales:**
- mostrar_informacion()

---

### Restaurante

Administra los productos y clientes registrados.

**Métodos principales:**
- registrar_producto()
- listar_productos()
- buscar_producto()
- registrar_cliente()
- listar_clientes()
- buscar_cliente()

## Reflexión
Durante el desarrollo de este proyecto se fortalecieron los conocimientos sobre Programación Orientada a Objetos en Python, aplicando conceptos como clases, objetos, encapsulamiento y modularización del código. También se aprendió la importancia de validar información mediante propiedades y de utilizar herramientas modernas como @dataclass para simplificar la creación de clases.
La implementación del sistema permitió comprender cómo organizar un proyecto de software de manera estructurada, facilitando el mantenimiento, la reutilización del código y el desarrollo de soluciones más eficientes y escalables.
