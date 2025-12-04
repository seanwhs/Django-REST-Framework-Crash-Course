# **Day 3: Viewsets, Routers, and Testing DRF APIs**

## **Overview**

In this session, we will dive into two essential concepts that simplify Django Rest Framework (DRF) development:

* **Viewsets**: These allow us to quickly create CRUD operations for our models with minimal code.
* **Routers**: Routers automatically map URLs to views, eliminating the need for manual URL configuration.
* **Testing DRF APIs**: We will also cover how to write and run tests for our DRF APIs to ensure they are functioning correctly.

By the end of this session, learners should be able to:

1. Convert API views to **viewsets** to simplify and optimize code.
2. Use **routers** to automatically handle URL routing for viewsets.
3. Write **unit tests** and **integration tests** for their DRF APIs.

---

## **Agenda**

| **Time**  | **Topic**                                     | **Duration** | **Trainer Notes**                                                                       |
| --------- | --------------------------------------------- | ------------ | --------------------------------------------------------------------------------------- |
| **00:00** | **Introduction to Day 3**                     | 10 minutes   | Recap of Day 2 and preview of today’s topics.                                           |
| **00:10** | **Viewsets in DRF**                           | 40 minutes   | Introduce the concept of viewsets and demonstrate how to convert API views to viewsets. |
| **00:50** | **Routers in DRF**                            | 40 minutes   | Explain how routers automatically handle URL routing for viewsets.                      |
| **01:30** | **Testing DRF APIs**                          | 50 minutes   | Demonstrate how to write and run tests for DRF APIs.                                    |
| **02:20** | **Lab: Apply Viewsets, Routers, and Testing** | 40 minutes   | Learners apply concepts to implement viewsets, routers, and write tests.                |
| **02:50** | **Quiz & Review**                             | 20 minutes   | Administer a quiz and review key concepts covered.                                      |
| **03:10** | **Wrap-Up & Preview Day 4**                   | 10 minutes   | Preview of upcoming content for Day 4.                                                  |

---

## **Objectives**

* **Viewsets**: Understand and implement DRF viewsets to handle model-based CRUD operations with minimal code.
* **Routers**: Learn how DRF routers simplify URL routing for viewsets.
* **Testing**: Learn how to write automated tests to ensure the DRF APIs are correct, complete, and reliable.

---

## **Key Concepts**

### **1. Viewsets**

* A **Viewset** in DRF is a class that provides the basic CRUD operations (Create, Retrieve, Update, Delete) for a model.
* **Viewsets** abstract the code needed to define the behavior of the API views, reducing redundancy and boilerplate code.
* By using viewsets, we can automate the operations for models and reduce the amount of code we need to write for common tasks.

### **2. Routers**

* **Routers** automatically handle URL routing for viewsets, meaning we don’t need to manually define URLs for every API endpoint.
* DRF provides two types of routers:

  * **DefaultRouter**: Automatically creates routes for standard viewset actions (`list`, `create`, `retrieve`, `update`, `destroy`).
  * **SimpleRouter**: Similar to `DefaultRouter` but doesn’t automatically include the `api-root` route.

### **3. Testing DRF APIs**

* DRF provides tools for writing **unit tests** and **integration tests** for your APIs.
* **TestCase**: You can use Django's `TestCase` class to write tests for your views, serializers, and models.
* **APIClient**: DRF provides a custom test client (`APIClient`) to simulate requests and responses for your API views.
* Testing ensures that your API endpoints behave as expected and that changes to the codebase do not break existing functionality.

---

## **Session Breakdown**

### **1. Introduction to Day 3 (10 minutes)**

* Recap of the key concepts learned so far, such as authentication, permissions, filtering, searching, and pagination.
* Introduction to the main topics of Day 3:

  * **Viewsets**: How they simplify DRF code.
  * **Routers**: Automatic URL routing for viewsets.
  * **Testing**: Writing and running tests for DRF APIs.

---

### **2. Viewsets in DRF (40 minutes)**

* **Introduction**: Explain how viewsets are the foundation for simplifying CRUD operations in DRF.
* **Walkthrough**: Show how to convert a standard API view into a viewset. For example:

  ```python
  from rest_framework import viewsets
  from .models import Product
  from .serializers import ProductSerializer

  class ProductViewSet(viewsets.ModelViewSet):
      queryset = Product.objects.all()
      serializer_class = ProductSerializer
  ```
* **Action Methods**:

  * Viewsets automatically implement actions like `list`, `create`, `retrieve`, `update`, and `destroy`.
  * You can customize or override these actions as needed (e.g., to add custom behavior or validation).

---

### **3. Routers in DRF (40 minutes)**

* **Introduction to Routers**: Discuss how routers automate the URL routing for viewsets.
* **Walkthrough**:

  * Show how to set up a router to register viewsets:

    ```python
    from rest_framework.routers import DefaultRouter
    from .views import ProductViewSet

    router = DefaultRouter()
    router.register(r'products', ProductViewSet)
    urlpatterns = router.urls
    ```
* **Different Routers**:

  * **DefaultRouter**: Automatically creates routes for all viewset actions.
  * **SimpleRouter**: Does not create an `api-root` route.
* **Advantages**: Routers save time by eliminating the need to manually configure URLs for each action in the viewset.

---

### **4. Testing DRF APIs (50 minutes)**

* **Why Test APIs**: Emphasize the importance of writing tests for APIs to ensure the functionality works as expected.
* **Unit Testing**:

  * Use Django’s `TestCase` class and DRF’s `APIClient` to simulate API requests and verify responses.
  * Example of testing a simple `Product` API:

    ```python
    from rest_framework.test import APIClient
    from django.urls import reverse
    from rest_framework import status
    from .models import Product

    class ProductAPITests(TestCase):
        def setUp(self):
            self.client = APIClient()
            self.product = Product.objects.create(name="Laptop", price=1000)

        def test_product_list(self):
            url = reverse('product-list')
            response = self.client.get(url)
            self.assertEqual(response.status_code, status.HTTP_200_OK)
            self.assertEqual(len(response.data), 1)
        
        def test_product_create(self):
            url = reverse('product-list')
            data = {"name": "Phone", "price": 500}
            response = self.client.post(url, data, format='json')
            self.assertEqual(response.status_code, status.HTTP_201_CREATED)
    ```
* **Integration Testing**:

  * Test entire workflows (e.g., create, retrieve, update, delete).
  * Ensure that APIs correctly handle edge cases and errors (e.g., 404 for non-existing resources).

---

### **5. Lab: Apply Viewsets, Routers, and Testing (40 minutes)**

* Learners apply the concepts from the session:

  * Convert their **Product API** into a **viewset**.
  * Set up a **router** for automatic URL routing.
  * Write **unit tests** for the product endpoints (list, create, update, delete).

---

### **6. Quiz & Review (20 minutes)**

* Administer a quiz to assess learners’ understanding of **viewsets**, **routers**, and **API testing**.
* Review the quiz answers and clear up any doubts.

---

### **7. Wrap-Up & Preview Day 4 (10 minutes)**

* Recap the key takeaways from **Day 3**:

  * Viewsets and Routers simplify and automate the creation of API endpoints.
  * Testing is essential for maintaining the reliability and stability of APIs.
* Preview of **Day 4**: Topics will include **Deployment**, **Authentication Best Practices**, and **Versioning APIs**.

---

## **Prerequisites**

* Ensure learners have completed **Day 1 and Day 2** and have a working **Product API** with token authentication, permissions, filtering, searching, and pagination.

