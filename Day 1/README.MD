## **Day 1: README.md - Introduction & Setup**

````markdown
# Day 1: Introduction & Setup - Django Rest Framework Crash Course

Welcome to Day 1 of the **Django Rest Framework (DRF) Crash Course**! Today, we'll lay the groundwork by installing and setting up Django and DRF. By the end of today, you'll have a basic Django project up and running, integrated with DRF, ready for API development.

---

## Objectives for Day 1

By the end of Day 1, you will:
1. Understand the basics of Django and DRF.
2. Be able to install and configure a new Django project with DRF.
3. Create a new Django app for your API.
4. Set up a simple API endpoint using DRF.

---

## **Schedule for Day 1**

### 1. Introduction to Django & DRF (45 mins)
- **What is Django?**  
  Django is a high-level Python web framework that allows rapid development of web applications. It handles much of the heavy lifting like routing, templates, and authentication for you.
  
- **What is Django Rest Framework (DRF)?**  
  DRF is a powerful toolkit for building Web APIs in Django. It abstracts many common tasks involved in building APIs, such as serialization, authentication, and permissions.

- **Why DRF?**  
  - It offers automatic serialization of models to JSON format.
  - Handles pagination, filtering, and search out of the box.
  - It supports a variety of authentication and permissions strategies.

### 2. Setting Up Django and DRF (45 mins)
- **Step 1**: Install Python, Django, and DRF
  - Python (>= 3.6)
  - Django
  - Django Rest Framework

  ```bash
  pip install django
  pip install djangorestframework
````

* **Step 2**: Create a new Django project

  ```bash
  django-admin startproject drf_crash_course
  cd drf_crash_course
  ```

* **Step 3**: Create a new Django app

  ```bash
  python manage.py startapp api
  ```

* **Step 4**: Add DRF to the `INSTALLED_APPS` in `settings.py`:

  ```python
  INSTALLED_APPS = [
      'django.contrib.admin',
      'django.contrib.auth',
      'django.contrib.contenttypes',
      'django.contrib.sessions',
      'django.contrib.messages',
      'django.contrib.staticfiles',
      'rest_framework',  # Add DRF to installed apps
      'api',  # Your new app
  ]
  ```

* **Step 5**: Run the Django development server to ensure everything is set up

  ```bash
  python manage.py runserver
  ```

  Open a browser and go to `http://127.0.0.1:8000/`. You should see the Django welcome page.

### 3. Creating a Simple API (1 hour)

* **Step 1**: Define a model in the `api/models.py` file. Let's create a simple `Item` model.

  ```python
  from django.db import models

  class Item(models.Model):
      name = models.CharField(max_length=100)
      description = models.TextField()

      def __str__(self):
          return self.name
  ```

* **Step 2**: Create a serializer for the `Item` model in `api/serializers.py`.

  ```python
  from rest_framework import serializers
  from .models import Item

  class ItemSerializer(serializers.ModelSerializer):
      class Meta:
          model = Item
          fields = '__all__'
  ```

* **Step 3**: Create a simple view in `api/views.py` using DRF's `APIView`.

  ```python
  from rest_framework.views import APIView
  from rest_framework.response import Response
  from .models import Item
  from .serializers import ItemSerializer

  class ItemList(APIView):
      def get(self, request):
          items = Item.objects.all()
          serializer = ItemSerializer(items, many=True)
          return Response(serializer.data)
  ```

* **Step 4**: Add the API endpoint to `api/urls.py`.

  ```python
  from django.urls import path
  from .views import ItemList

  urlpatterns = [
      path('items/', ItemList.as_view(), name='item-list'),
  ]
  ```

* **Step 5**: Include `api/urls.py` in the main `urls.py` file.

  ```python
  from django.contrib import admin
  from django.urls import path, include

  urlpatterns = [
      path('admin/', admin.site.urls),
      path('api/', include('api.urls')),  # Add this line
  ]
  ```

* **Step 6**: Apply the database migrations

  ```bash
  python manage.py makemigrations
  python manage.py migrate
  ```

* **Step 7**: Test the API

  * Open your browser and go to `http://127.0.0.1:8000/api/items/`. You should see an empty list of items.

---

## **Lab**

* **Task**: Create a model for a "Product" with `name`, `price`, and `quantity` fields.
* **Steps**:

  1. Define the `Product` model.
  2. Create a serializer for the `Product` model.
  3. Create an API view to list all products.
  4. Add the API endpoint to `api/urls.py`.

---

## **Quiz for Day 1**

1. **What is Django Rest Framework, and why would you use it?**
2. **What is the difference between function-based views (FBVs) and class-based views (CBVs) in DRF?**
3. **What is a serializer in DRF?**
4. **What command do you use to create a new Django app?**
5. **How do you configure DRF in the `settings.py` file of your Django project?**

---

## **Reflection and Wrap-Up**

* **Summary**:

  * Today, we installed and set up Django and DRF.
  * We created our first API endpoint that returns a list of items.
  * You now understand how to create models, serializers, and views in DRF.
* **Looking Ahead**:

  * Tomorrow, we will dive deeper into DRF's authentication and permissions features, and explore how to filter and paginate data.

---

## **Next Steps:**

* Make sure you complete the lab tasks and the quiz.
* Review any parts you found challenging and ask questions if needed.

---

Happy coding and see you tomorrow! 🚀

