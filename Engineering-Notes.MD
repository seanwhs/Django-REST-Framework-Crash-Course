# **Engineering Guide**

This guide is designed for engineers who want a thorough, hands-on understanding of Django Rest Framework. It includes detailed examples, case studies, and best practices for building, testing, and deploying APIs.

---

# 📘 **Day 1 — Introduction & Setup**

## 🎯 Objectives

* Understand the core concepts and architecture of DRF
* Install and configure DRF in Django projects
* Initialize a project and app for REST API development
* Familiarize with project structure, settings, and DRF components

## **Module 1 — Introduction to Django Rest Framework**

* **Definition:** DRF is a toolkit that allows building Web APIs using Django, handling serialization, request parsing, and authentication.
* **Benefits:**

  * Easily serialize and deserialize data between Python objects and JSON
  * Built-in support for authentication, permissions, throttling, and pagination
  * Browsable API for rapid testing and exploration
* **Example:** A company building a mobile app can use DRF to create an API endpoint for product listings, allowing both web and mobile clients to consume data consistently.
* **Case Study:**

  * **Company:** E-commerce platform with Django backend
  * **Problem:** Existing HTML views slowed mobile app integration
  * **Solution:** DRF endpoints enabled mobile apps to consume data via JSON, increasing API response speed and maintainability

## **Module 2 — Setting up the Django Project**

* **Step 1: Create Project & App**

```bash
django-admin startproject myproject
django-admin startapp myapp
```

* **Step 2: Install DRF**

````bash
pip install djangorestframework\```
- **Step 3: Add to `INSTALLED_APPS`**
```python
INSTALLED_APPS = [
    ...
    'rest_framework',
    'myapp',
]
````

* **Step 4: Create Sample Model**

```python
# myapp/models.py
from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=8, decimal_places=2)
    description = models.TextField(blank=True)

    def __str__(self):
        return self.name
```

* **Step 5: Run Migrations**

```bash
python manage.py makemigrations
python manage.py migrate
```

* **Engineering Tip:** Keep apps modular; one app per domain feature improves maintainability

---

# 📗 **Day 2 — Models, Serializers & Views**

## **Module 3 — Django Models and DRF Serializers**

* **Serializer Example:**

```python
# myapp/serializers.py
from rest_framework import serializers
from .models import Product

class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = ['id', 'name', 'price', 'description']
```

* **Data Validation Example:**

```python
class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = '__all__'

    def validate_price(self, value):
        if value <= 0:
            raise serializers.ValidationError('Price must be greater than zero')
        return value
```

* **Case Study:** Validations prevented negative pricing errors in a retail API, saving the company from financial discrepancies.

## **Module 4 — Views and API Endpoints**

* **Function-Based View Example:**

```python
from rest_framework.decorators import api_view
from rest_framework.response import Response
from .models import Product
from .serializers import ProductSerializer

@api_view(['GET'])
def product_list(request):
    products = Product.objects.all()
    serializer = ProductSerializer(products, many=True)
    return Response(serializer.data)
```

* **Class-Based View Example:**

```python
from rest_framework.views import APIView
from rest_framework.response import Response
from .models import Product
from .serializers import ProductSerializer

class ProductList(APIView):
    def get(self, request):
        products = Product.objects.all()
        serializer = ProductSerializer(products, many=True)
        return Response(serializer.data)
```

* **Engineering Tip:** Use CBVs for complex APIs for better reusability

---

# 📙 **Day 3 — Authentication, Permissions & Querying**

## **Module 5 — Authentication and Permissions**

* **Token Authentication Example:**

```python
INSTALLED_APPS += ['rest_framework.authtoken']
```

```python
from rest_framework.authentication import TokenAuthentication
from rest_framework.permissions import IsAuthenticated

class ProductDetail(APIView):
    authentication_classes = [TokenAuthentication]
    permission_classes = [IsAuthenticated]
```

* **Custom Permission Example:**

```python
from rest_framework.permissions import BasePermission

class IsAdminOrReadOnly(BasePermission):
    def has_permission(self, request, view):
        if request.method in ['GET', 'HEAD', 'OPTIONS']:
            return True
        return request.user.is_staff
```

* **Case Study:** An API serving financial data used custom permissions to ensure only staff users could POST sensitive information.

## **Module 6 — Querying and Filtering Data**

* **Filtering Example:**

```python
# Using query params ?price__gte=100
from django_filters.rest_framework import DjangoFilterBackend
from rest_framework import generics
from .models import Product
from .serializers import ProductSerializer

class ProductList(generics.ListAPIView):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
    filter_backends = [DjangoFilterBackend]
    filterset_fields = ['price', 'name']
```

* **Pagination Example:**

```python
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
    'PAGE_SIZE': 10,
}
```

* **Case Study:** Pagination prevented mobile clients from crashing when requesting product lists with 10,000+ items.

---

# 📘 **Day 4 — Viewsets, Routers & Testing**

## **Module 7 — Viewsets and Routers**

* **Viewset Example:**

```python
from rest_framework import viewsets
from .models import Product
from .serializers import ProductSerializer

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
```

* **Router Example:**

```python
from rest_framework.routers import DefaultRouter
from .views import ProductViewSet

router = DefaultRouter()
router.register(r'products', ProductViewSet)
urlpatterns += router.urls
```

* **Case Study:** Automatic routing simplified API URL management for a SaaS platform managing dozens of models.

## **Module 8 — Writing Tests and Debugging**

* **Basic Test Example:**

```python
from rest_framework.test import APITestCase
from .models import Product

class ProductAPITest(APITestCase):
    def test_get_products(self):
        Product.objects.create(name="Test", price=100)
        response = self.client.get('/products/')
        self.assertEqual(response.status_code, 200)
        self.assertEqual(len(response.data), 1)
```

* **Debugging Tip:** Use DRF’s browsable API and `print(serializer.errors)` for validation issues
* **Case Study:** Test coverage caught a serialization bug that caused missing fields in production, preventing client errors

---

# 📕 **Day 5 — Deployment & Capstone Project**

## **Module 9 — Preparing for Deployment**

* Configure `ALLOWED_HOSTS`, HTTPS, and debug settings
* Run migrations and collect static files
* Example:

```bash
python manage.py collectstatic
python manage.py migrate
```

* **Case Study:** Deployment misconfiguration caused static files to fail. Fixing `STATIC_ROOT` and `collectstatic` resolved it.

## **Module 10 — Deploying the API**

* Deploy to Heroku, AWS, DigitalOcean using Gunicorn & Nginx
* Example Heroku deployment:

```bash
heroku create my-api-app
git push heroku main
heroku run python manage.py migrate
```

* **Capstone Project:** Build a CRUD API with Product model, implement authentication, permissions, and test it end-to-end, then deploy to a cloud platform

---

# 📚 **Additional Resources**

* [Official DRF Documentation](https://www.django-rest-framework.org/)
* [Django Documentation](https://docs.djangoproject.com/)
* [DRF Tutorials on YouTube](https://www.youtube.com/results?search_query=django+rest+framework+tutorial)
* [DRF Cheat Sheet](https://www.django-rest-framework.org/tutorial/1-serialization/)

**End of Comprehensive DRF Engineering Notes**
