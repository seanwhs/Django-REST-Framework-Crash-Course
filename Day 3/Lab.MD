# **Day 3 Lab: Viewsets, Routers, and Testing DRF APIs**

## **Objective**

By the end of this lab, learners will:

1. Convert standard DRF views to **viewsets**.
2. Set up **routers** to automatically handle URL routing for viewsets.
3. Write **unit tests** and **integration tests** for their DRF APIs.

---

## **Lab Tasks**

### **Task 1: Convert Product API to Use Viewsets (30 minutes)**

In this task, you will convert your **Product API** to use a **ModelViewSet** instead of individual API views. This will simplify your CRUD operations and reduce the amount of code you need.

1. **Open your Product API** code from Day 2 and identify the `ProductList` and `ProductDetail` views.
2. **Create a new `ProductViewSet`** class in `views.py`:

   ```python
   from rest_framework import viewsets
   from .models import Product
   from .serializers import ProductSerializer

   class ProductViewSet(viewsets.ModelViewSet):
       queryset = Product.objects.all()
       serializer_class = ProductSerializer
   ```
3. **Remove the old `ProductList` and `ProductDetail` views**, since the `ModelViewSet` already handles those operations (list, create, retrieve, update, destroy).
4. **Test your API**:

   * Use the `GET` method to retrieve all products.
   * Use the `POST` method to create a new product.
   * Use the `GET` method with a product ID to retrieve a single product.
   * Use the `PUT` method to update a product.
   * Use the `DELETE` method to delete a product.

---

### **Task 2: Set Up Routers to Automatically Handle URLs (20 minutes)**

Routers automatically generate URLs for your viewsets, so you no longer need to manually define the URLs for each CRUD action.

1. **Open `urls.py`** and remove any manual URL definitions for `ProductList` and `ProductDetail`.
2. **Set up a router** to register your `ProductViewSet`:

   ```python
   from rest_framework.routers import DefaultRouter
   from .views import ProductViewSet

   router = DefaultRouter()
   router.register(r'products', ProductViewSet)

   urlpatterns = router.urls
   ```
3. **Test your API**:

   * Verify that the following routes work automatically:

     * `/api/products/` for the product list and creation.
     * `/api/products/{id}/` for retrieving, updating, and deleting a product.

---

### **Task 3: Write Unit Tests for the Product API (40 minutes)**

Now that you’ve implemented your `ProductViewSet` and router, it's time to test your API endpoints to ensure they work as expected.

1. **Create a new test file** `test_views.py` in your `tests/` directory.

2. **Write tests for the following scenarios**:

   * **Test Product List**: Ensure that all products are listed correctly.
   * **Test Product Create**: Ensure that you can create a new product successfully.
   * **Test Product Retrieve**: Ensure that a single product can be retrieved by ID.
   * **Test Product Update**: Ensure that a product can be updated correctly.
   * **Test Product Delete**: Ensure that a product can be deleted correctly.

3. **Test Setup Example**:

   * Use the `APIClient` to simulate requests to your API:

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
           self.assertEqual(response.data['price'], 500)

       def test_update_product(self):
           url = reverse('product-detail', args=[self.product.id])
           data = {"name": "Laptop", "price": 1200}
           response = self.client.put(url, data, format='json')
           self.assertEqual(response.status_code, status.HTTP_200_OK)
           self.assertEqual(response.data['price'], 1200)

       def test_delete_product(self):
           url = reverse('product-detail', args=[self.product.id])
           response = self.client.delete(url)
           self.assertEqual(response.status_code, status.HTTP_204_NO_CONTENT)
           # Ensure the product is deleted
           product = Product.objects.filter(id=self.product.id).first()
           self.assertIsNone(product)
   ```

4. **Run the tests**:

   * Use the Django test runner to execute your tests:

     ```bash
     python manage.py test
     ```

---

### **Task 4: Write Authentication Tests (Optional, 30 minutes)**

Testing authentication is critical to ensure only authorized users can access protected endpoints.

1. **Set up token authentication** (if not already done):

   * Follow the steps from Day 2 to set up token-based authentication using `djangorestframework-simplejwt`.
2. **Test that the API requires authentication**:

   * Write tests to ensure that unauthenticated users cannot access protected endpoints, while authenticated users can.
3. **Test the creation of products**:

   * Ensure that products can only be created when the user is authenticated. For example:

     ```python
     def test_create_product_authenticated(self):
         self.client.credentials(HTTP_AUTHORIZATION='Bearer <your_token>')
         url = reverse('product-list')
         data = {"name": "Tablet", "price": 400}
         response = self.client.post(url, data, format='json')
         self.assertEqual(response.status_code, status.HTTP_201_CREATED)
     ```

---

## **Lab Review**

### **Self-Check**:

* **Viewsets**: Did you convert your `Product` API to use a viewset? Does the viewset handle all CRUD operations automatically?
* **Routers**: Did you set up a router to automatically generate URLs for the viewset actions?
* **Testing**: Have you written tests for all the CRUD operations (create, read, update, delete)? Are your tests passing?

### **Instructor's Role**:

* Circulate the room and assist learners with any technical issues.
* Help with troubleshooting if tests are failing or if the viewset and router setup is incorrect.
* Ensure learners understand the difference between regular views and viewsets, as well as how routers simplify URL routing.

---

## **Next Steps**

* After completing this lab, learners will have a fully functional product API using viewsets and routers, as well as tests to verify that their API works correctly.
* In **Day 4**, we will explore **Deployment**, **Authentication Best Practices**, and **API Versioning**.

