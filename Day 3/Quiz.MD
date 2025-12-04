# **Day 3 Quiz: Viewsets, Routers, and Testing DRF APIs**

### **Multiple Choice Questions**

#### **1. What is the main benefit of using a ViewSet in Django Rest Framework?**

* A) It requires more lines of code than traditional API views.
* B) It automatically provides CRUD functionality for a model.
* C) It only supports read-only operations.
* D) It allows you to customize each CRUD operation individually.

**Answer**: B) It automatically provides CRUD functionality for a model.

---

#### **2. Which of the following is the correct use of a `ModelViewSet` in DRF?**

* A) To define custom logic for each CRUD operation.
* B) To automatically handle standard CRUD operations (list, create, retrieve, update, delete) for a model.
* C) To manage URLs for your API endpoints.
* D) To serialize data without using a serializer class.

**Answer**: B) To automatically handle standard CRUD operations (list, create, retrieve, update, delete) for a model.

---

#### **3. What is the main difference between a `DefaultRouter` and a `SimpleRouter` in DRF?**

* A) `DefaultRouter` generates a root API view, while `SimpleRouter` does not.
* B) `DefaultRouter` provides more functionality than `SimpleRouter`.
* C) `SimpleRouter` automatically registers all viewsets.
* D) `SimpleRouter` provides only read-only functionality, while `DefaultRouter` supports both read and write operations.

**Answer**: A) `DefaultRouter` generates a root API view, while `SimpleRouter` does not.

---

#### **4. How do you create a router and register a viewset in DRF?**

* A) By manually defining the URLs for each viewset action.
* B) By using `DefaultRouter` or `SimpleRouter` and calling the `register` method.
* C) By defining the routes in the `urls.py` file without using viewsets.
* D) By creating a separate API view for each CRUD action.

**Answer**: B) By using `DefaultRouter` or `SimpleRouter` and calling the `register` method.

---

#### **5. Which of the following statements about DRF's `APIClient` is true?**

* A) It is used for generating real-time API responses.
* B) It allows you to simulate HTTP requests in tests, such as GET, POST, PUT, and DELETE.
* C) It is only used for unit testing serializers.
* D) It only supports GET requests for retrieving data.

**Answer**: B) It allows you to simulate HTTP requests in tests, such as GET, POST, PUT, and DELETE.

---

### **True/False Questions**

#### **6. A `ModelViewSet` automatically handles URL routing in DRF.**

* A) True
* B) False

**Answer**: B) False
*(Explanation: While `ModelViewSet` handles CRUD actions, URL routing still needs to be handled with routers like `DefaultRouter`.)*

---

#### **7. In DRF, it’s necessary to manually define URLs for every CRUD operation when using a router.**

* A) True
* B) False

**Answer**: B) False
*(Explanation: Routers automatically generate URLs for CRUD operations when you register a viewset.)*

---

#### **8. The `TestCase` class in Django is used to test model behavior only, not views or APIs.**

* A) True
* B) False

**Answer**: B) False
*(Explanation: `TestCase` is used to test views, APIs, and models, making it suitable for testing DRF endpoints as well.)*

---

#### **9. Writing tests for DRF APIs ensures that changes to the code do not break existing functionality.**

* A) True
* B) False

**Answer**: A) True
*(Explanation: Tests help catch regressions and ensure the API behaves as expected after changes.)*

---

### **Short Answer Questions**

#### **10. Explain the difference between `ModelViewSet` and `ReadOnlyModelViewSet` in DRF.**

**Answer**:

* `ModelViewSet` provides full CRUD functionality, including list, create, retrieve, update, and delete operations.
* `ReadOnlyModelViewSet` only provides read operations (list and retrieve), making it useful when you want to expose data without allowing modification.

---

#### **11. What is the purpose of using a router in DRF, and how does it benefit the developer?**

**Answer**:

* A router in DRF automatically maps viewsets to URLs, eliminating the need to manually define each route for CRUD operations. This reduces boilerplate code, improves consistency, and makes the API easier to maintain.

---

#### **12. Write a simple test case to check if a product can be successfully created using the API.**

**Answer**:

```python
from rest_framework.test import APIClient
from django.urls import reverse
from rest_framework import status

class ProductTests(TestCase):
    def setUp(self):
        self.client = APIClient()

    def test_create_product(self):
        url = reverse('product-list')
        data = {'name': 'Phone', 'price': 500}
        response = self.client.post(url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_201_CREATED)
        self.assertEqual(response.data['name'], 'Phone')
        self.assertEqual(response.data['price'], 500)
```

---

#### **13. What steps would you follow to write an integration test to verify that a product can be updated via the API?**

**Answer**:

1. Create a product in the `setUp` method.
2. Use the `reverse` function to get the URL for the `product-detail` view.
3. Send a `PUT` request with updated data for the product.
4. Check the response status code to ensure it’s `HTTP_200_OK`.
5. Assert that the updated data (e.g., price or name) matches the response data.

Example:

```python
class ProductUpdateTests(TestCase):
    def setUp(self):
        self.client = APIClient()
        self.product = Product.objects.create(name="Laptop", price=1000)

    def test_update_product(self):
        url = reverse('product-detail', args=[self.product.id])
        data = {'name': 'Updated Laptop', 'price': 1200}
        response = self.client.put(url, data, format='json')
        self.assertEqual(response.status_code, status.HTTP_200_OK)
        self.assertEqual(response.data['price'], 1200)
```

---

### **Matching Questions**

#### **14. Match the following terms with their correct definitions:**

| Term               | Definition                                                              |
| ------------------ | ----------------------------------------------------------------------- |
| A) `ModelViewSet`  | 1) Provides automatic CRUD functionality for a model                    |
| B) `DefaultRouter` | 2) Automatically handles URL routing for viewsets                       |
| C) `TestCase`      | 3) A class used for writing tests for views, models, and APIs in Django |
| D) `APIClient`     | 4) A test client used to simulate requests to an API                    |

**Answer**:

* A) `ModelViewSet` -> 1) Provides automatic CRUD functionality for a model
* B) `DefaultRouter` -> 2) Automatically handles URL routing for viewsets
* C) `TestCase` -> 3) A class used for writing tests for views, models, and APIs in Django
* D) `APIClient` -> 4) A test client used to simulate requests to an API

---

## **Quiz Wrap-Up**

* **Review**: Go over the answers with the class, explaining any common misunderstandings.
* **Encourage Learners to Ask Questions**: If there were any difficult questions, encourage learners to ask for clarification.

---

This quiz structure is designed to test both conceptual understanding and practical skills.
