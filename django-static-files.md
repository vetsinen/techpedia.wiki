Welcome to the techpedia wiki!
from https://learndjango.com/tutorials/django-static-files

STATIC_URL is the URL location of static files located in STATIC_ROOT
STATICFILES_DIRS tells Django where to look for static files in a Django project, such as a top-level static folder
STATIC_ROOT is the folder location of static files when collectstatic is run
STATICFILES_STORAGE is the file storage engine used when collecting static files with the collectstatic command.


For local development the Django web server automatically serves static files and minimal configuration is required. A single Django project often contains multiple apps and by default Django will look within each app for a static directory containing static files.

# django_project/settings.py
STATIC_URL = "/static/"

INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]

collectstatic
Serving static files in production requires several additional steps and is where the confusion typically arises for Django newcomers. Local development is designed to keep things nice and easy, but it is far from performant. In a production environment it is more efficient to combine all static files in the Django project into one location and serve that a single time.

Django comes with a built-in management command, [collectstatic](https://docs.djangoproject.com/en/dev/ref/contrib/staticfiles/#django-admin-collectstatic), that does this for us.

We need three more configurations in our settings.py file though before collectstatic will work properly. The first is [STATICFILES_DIRS](https://docs.djangoproject.com/en/dev/ref/settings/#std:setting-STATICFILES_DIRS) which defines additional locations, if any, the staticfiles app should look within when running collectstatic. In our simple example the only location for local files is the static directory so we will set that now.

# django_project/settings.py
STATIC_URL = "/static/"
STATICFILES_DIRS = [BASE_DIR / "static"]  # new