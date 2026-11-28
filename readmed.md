# TallerMecánico (TallerExpress)

Aplicación web desarrollada con **Python**, **Django** y **Bootstrap 5** para gestionar órdenes de servicio, clientes, vehículos y mecánicos dentro de un taller mecánico.

## Descripción general del proyecto

**TallerMecánico** centraliza la operación diaria del taller mediante un módulo CRUD de órdenes de servicio (`ordenes`). Permite consultar las órdenes activas o históricas de forma paginada, registrar nuevas órdenes, editar información existente y eliminar registros de forma controlada, apoyándose en validaciones de negocio y una interfaz web clara.

## Módulos y funcionalidades

- **Gestión de órdenes de servicio (`ordenes`):**
  - **Listado paginado (`lista_ordenes`):** Consulta las órdenes de servicio cargando relaciones (`cliente`, `vehiculo`, `mecanico`) con `select_related` y paginación de 10 elementos por página.
  - **Creación (`crear_orden`):** Formulario basado en `OrdenServicioForm` (`ModelForm`) con campos estilizados de Bootstrap 5 (`form-select` y `form-control`).
  - **Edición (`editar_orden`):** Permite modificar una orden existente recuperada por su clave primaria (`pk`) y muestra el número de orden en el título.
  - **Eliminación (`eliminar_orden`):** Elimina órdenes mediante petición `POST` con confirmación previa en la interfaz.
- **Reglas de negocio en formulario:**
  - Excluye campos automáticos como `numero_orden` y fechas del formulario principal para preservar su integridad.
  - Valida en `clean()` que el vehículo seleccionado pertenezca al cliente elegido antes de guardar.
- **Interfaz visual (`base.html`, `lista.html`, `formulario.html`):**
  - Plantilla base con barra de navegación, contenedor principal y estilos de **Bootstrap 5**.
  - Visualización de errores generales (`non_field_errors`) y errores por campo.

## Estructura del repositorio

```text
tallermecanico/
├── ordenes/
│   ├── templates/
│   │   └── ordenes/
│   │       ├── base.html
│   │       ├── lista.html
│   │       └── formulario.html
│   ├── forms.py
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── tallermecanico/
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── .gitignore
├── manage.py
├── requerimientos.txt
└── README.md
```
