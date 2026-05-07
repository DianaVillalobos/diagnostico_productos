## Nombre del proyecto
VillaProductos - Sistema CRUD de Productos con Django

## Descripción
VillaProductos es una aplicación web desarrollada con Django que permite administrar productos mediante operaciones CRUD.
La aplicación simula un sistema básico de gestión de productos para una tienda, permitiendo registrar información como nombre, precio, categoría y stock de cada producto, además el sistema cuenta con una interfaz desarrollada con Bootstrap y estilos personalizados.

## Tecnologías utilizadas
- Python
- Django
- HTML5
- CSS3
- Bootstrap 5
- SQLite
- Bootstrap Icons

## Funcionalidades
El sistema permite:

- Registrar nuevos productos
- Consultar la lista de productos
- Editar productos existentes
- Eliminar productos

Cada producto contiene los siguientes campos:
- Nombre
- Precio
- Categoría
- Stock

## Instrucciones para ejecutar el proyecto

1. Clonar el repositorio git clone https://github.com/DianaVillalobos/diagnostico_productos.git
2. Entrar al proyecto cd diagnostico_productos 
3. Crear entorno virtual python -m venv venv 
4. Activar entorno virtual En Windows: venv\Scripts\activate 
5. Instalar Django: pip install django 
6. Ejecutar migraciones: python manage.py migrate 
7. Iniciar servidor: python manage.py runserver 
8. Abrir en navegador http://127.0.0.1:8000/

## Uso de Inteligencia Artificial
Sí se utilizó inteligencia artificial como apoyo:
- Generación de estructura base del proyecto
- Diseño de interfaz con Bootstrap
- Creación de estilos visuales
- Organización del CRUD
- Resolución de errores durante el desarrollo