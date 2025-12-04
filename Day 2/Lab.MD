# **Day 2 Lab: Implement Authentication, Permissions, Filtering, Searching, and Pagination**

## **Objective**

By the end of this lab, learners will:

1. Secure an API using **token-based authentication**.
2. Restrict access to API views using **permissions**.
3. Implement **filtering** and **searching** for query-based data retrieval.
4. Set up **pagination** to efficiently handle large datasets.

---

## **Lab Setup**

1. Ensure that your **Product API** from **Day 1** is running.
2. Install necessary dependencies (if not already done):

   ```bash
   pip install djangorestframework djangorestframework-simplejwt django-filter
   ```

---

## **Lab Tasks**

### **Task 1: Implement Token Authentication**

1. **Install JWT Authentication**:

   * Install the `djangorestframework-simplejwt` package if not already done.

   ```bash
   pip install djangorestframework-simplejwt
   ```

2. **Configure JWT Authentication**:

   * In `settings.py`, add `rest_framework_simplejwt` to `INSTALLED_APPS`.
   * Set the default authentication classes in `REST_FRAMEWORK` to use JWT.

   ```python
   INSTALLED_APPS = [
       # Add 'rest_framework' and 'rest_framework_simplejwt'
       'rest_framework',
       'rest_framework_simplejwt',
   ]

   REST_FRAMEWORK = {
       'DEFAULT_AUTHENTICATION_CLASSES': [
           'rest_framework_simplejwt.authentication.JWTAuthentication',
       ],
   }
   ```

3. **Create Token Endpoints**:

   * In `urls.py`, add the following to allow users to obtain and refresh tokens.

   ```python
   from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

   urlpatterns = [
       path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
       path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
   ]
   ```

4. **Test Token Authentication**:

   * Test by sending a `POST` request to `/api/token/` with your `username` and `password` in **Postman** or via `curl`. The response should include an `access` token and a `refresh` token.

5. **Use Token in Requests**:

   * Once you have the token, use the `Authorization` header in your API requests:

   ```http
   Authorization: Bearer <your_access_token>
   ```

6. **Verify Token Authentication**:

   * In your `ProductList` API, apply the `IsAuthenticated` permission class:

   ```python
   from rest_framework.permissions import IsAuthenticated

   class ProductList(APIView):
       permission_classes = [IsAuthenticated]

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

   * Try accessing the `ProductList` API. It should return `401 Unauthorized` without the token and return the product data with the token.

---

### **Task 2: Apply Permissions to Views**

1. **Restrict Access to ProductList**:

   * Update your `ProductList` API to ensure only authenticated users can access it by using the `IsAuthenticated` permission class.

   ```python
   from rest_framework.permissions import IsAuthenticated

   class ProductList(APIView):
       permission_classes = [IsAuthenticated]

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

2. **Create Custom Permission**:

   * Now, let's create a custom permission that ensures that only the **creator of the product** can edit or delete their own products.
   * Create a new permission class:

   ```python
   from rest_framework.permissions import BasePermission

   class IsProductOwner(BasePermission):
       def has_object_permission(self, request, view, obj):
           return obj.owner == request.user
   ```

3. **Apply Custom Permission to Product Detail API**:

   * Apply this custom permission to the `ProductDetail` API view so that only the creator of the product can update or delete it:

   ```python
   from rest_framework.views import APIView
   from rest_framework.response import Response
   from rest_framework.permissions import IsAuthenticated

   class ProductDetail(APIView):
       permission_classes = [IsProductOwner]

       def get(self, request, pk):
           product = get_object_or_404(Product, pk=pk)
           serializer = ProductSerializer(product)
           return Response(serializer.data)
   ```

4. **Test Permissions**:

   * Try to **update or delete** a product as a user who didn't create it. You should get a `403 Forbidden` response.

---

### **Task 3: Implement Filtering and Searching**

1. **Install django-filter**:

   * If you haven’t installed `django-filter` yet, install it:

   ```bash
   pip install django-filter
   ```

2. **Set Up Filtering in the API**:

   * Add the `DjangoFilterBackend` to the `ProductList` API to filter products by fields like `price` and `quantity`.

   ```python
   from django_filters.rest_framework import DjangoFilterBackend
   from rest_framework import filters

   class ProductList(APIView):
       filter_backends = (DjangoFilterBackend, filters.OrderingFilter)
       filterset_fields = ['price', 'quantity']
       ordering_fields = ['name', 'price']

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

3. **Use Filtering**:

   * Now you can filter the products using query parameters. For example:

     * `/api/products/?price__lte=100` to get products with price less than or equal to 100.
     * `/api/products/?quantity__gte=10` to filter products with a quantity greater than or equal to 10.

4. **Add Search Functionality**:

   * Add `search_fields` to allow search by name or description.

   ```python
   class ProductList(APIView):
       search_fields = ['name', 'description']

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

5. **Test Searching**:

   * Test the search functionality by querying with the `search` parameter:

     * `/api/products/?search=laptop` to find products that match the term "laptop".

---

### **Task 4: Implement Pagination**

1. **Set Global Pagination in settings.py**:

   * Enable pagination globally by modifying the `REST_FRAMEWORK` settings in `settings.py`:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
       'PAGE_SIZE': 10,
   }
   ```

2. **Apply Pagination to the Product API**:

   * If you'd prefer to manually paginate, you can use `PageNumberPagination` in your views:

   ```python
   from rest_framework.pagination import PageNumberPagination

   class ProductList(APIView):
       def get(self, request):
           paginator = PageNumberPagination()
           products = Product.objects.all()
           result_page = paginator.paginate_queryset(products, request)
           serializer = ProductSerializer(result_page, many=True)
           return paginator.get_paginated_response(serializer.data)
   ```

3. **Test Pagination**:

   * Try to access the API with the `page` query parameter:

     * `/api/products/?page=2` to view the second page of products (if you have more than 10 products).

---

## **Lab Review**

### **Self-Check**:

* **Token Authentication**: Did you secure the API with JWT? Can you authenticate and retrieve a token?
* **Permissions**: Did you restrict access using `IsAuthenticated`? Did you create a custom permission for product ownership?
* **Filtering and Searching**: Are you able to filter products by price and quantity? Can you search for a product by name?
* **Pagination**: Are you able to paginate the product list? Can you display 10 products per page?

### **Instructor's Role**:

* Circulate the room and assist learners with any technical issues.
* Answer questions about how to apply filters, search, and pagination.
* Ensure learners understand how to apply authentication and permissions effectively.

---

### **Next Steps**:

* After completing this lab, learners should be comfortable securing their APIs, restricting access, and implementing advanced data querying and pagination. They can now move on to **Day 3**, where they'll explore **Viewsets**, **Routers**, and **Testing DRF APIs**.

