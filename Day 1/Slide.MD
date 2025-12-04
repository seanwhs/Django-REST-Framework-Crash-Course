### **Day 1: Introduction & Setup - Slide Deck**

---

#### **Slide 1: Title Slide**

* **Title**: Day 1: Introduction & Setup - Django Rest Framework Crash Course
* **Subtitle**: Setting up your Django project with DRF
* **Instructor's Name**: [Instructor's Name]
* **Date**: [Course Date]
* **Image**: (Optional: Django and DRF logos)

---

#### **Slide 2: Agenda for Day 1**

* **Introduction to Django and DRF**
  (Overview of Django and DRF, why use them together)

* **Setting Up Django & DRF**
  (Installation steps, creating a Django project and app)

* **Creating a Simple API**
  (How to build a basic API endpoint using DRF)

* **Lab Exercise**
  (Creating a "Product" API)

* **Quiz**
  (Test your understanding of key concepts)

---

#### **Slide 3: What is Django?**

* **Definition**: Django is a high-level Python web framework that allows rapid development of secure and maintainable websites.

* **Core Features**:

  * **ORM (Object-Relational Mapping)**: Seamless database interaction.
  * **Admin Interface**: Automatically generated admin interface for models.
  * **Security**: Built-in protections against common security threats.
  * **URL Routing**: Flexible and easy URL management.

* **Why Django?**

  * Provides an all-in-one solution for web applications.
  * Encourages rapid development and clean design.

---

#### **Slide 4: What is Django Rest Framework (DRF)?**

* **Definition**: DRF is a toolkit for building Web APIs in Django. It makes it easy to build, manage, and deploy RESTful APIs with Django.

* **Key Features of DRF**:

  * **Automatic Serialization**: Convert models to JSON and vice versa.
  * **Authentication and Permissions**: Handle user authentication and API security.
  * **Browsable API**: A web interface to test and interact with your API endpoints.
  * **Extensibility**: Easily extend and customize with your own logic.

---

#### **Slide 5: Why Use DRF?**

* **Rapid Development**:

  * Automatically serialize Django models to JSON format.
  * Easily implement CRUD (Create, Read, Update, Delete) operations.

* **Out-of-the-Box Features**:

  * Pagination, filtering, and ordering built-in.
  * Support for multiple authentication schemes (Token, JWT, etc.).

* **Customizability**:

  * You can create custom views, serializers, and permissions.

* **Browsable API**:

  * DRF offers a browsable interface, making it easy to interact with APIs in a browser.

---

#### **Slide 6: Setting Up Django & DRF**

* **Step 1**: Install Django and DRF

  ```bash
  pip install django
  pip install djangorestframework
  ```

* **Step 2**: Create a new Django project

  ```bash
  django-admin startproject drf_crash_course
  cd drf_crash_course
  ```

* **Step 3**: Create a new Django app for your API

  ```bash
  python manage.py startapp api
  ```

* **Step 4**: Add DRF to your `INSTALLED_APPS` in `settings.py`

  ```python
  INSTALLED_APPS = [
      # Default apps...
      'rest_framework',  # Add this line
      'api',  # Your app
  ]
  ```

* **Step 5**: Run the development server to verify setup

  ```bash
  python manage.py runserver
  ```

---

#### **Slide 7: Create a Simple API - Define a Model**

* **Step 1**: Create a model in `api/models.py`

  ```python
  from django.db import models

  class Item(models.Model):
      name = models.CharField(max_length=100)
      description = models.TextField()

      def __str__(self):
          return self.name
  ```

* **Explanation**:

  * We define a model `Item` with fields `name` and `description`.

---

#### **Slide 8: Create a Simple API - Create a Serializer**

* **Step 2**: Create a serializer for the model in `api/serializers.py`

  ```python
  from rest_framework import serializers
  from .models import Item

  class ItemSerializer(serializers.ModelSerializer):
      class Meta:
          model = Item
          fields = '__all__'
  ```

* **Explanation**:

  * A **serializer** converts model instances into JSON format.
  * The `ModelSerializer` is a shortcut for defining serializers based on Django models.

---

#### **Slide 9: Create a Simple API - Define a View**

* **Step 3**: Create a view to serve the data in `api/views.py`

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

* **Explanation**:

  * **APIView**: DRF’s class-based view for handling HTTP requests.
  * We retrieve all `Item` objects from the database and serialize them into JSON.

---

#### **Slide 10: Set Up URLs for the API**

* **Step 4**: Define the URL for your API endpoint in `api/urls.py`

  ```python
  from django.urls import path
  from .views import ItemList

  urlpatterns = [
      path('items/', ItemList.as_view(), name='item-list'),
  ]
  ```

* **Explanation**:

  * We map the `ItemList` view to the `/items/` URL.

* **Step 5**: Include the `api/urls.py` in the main `urls.py`

  ```python
  from django.urls import path, include

  urlpatterns = [
      path('admin/', admin.site.urls),
      path('api/', include('api.urls')),  # Add this line
  ]
  ```

---

#### **Slide 11: Run the Server & Test the API**

* **Step 6**: Run the server again and test the API.

  ```bash
  python manage.py runserver
  ```

* **Step 7**: Open the browser and go to `http://127.0.0.1:8000/api/items/`.

  * You should see an empty list of items (if no data has been added yet).

---

#### **Slide 12: Lab Exercise**

* **Task**: Create a "Product" API.

  * **Step 1**: Define a model `Product` with fields: `name`, `price`, and `quantity`.
  * **Step 2**: Create a serializer for the `Product` model.
  * **Step 3**: Write an API view to list all products.
  * **Step 4**: Set up the URL for the `Product` API endpoint.

* **Goal**: By the end of the lab, you should have an API endpoint that returns a list of products.

---

#### **Slide 13: Day 1 Quiz**

* **Question 1**: What is Django Rest Framework and why would you use it?
* **Question 2**: What is the command to create a new Django app?
* **Question 3**: What does a serializer do in DRF?
* **Question 4**: How do you include an app’s URLs in the main `urls.py` file?
* **Question 5**: What’s the difference between a `GET` request and a `POST` request in APIs?

---

#### **Slide 14: Summary of Day 1**

* **Key Concepts Learned**:

  * Django as a framework for web applications.
  * DRF for building APIs with Django.
  * How to create models, serializers, and views.
  * Set up a basic API endpoint to list items.

* **Next Steps**:

  * Practice building more complex APIs with authentication, filtering, and pagination.

---

#### **Slide 15: Looking Ahead - Day 2**

* **Topics for Tomorrow**:

  * **Authentication & Permissions**: Secure your API with Token and JWT Authentication.
  * **Pagination & Filtering**: Learn how to manage large datasets with pagination and filters.
  * **Advanced Views**: Custom actions in DRF views.

* **Preview**: We’ll start building secure, production-ready APIs with authentication and permissions.

---

#### **Slide 16: Thank You!**

* **Message**: Thank you for joining Day 1 of the DRF Crash Course.
  **Q&A**: Open the floor for any questions or clarifications.

* **Next**: Ensure you’ve completed the lab tasks and quiz for a deeper understanding of the material.

---

### **Trainer Notes for Day 1:**

* **Lab Guidance**: During the lab, walk around to ensure that learners correctly define their models and serializers. Offer assistance with common errors like missing fields or incorrect syntax.
* **Quiz Discussion**: After the quiz, go over the answers and address any misconceptions. Use this time to clarify key points.
* **Wrap-up**: Rein


force the importance of building simple, functional APIs first before adding complexity (authentication, filtering, etc.).
