# **Trainer Guide: Day 3 - Viewsets, Routers, and Testing DRF APIs**

## **Overview**

In **Day 3**, we will guide learners through:

1. **Viewsets**: Understanding how to simplify CRUD operations in DRF.
2. **Routers**: Automating URL routing for viewsets.
3. **Testing DRF APIs**: Writing unit tests and integration tests to ensure API correctness.

This guide will walk you through the topics, exercises, and key points to focus on while teaching the learners. It also includes **additional tips** for facilitating the lab and **answering common questions**.

---

## **Trainer’s Preparation**

* **Pre-Requisite**: Ensure that learners have completed **Day 1 and Day 2** before starting Day 3. They should already have a basic understanding of how to create DRF views, models, serializers, and use authentication and permissions.
* **Lab Setup**: Ensure that learners’ development environment is ready with the **Product API** or any other simple model-based API that they can use to apply viewsets and routers.

---

## **Session Breakdown**

### **Introduction to Day 3 (10 minutes)**

* **Objective**: Recap the core concepts from the previous days and set the expectations for today.
* **Discussion**:

  * Ask learners to briefly recall what they have learned in **Day 1 and Day 2** (authentication, permissions, filters, pagination).
  * Introduce the new topics for today: **Viewsets**, **Routers**, and **Testing**.
  * **Set learner expectations**: By the end of today, learners will be able to streamline their code using viewsets, automate URL routing with routers, and write tests for their DRF APIs.

---

### **Part 1: Viewsets in DRF (40 minutes)**

#### **Key Points**:

* **Definition**: A **viewset** is a DRF class that automatically provides CRUD operations for model-based data.
* **Action Methods**: Viewsets handle common HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, etc.) and can be customized.
* **Types**: `ModelViewSet` (for CRUD), `ReadOnlyModelViewSet` (for read-only actions).

#### **Trainer Tips**:

* **Demonstrate**: Walk learners through the code that converts traditional API views into viewsets.
* **Code Example**:

  ```python
  from rest_framework import viewsets
  from .models import Product
  from .serializers import ProductSerializer

  class ProductViewSet(viewsets.ModelViewSet):
      queryset = Product.objects.all()
      serializer_class = ProductSerializer
  ```
* **Focus**:

  * Point out the automatic CRUD actions that come with the `ModelViewSet`.
  * Emphasize that viewsets save time by reducing boilerplate code.
* **Interactive Question**: Ask learners how many lines of code were saved by switching to viewsets from traditional views.

#### **Facilitate the Practice**:

* Learners should implement a `ProductViewSet` for their **Product API** (or a similar model) to replace `ProductList` and `ProductDetail`.
* **Troubleshooting**: If learners encounter issues, make sure they have correctly replaced their API views with the `ModelViewSet` and checked that their `ProductSerializer` is properly linked.

---

### **Part 2: Routers in DRF (40 minutes)**

#### **Key Points**:

* **Definition**: A **router** in DRF automatically handles URL routing for viewsets, which eliminates the need for manually configuring URLs for every viewset action.
* **Types**:

  * `DefaultRouter`: Automatically generates routes for common viewset actions.
  * `SimpleRouter`: Like `DefaultRouter` but without the `api-root` route.

#### **Trainer Tips**:

* **Demonstrate**:

  1. Set up a **DefaultRouter** in `urls.py` and register the `ProductViewSet`:

     ```python
     from rest_framework.routers import DefaultRouter
     from .views import ProductViewSet

     router = DefaultRouter()
     router.register(r'products', ProductViewSet)
     urlpatterns = router.urls
     ```
  2. Show learners how routes for `list`, `create`, `retrieve`, `update`, and `destroy` are generated automatically.
* **Explain**:

  * The router automatically handles the mapping of URLs, meaning no need for each action (e.g., `product-list`, `product-create`) to be manually defined.
  * Emphasize how this simplifies the code and makes it easier to maintain.

#### **Facilitate the Practice**:

* Have learners remove the previous URL patterns from `urls.py` and replace them with the router-based URL mapping.
* **Interactive Question**: Ask learners why routers are particularly useful for large applications with many viewsets.

