### **Day 1 Quiz: Introduction to Django and DRF**

---

#### **Quiz Instructions**

* **Time Limit**: 10–15 minutes
* **Format**: Multiple choice, short answer, and coding questions.
* **Objective**: Assess your understanding of key concepts such as Django, DRF, models, serializers, views, and URL routing.
* **Submission**: Submit your quiz answers to the instructor via [platform] (Google Forms, email, or LMS).

---

#### **Quiz Questions**

---

### **Multiple Choice Questions (MCQs)**

---

1. **What is Django?**

   * A) A Python framework for building web applications
   * B) A database management system
   * C) A JavaScript library for creating dynamic websites
   * D) A cloud service provider
   * **Correct Answer**: A

---

2. **What is the purpose of Django Rest Framework (DRF)?**

   * A) To handle static files in Django
   * B) To build RESTful APIs on top of Django
   * C) To create database migrations
   * D) To speed up front-end rendering in Django
   * **Correct Answer**: B

---

3. **Which of the following is NOT a feature of DRF?**

   * A) Automatic serialization of data
   * B) Built-in authentication and permissions
   * C) HTML form rendering
   * D) Browsable API interface
   * **Correct Answer**: C

---

4. **Which Django command is used to create a new app within a project?**

   * A) `django-admin startapp`
   * B) `python manage.py startproject`
   * C) `python manage.py migrate`
   * D) `django-admin startserver`
   * **Correct Answer**: A

---

### **Short Answer Questions**

---

5. **Explain the role of a serializer in Django Rest Framework.**

   * **Expected Answer**:
     A serializer in DRF is responsible for converting complex data types, like Django models or querysets, into a format that can be easily rendered into JSON (or other formats). It also handles deserialization, which is the process of converting incoming data (e.g., from a client) into Python objects that can be saved in a database.

---

6. **What is the purpose of using `APIView` in DRF?**

   * **Expected Answer**:
     `APIView` is a base class provided by DRF that is used to handle HTTP requests. It allows developers to define methods like `get()`, `post()`, etc., to handle different HTTP request types. It's the foundation for creating class-based views in DRF that handle API logic.

---

7. **What is the difference between a `GET` request and a `POST` request in the context of APIs?**

   * **Expected Answer**:

     * A `GET` request is used to retrieve data from the server (e.g., fetching a list of products or a specific item).
     * A `POST` request is used to send data to the server to create a new resource (e.g., adding a new product to the database).

---

### **Coding Questions**

---

8. **Write a Django model for a `Product` that includes the following fields:**

   * `name`: A string field (max length 100).
   * `price`: A decimal field (max digits 10, 2 decimal places).
   * `quantity`: An integer field.

   **Expected Code**:

   ```python
   from django.db import models

   class Product(models.Model):
       name = models.CharField(max_length=100)
       price = models.DecimalField(max_digits=10, decimal_places=2)
       quantity = models.IntegerField()

       def __str__(self):
           return self.name
   ```

---

9. **Write a DRF serializer for the `Product` model.**

   **Expected Code**:

   ```python
   from rest_framework import serializers
   from .models import Product

   class ProductSerializer(serializers.ModelSerializer):
       class Meta:
           model = Product
           fields = '__all__'
   ```

---

10. **Write a DRF view that returns a list of all `Product` objects in JSON format.**

**Expected Code**:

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

---

### **True or False Questions**

---

11. **True or False**: DRF automatically generates the views needed to serve your API based on the model definitions.

* **Answer**: False

  * While DRF provides tools to make it easy to create views (e.g., `APIView` and `ModelViewSet`), you still need to manually create views or use viewsets to define the logic for each API endpoint.

---

12. **True or False**: A `GET` request can be used to send data to the server to update an existing resource.

* **Answer**: False

  * A `GET` request is used for retrieving data. To update an existing resource, you typically use `PUT` or `PATCH` requests.

---

### **Reflection Question (Optional)**

13. **What is the biggest challenge you faced while setting up your first API in Django and DRF? How did you overcome it?**

* **Expected Answer**: This is a personal reflection question where learners can share their experiences. Common challenges might include setting up Django correctly, understanding serializers, or dealing with database migrations.

---

#### **Scoring and Feedback**

* **Multiple Choice**: 1 point per correct answer.
* **Short Answer**: 2–3 points, depending on the depth of the answer.
* **Coding**: 5 points for each correctly implemented code snippet.
* **True/False**: 1 point per correct answer.
* **Reflection**: Optional (no points), used for discussion.

---

### **Quiz Review**

After learners have completed the quiz, it's important to review the answers as a class. You can go over the multiple-choice questions and short-answer questions first, explaining any concepts learners might have struggled with. Then, for the coding questions, walk through the solutions on a projector or whiteboard, making sure learners understand how each part of the code contributes to building the API.

---

This **Day 1 Quiz** will help you gauge the learners' understanding of the material and reinforce key concepts. You can either go through the quiz together as a class or have learners complete it independently. Afterward, discussing the answers will provide an opportunity to clear up any confusion.

