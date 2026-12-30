# Mundo Deportivo

Aplicación web hecha con Django para conectar a personas que quieren enseñar un deporte con personas que quieren aprenderlo, sin importar su situación económica.

Proyecto final individual del curso de Python de Coderhouse (diciembre de 2023).

**[Ver video de demostración](https://youtu.be/Tsd4sSP8-ho)**

## Funcionalidades

- Registro, inicio y cierre de sesión.
- Edición del perfil, la contraseña y el avatar.
- Alta, búsqueda, edición y eliminación de profesores y alumnos.
- Sección de comentarios.
- Página de error personalizada.

Para ver y modificar los datos hay que iniciar sesión.

## Tecnologías

Python, Django 4.2, SQLite, HTML, CSS, Bootstrap y JavaScript.

## Cómo ejecutarlo

```bash
git clone https://github.com/emalincic/Proyecto_Final_CoderHouse.git
cd Proyecto_Final_CoderHouse
python -m venv .venv
```

Activá el entorno:

- Windows: `.venv\Scripts\activate`
- Linux o macOS: `source .venv/bin/activate`

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Abrí <http://127.0.0.1:8000/> y creá una cuenta desde **Register**. La base de datos empieza vacía.

La configuración está pensada para uso local. Para publicarlo hay que definir `DJANGO_SECRET_KEY`, desactivar `DEBUG` y completar `ALLOWED_HOSTS`.

## Estructura

| Carpeta | Contenido |
|---|---|
| `AppCoder/` | Profesores, alumnos y comentarios |
| `accounts/` | Usuarios, perfiles y avatares |
| `templates/` | Plantillas HTML |
| `Proyecto_Final/` | Configuración de Django |

Los casos de prueba manuales están en [`Casos de Prueba.xlsx`](Casos%20de%20Prueba.xlsx).

## Autor

Emanuel Lincic · [LinkedIn](https://www.linkedin.com/in/emanuel-lincic-06805a276)
