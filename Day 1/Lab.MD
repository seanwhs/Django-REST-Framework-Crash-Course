### **Day 1 Lab Exercise: Create a Product API**

---

#### **Lab Objective**

By the end of this lab, you will have built a simple API for a **Product** model using Django and Django Rest Framework (DRF). You will practice defining models, creating serializers, writing views, and configuring URLs to expose your data through an API endpoint.

---

#### **Lab Overview**

In this lab, you'll be guided to create a `Product` API similar to the `Item` API created in the lesson, but with different fields. The **Product** model will have fields such as `name`, `price`, and `quantity`.

The lab will follow these steps:

1. Define a new model for **Product**.
2. Create a serializer for the **Product** model.
3. Create a view to return a list of products.
4. Set up URL routing for the `/api/products/` endpoint.

---

#### **Lab Instructions**

---

### **Step 1: Define the Product Model**

Start by creating a new model for `Product` in the `api/models.py` file.

1. **Task**: Define the following fields for the `Product` model:

   * `name`: A `CharField` to store the name of the product.
   * `price`: A `DecimalField` to store the price of the product.
   * `quantity`: An `IntegerField` to store the available quantity of the product.

```python
# api/models.py

from django.db import models

class Product(models.Model):
    name = models.CharField(max_length=100)
    price = models.DecimalField(max_digits=10, decimal_places=2)
    quantity = models.IntegerField()

    def __str__(self):
        return self.name
```

* **Explanation**: The `Product` model defines the schema for your product data. `DecimalField` is used for storing prices with decimal places, and `IntegerField` is for storing quantity as an integer.

---

### **Step 2: Create the Product Serializer**

Now, create a serializer for the `Product` model in `api/serializers.py`. A serializer converts the model's data into JSON format, making it suitable for API responses.

1. **Task**: Create a new serializer for the `Product` model:

   * Use the `ModelSerializer` class to automatically serialize all fields from the `Product` model.

```python
# api/serializers.py

from rest_framework import serializers
from .models import Product

class ProductSerializer(serializers.ModelSerializer):
    class Meta:
        model = Product
        fields = '__all__'  # This will include all fields from the Product model
```

* **Explanation**: `ModelSerializer` provides an easy way to serialize model instances into JSON format. The `fields = '__all__'` directive tells DRF to serialize all fields in the `Product` model.

---

### **Step 3: Create a View for Listing Products**

Next, you will create a view to handle GET requests to list all the products in the database. This view will return a list of products in JSON format.

1. **Task**: Create a view in `api/views.py`:

   * Use the `APIView` class from DRF to handle GET requests.
   * Query the `Product` model to retrieve all products.
   * Serialize the products and return them as a JSON response.

```python
# api/views.py

from rest_framework.views import APIView
from rest_framework.response import Response
from .models import Product
from .serializers import ProductSerializer

class ProductList(APIView):
    def get(self, request):
        products = Product.objects.all()  # Retrieve all products
        serializer = ProductSerializer(products, many=True)  # Serialize products
        return Response(serializer.data)  # Return serialized data as a JSON response
```

* **Explanation**: This view retrieves all `Product` objects from the database using Django’s ORM, serializes them using the `ProductSerializer`, and returns them in a JSON format as the HTTP response.

---

### **Step 4: Set Up URL Routing**

Now, you'll need to create a URL route for the `ProductList` view so that the API endpoint can be accessed.

1. **Task**: Define the URL for the `ProductList` view in `api/urls.py`:

   * Map the URL `/api/products/` to the `ProductList` view.

```python
# api/urls.py

from django.urls import path
from .views import ProductList

urlpatterns = [
    path('products/', ProductList.as_view(), name='product-list'),
]
```

2. **Task**: Include `api.urls` in your main `urls.py` file to make sure the route is accessible.

   * Add `api.urls` to the `urlpatterns` in `drf_crash_course/urls.py`:

```python
# drf_crash_course/urls.py

from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('api/', include('api.urls')),  # Add this line
]
```

* **Explanation**: This sets up the URL routing so that when a user visits `/api/products/`, the `ProductList` view will handle the request and return the list of products.

---

### **Step 5: Run Migrations**

To create the necessary database tables for the `Product` model, you’ll need to run the migrations.

1. **Task**: Run the following commands to create the database schema for the `Product` model:

```bash
python manage.py makemigrations
python manage.py migrate
```

* **Explanation**: `makemigrations` generates migration files based on changes in your models, and `migrate` applies those changes to the database.

---

### **Step 6: Add Some Data (Optional)**

To see the API in action, it’s a good idea to add a few products to the database.

1. **Task**: Open the Django admin interface (`http://127.0.0.1:8000/admin/`) and log in using your admin credentials.

   * You can add new products through the admin interface or use the Django shell to create products manually:

```bash
python manage.py shell
```

```python
from api.models import Product
Product.objects.create(name='Laptop', price=999.99, quantity=10)
Product.objects.create(name='Phone', price=699.99, quantity=50)
```

* **Explanation**: This step is optional, but adding some data will help you test the API to ensure it’s working correctly.

---

### **Step 7: Test the API**

Now that everything is set up, you can test the API endpoint.

1. **Task**: Open your browser and visit `http://127.0.0.1:8000/api/products/`.

   * You should see a list of products in JSON format, like this:

```json
[
    {
        "id": 1,
        "name": "Laptop",
        "price": "999.99",
        "quantity": 10
    },
    {
        "id": 2,
        "name": "Phone",
        "price": "699.99",
        "quantity": 50
    }
]
```

* **Explanation**: If you see the products displayed in JSON format, congratulations! Your API is working as expected.

---

### **Lab Challenge (Optional)**

* **Task**: Add more fields to the `Product` model, such as `description`, `category`, or `created_at`.

  * Update the `ProductSerializer` to include these new fields.
  * Add some sample data with the new fields and test the API again.

---

### **Lab Wrap-Up**

By completing this lab, you have successfully created a basic Product API using Django and DRF. This exercise reinforced the concepts of models, serializers, views, and URL routing.

In future labs, you will extend this API by adding authentication, permissions, and more advanced features.

---

This **Lab Exercise** provides hands-on practice for the learners to reinforce their understanding of Django and DRF. It’s designed to be straightforward yet comprehensive, and it can easily be adjusted for different levels of learners.

