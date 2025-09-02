# TuPrimeraPagina+Apellido

## Descripción
Blog en Django con 3 modelos (Autor, Categoria, Post), formularios y búsqueda.

## Cómo correr
```bash
python -m venv venv
# activar venv según tu SO
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py runserver
```

## Orden de prueba
1. /autor/nuevo/
2. /categoria/nueva/
3. /post/nuevo/
4. /posts/ (listado + búsqueda)
