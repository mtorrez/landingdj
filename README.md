# Landingdj - Sistema de autenticacion con Django

**LandingDJ** es un proyecto base en Django que incluye:

- Página pública (landing page)
- Sistema de autenticación completo (login, logout, recuperación de contraseña)
- Dashboard administrativo protegido con **AdminLTE 4**
- Estructura modular preparada para agregar módulos 

El proyecto está diseñado como punto de partida para sistemas educativos o académicos con interfaz moderna y responsive.

## Requisitos previos

- Python 3.11 o superior
- Git
- (Opcional) MySQL o PostgreSQL para producción

## Instalación rápida

1. Clona el repositorio

git clone https://github.com/mtorrez/landingdj.git
cd landingdj

Crea y activa el entorno virtual

$python -m venv venv
# Windows
venv\Scripts\activate
# Linux / macOS
source venv/bin/activate

Instala las dependencias

$ pip install -r requirements.txt

Configura las variables de entorno (crea archivo .env)

SECRET_KEY=tu-clave-secreta-muy-larga-aqui
DEBUG=True
ALLOWED_HOSTS=localhost,127.0.0.1
DATABASE_URL=sqlite:///db.sqlite3   # o postgresql://user:pass@localhost/dbname

Realiza las migraciones y crea superusuario

$ python manage.py makemigrations
$ python manage.py migrate
$ python manage.py createsuperuser

Ejecuta el servidor de desarrollo

$ python manage.py runserver
Accede a:

Landing pública: http://127.0.0.1:8000/
Login: http://127.0.0.1:8000/login/
Dashboard (después de login): http://127.0.0.1:8000/dashboard/
Admin Django: http://127.0.0.1:8000/admin/
