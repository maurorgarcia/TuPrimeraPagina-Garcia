# Entrega 3 - Mauro García

Este es mi proyecto para la tercera entrega del curso de Python. Hice una web con Django que funciona como un blog.

## Lo que tiene la página:
*   **Modelos**: Creé 3 modelos: Autor, Articulo y Comentario.
*   **Formularios**: Hay formularios para cargar datos en cada una de las 3 clases.
*   **Buscador**: Puse un buscador de artículos para cumplir con la parte de búsqueda en la BD.
*   **Herencia**: Usé un `base.html` para no repetir el código del menú en todas las páginas.

## Como probarlo:
1. Instalar Django si no lo tenés: `pip install django`
2. Correr el servidor: `python manage.py runserver`
3. Entrar a: `http://127.0.0.1:8000/`

## Dónde están las funcionalidades:
Todas las funciones están en la barra de navegación (menú superior):
*   **Inicio**: Muestra los artículos y comentarios guardados.
*   **+ Autor, + Post, + Comento**: Son los 3 formularios para cargar datos.
*   **🔍 Buscar**: Es el buscador en la base de datos.

## Orden para testear:
1. Ir a **+ Autor** y crear uno.
2. Ir a **+ Post** y crear un artículo seleccionando el autor que creaste.
3. Ir a **+ Comento** para agregar una opinión a ese post.
4. Usar el botón de **Buscar** para encontrar el artículo por su título.

Cualquier cosa me avisan!
Mauro.
