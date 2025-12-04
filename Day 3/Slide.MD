# **Day 3: Viewsets, Routers, and Testing DRF APIs**

---

## **Slide 1: Title Slide**

* **Title**: Day 3: Viewsets, Routers, and Testing DRF APIs
* **Subtitle**: Django Rest Framework Crash Course
* **Image**: DRF Logo or relevant image (optional)
* **Date**: [Insert Date]
* **Trainer**: [Trainer’s Name]

---

## **Slide 2: Agenda**

### Today’s Topics:

1. **Viewsets** – Simplifying CRUD operations
2. **Routers** – Automatic URL routing for viewsets
3. **Testing DRF APIs** – Writing unit and integration tests for APIs
4. **Lab** – Apply viewsets, routers, and write tests
5. **Quiz & Review**

---

## **Slide 3: What Are Viewsets?**

* **Definition**: A Viewset is a DRF class that automatically provides CRUD operations for a model.
* **Benefits**:

  * Less code to write
  * Standardized, automatic handling of list, create, retrieve, update, and delete operations.
* **Types of Viewsets**:

  * `ModelViewSet`: Automatically provides all CRUD operations.
  * `ReadOnlyModelViewSet`: Only provides read operations (list and retrieve).

---

## **Slide 4: Example: Converting API Views to Viewsets**

* **Before** (Standard API View):

  ```python
  class ProductList(APIView):
      def get(self, request):
          products = Product.objects.all()
          serializer = ProductSerializer(products, many=True)
          return Response(serializer.data)

      def post(self, request):
          serializer = ProductSerializer(data=request.data)
          if serializer.is_valid():
              serializer.save()
              return Response(serializer.data, status=status.HTTP_201_CREATED)
          return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)
  ```

* **After** (Using Viewsets):

  ```python
  from rest_framework import viewsets

  class ProductViewSet(viewsets.ModelViewSet):
      queryset = Product.objects.all()
      serializer_class = ProductSerializer
  ```

---

## **Slide 5: Routers in DRF**

* **What is a Router?**

  * A Router automatically maps viewsets to URLs.
  * DRF provides two main types of routers:

    1. **DefaultRouter**: Automatically generates routes for CRUD operations.
    2. **SimpleRouter**: Same as `DefaultRouter` but without the `api-root` route.
* **Why Use Routers?**

  * **Automatic URL mapping** reduces the need to manually define URLs for each viewset action.
  * Makes code cleaner and easier to maintain.

---

## **Slide 6: Example: Setting Up Routers**

* **Setting up a DefaultRouter**:

  ```python
  from rest_framework.routers import DefaultRouter
  from .views import ProductViewSet

  router = DefaultRouter()
  router.register(r'products', ProductViewSet)
  urlpatterns = router.urls
  ```
* **Explanation**: The router automatically creates routes for `list`, `create`, `retrieve`, `update`, and `destroy` actions of the `ProductViewSet`.

---

## **Slide 7: Testing DRF APIs**

* **Why Testing is Important?**

  * Ensure that the API behaves as expected.
  * Helps prevent regressions when modifying the codebase.
* **DRF Testing Tools**:

  * `APIClient`: A test client that simulates requests to your DRF APIs.
  * `TestCase`: Django's class to write unit and integration tests for your views and models.
* **Test Types**:

  * **Unit Tests**: Test individual views, models, and serializers.
  * **Integration Tests**: Test complete workflows from request to response.

---

## **Slide 8: Writing Unit Tests**

* **Test Case Example**:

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
  ```

---

## **Slide 9: Writing Integration Tests**

* **Integration Test Example**:

  ```python
  class ProductCreateTest(TestCase):
      def test_create_product(self):
          url = reverse('product-list')
          data = {'name': 'Phone', 'price': 800}
          response = self.client.post(url, data, format='json')
          self.assertEqual(response.status_code, status.HTTP_201_CREATED)
          self.assertEqual(response.data['name'], 'Phone')
          self.assertEqual(response.data['price'], 800)
  ```

---

## **Slide 10: Testing Authentication**

* **Test Authentication in API**:

  * Verify that the authentication works correctly by sending requests with and without a valid token.
  * Example: Test that unauthenticated users get a `401 Unauthorized` response.

---

## **Slide 11: Lab: Apply Viewsets, Routers, and Testing**

### **Instructions**:

1. **Viewsets**: Convert your `Product API` to use a `ModelViewSet`.
2. **Routers**: Set up a router to automatically route your viewset.
3. **Testing**: Write tests for the following:

   * List products
   * Create a new product
   * Test authentication by sending requests with and without a token.

---

## **Slide 12: Quiz Time!**

* **Instructions**: Answer the following questions:

  1. What is the main benefit of using viewsets in DRF?
  2. How do you create a router in DRF?
  3. Why should you write tests for your DRF APIs?
  4. Provide an example of a test case that checks if a product can be created via the API.

---

## **Slide 13: Recap of Day 3**

* **Today, We Learned**:

  * How to simplify CRUD operations using **viewsets**.
  * The power of **routers** in automatically handling URL routing.
  * How to write **unit** and **integration tests** for DRF APIs.
* **Next Steps**: In **Day 4**, we will cover **Deployment**, **Authentication Best Practices**, and **Versioning APIs**.

---

## **Slide 14: Thank You!**

* **Trainer’s Contact Info**: [Insert Contact Info]
* **Q&A**: Any Questions?

---

### Additional Notes for Slide Creation:

* Add visual aids where necessary (e.g., code snippets with color highlighting, illustrations of how routers and viewsets work).
* Ensure each slide has a concise title and a few bullet points to focus on key ideas.
* Use a clean, readable font and avoid overcrowding the slides with too much text.