---

### **Part 3: Testing DRF APIs (50 minutes)**

#### **Key Points**:

* **Why Testing is Important**:

  * Testing ensures that your API is reliable and that changes to the code don’t break existing functionality.
  * Automated tests help you maintain confidence when updating or refactoring code.
* **Testing Tools**:

  * **APIClient**: DRF’s test client for simulating HTTP requests in tests.
  * **TestCase**: Django’s class for writing unit and integration tests.

#### **Trainer Tips**:

* **Demonstrate**:

  1. **Test Setup**:

     * Explain how to use `TestCase` for setting up tests.
     * Show how to create a test case for listing products, creating a new product, etc.
     * Example:

       ```python
       from rest_framework.test import APIClient
       from django.urls import reverse
       from rest_framework import status
       from .models import Product

       class ProductTests(TestCase):
           def setUp(self):
               self.client = APIClient()
               self.product = Product.objects.create(name="Laptop", price=1000)

           def test_product_list(self):
               url = reverse('product-list')
               response = self.client.get(url)
               self.assertEqual(response.status_code, status.HTTP_200_OK)
               self.assertEqual(len(response.data), 1)

           def test_create_product(self):
               url = reverse('product-list')
               data = {"name": "Phone", "price": 500}
               response = self.client.post(url, data, format='json')
               self.assertEqual(response.status_code, status.HTTP_201_CREATED)
               self.assertEqual(response.data['name'], 'Phone')
       ```
  2. **Run Tests**: Show how to run tests with `python manage.py test`.
* **Focus**:

  * Ensure that learners understand how to test different types of API actions (list, create, update, delete).
  * Emphasize the importance of writing tests for both happy path and edge cases.

#### **Facilitate the Practice**:

* Learners should write tests for CRUD operations in their **Product API**.
* **Troubleshooting**: Ensure they are using the correct URL names (e.g., `product-list`, `product-detail`) and handling the expected HTTP status codes.

---

### **Lab: Apply Viewsets, Routers, and Testing (40 minutes)**

#### **Objective**:

Learners will apply the knowledge from the session to:

1. Convert their existing Product API views into a `ModelViewSet`.
2. Set up a router to handle URL routing automatically.
3. Write unit tests for the API’s CRUD functionality.

#### **Trainer Tips**:

* **Monitor Progress**: Walk around to assist learners who may be stuck with configuring viewsets, routers, or tests.
* **Common Issues**:

  * Incorrect URL names in tests or router.
  * Missing `reverse` imports or incorrect URL patterns.
  * Learners might struggle with setting up the correct API test format (JSON).

#### **Facilitate the Practice**:

* Answer questions and help learners debug issues.
* Ensure that learners run their tests after completing their implementations.

---

### **Quiz & Review (20 minutes)**

#### **Objective**:

Administer a short quiz to reinforce today’s concepts.

* **Quiz Questions**:

  1. What is a viewset and how does it differ from traditional API views?
  2. How do routers simplify URL routing for viewsets in DRF?
  3. Why is testing important in DRF and what tools do we use for testing?
  4. Write a test to verify that a product can be created successfully in the API.

#### **Trainer Tips**:

* Use this quiz to gauge learners’ understanding and clarify any confusion.
* **Review the answers**: Go through each question and answer with the class. Highlight key concepts.

---

### **Wrap-Up & Preview of Day 4 (10 minutes)**

* **Recap**: Quickly summarize the key points from **Day 3**:

  * Viewsets and Routers streamline API code.
  * Testing ensures that your API is robust and works as expected.

* **Preview**: Give learners a brief overview of **Day 4** topics (e.g., **Deployment**, **Authentication Best Practices**, and **API Versioning**).

* **Q&A**: Allow time for any remaining questions or clarification.

---

## **Instructor’s Final Tips**

* **Engage Learners**: Ask open-ended questions to involve learners throughout the session.
* **Stay on Track


**: Keep an eye on time, especially during the lab session, to ensure all learners finish their tasks.

* **Encourage Pair Programming**: If possible, encourage learners to work together to solve problems during the lab.

---

This guide will help ensure that **Day 3** is engaging and informative. 