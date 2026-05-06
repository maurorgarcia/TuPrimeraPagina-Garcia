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

## Orden para testear:
Primero hay que crear un **Autor** (porque el artículo necesita uno). Después podés crear el **Artículo** y por último dejarle un **Comentario**.
Para probar el buscador, escribí alguna palabra que esté en el título del artículo que creaste.

Cualquier cosa me avisan!
Mauro.
