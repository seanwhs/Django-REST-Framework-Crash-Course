### **Day 1 Learner Guide - Introduction & Setup**

---

#### **Overview of Day 1**

Welcome to **Day 1** of the **Django Rest Framework Crash Course**! In today’s lesson, you will be introduced to Django and DRF, and learn how to set up a basic API. By the end of the day, you’ll have your own Django project up and running with DRF, capable of returning data through a simple API endpoint.

---

### **Learning Objectives**

By the end of Day 1, you will be able to:

1. Understand the basics of Django and DRF.
2. Set up a Django project and integrate it with DRF.
3. Define a model and create an API endpoint that returns data in JSON format.
4. Create a serializer for the model to convert data into JSON.
5. Use Django views and DRF to serve API endpoints.

---

### **Step 1: Understanding Django and DRF**

#### **What is Django?**

* **Django** is a high-level Python web framework designed for rapid development and clean, maintainable design.
* It helps developers create complex, data-driven websites quickly by providing:

  * An **Object-Relational Mapping (ORM)** system.
  * Built-in authentication and session management.
  * URL routing and view handling.

#### **What is Django Rest Framework (DRF)?**

* **DRF** is an open-source toolkit for building Web APIs in Django. It makes it easy to build RESTful APIs by providing tools for:

  * Serializing data from Django models to JSON.
  * Handling authentication, permissions, and access control.
  * Paginating and filtering large datasets.
  * Easy-to-use views and URL routing.

---

### **Step 2: Setting Up Django & DRF**

#### **Install Django and DRF**

First, you need to install Django and DRF on your system. Open your terminal and run the following commands:

```bash
pip install django
pip install djangorestframework
```

#### **Create a New Django Project**

Create a new Django project by running the following command:

```bash
django-admin startproject drf_crash_course
cd drf_crash_course
```

#### **Create a New Django App**

Next, create a Django app within the project:

```bash
python manage.py startapp api
```

#### **Configure the `INSTALLED_APPS`**

In your `settings.py`, add `'rest_framework'` and `'api'` to the `INSTALLED_APPS` list:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',  # Add DRF to installed apps
    'api',  # Add your new app
]
```

#### **Run the Development Server**

To verify that everything is set up, run the Django development server:

```bash
python manage.py runserver
```

Visit `http://127.0.0.1:8000/` in your browser—you should see the Django welcome page.

---

### **Step 3: Building a Simple API**

#### **Create a Model**

Let’s create a simple model called `Item` in `api/models.py`:

```python
from django.db import models

class Item(models.Model):
    name = models.CharField(max_length=100)
    description = models.TextField()

    def __str__(self):
        return self.name
```

* **Explanation**: This model represents an item with a `name` and a `description`.

#### **Create a Serializer**

Create a serializer to convert the model’s data into JSON format. In `api/serializers.py`:

```python
from rest_framework import serializers
from .models import Item

class ItemSerializer(serializers.ModelSerializer):
    class Meta:
        model = Item
        fields = '__all__'  # Include all fields from the Item model
```

* **Explanation**: A serializer is responsible for converting complex data types, like Django models, into JSON so they can be sent over the network.

#### **Create a View**

Now, create a view in `api/views.py` to return a list of `Item` objects:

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

* **Explanation**: The view handles HTTP requests (e.g., GET requests) and returns serialized data (a list of items).

#### **Set Up URLs**

In `api/urls.py`, set up the URL for the API endpoint:

```python
from django.urls import path
from .views import ItemList

urlpatterns = [
    path('items/', ItemList.as_view(), name='item-list'),
]
```

* **Explanation**: This URL route connects the `ItemList` view to the `/items/` URL path.

In the main `urls.py` file, include the `api` app’s URLs:

```python
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('api.urls')),  # Add this line
]
```

---

### **Step 4: Running the Server and Testing the API**

Run the Django development server:

```bash
python manage.py runserver
```

Now, visit `http://127.0.0.1:8000/api/items/` in your browser. You should see an empty list of items, like this:

```json
[]
```

This means the API is working, but there are no items in the database yet.

---

### **Step 5: Lab Exercise**

#### **Create a Product API**

Now that you’ve created your first API, let’s practice by creating another API for a `Product`.

**Steps**:

1. **Define the Product model** in `api/models.py`:

   ```python
   class Product(models.Model):
       name = models.CharField(max_length=100)
       price = models.DecimalField(max_digits=10, decimal_places=2)
       quantity = models.IntegerField()

       def __str__(self):
           return self.name
   ```
2. **Create a ProductSerializer** in `api/serializers.py`:

   ```python
   class ProductSerializer(serializers.ModelSerializer):
       class Meta:
           model = Product
           fields = '__all__'
   ```
3. **Create a ProductView** in `api/views.py` to return the list of products:

   ```python
   class ProductList(APIView):
       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```
4. **Create the URL route** for `/api/products/` in `api/urls.py`:

   ```python
   urlpatterns = [
       path('items/', ItemList.as_view(), name='item-list'),
       path('products/', ProductList.as_view(), name='product-list'),
   ]
   ```

---

### **Step 6: Day 1 Quiz**

Answer the following questions to test your knowledge:

1. **What is Django Rest Framework (DRF), and why would you use it?**
2. **How do you create a new Django app?**
3. **What is a serializer, and what role does it play in DRF?**
4. **How do you set up URL routing for an API in DRF?**
5. **What’s the difference between a `GET` request and a `POST` request in APIs?**

---

### **Conclusion of Day 1**

* **What You’ve Learned**:

  * How to install and set up Django and DRF.
  * How to create models, serializers, and views to build a simple API.
  * How to test your API by running the development server.
* **What’s Next**:

  * Tomorrow, we’ll dive into **authentication** and **permissions** in DRF, and learn how to secure our API.

---

### **Next Steps:**

* **Complete the Lab**: Ensure you’ve finished the Product API exercise.
* **Take the Quiz**: Review today’s concepts and test your understanding.
* **Review the Materials**: Take a moment to go over any part of Day 1 you found challenging before tomorrow’s lesson.

---

This **Learner Guide** provides a detailed walk-through of everything students need to know and do for **Day 1**. It’s designed to be a reference and guide that learners can follow along with during the session, or revisit later to reinforce the concepts.

