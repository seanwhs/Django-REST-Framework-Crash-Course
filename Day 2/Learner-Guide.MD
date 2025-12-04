# **Day 2 Learner Guide: Authentication, Permissions, Filtering, and Pagination**

## **Introduction**

In **Day 2**, we will dive deeper into Django Rest Framework (DRF) and explore key features that help you secure, manage, and optimize your APIs:

* **Authentication**: Verify the identity of users accessing your API.
* **Permissions**: Control who can access specific resources.
* **Filtering**: Enable users to query the data based on specific criteria.
* **Pagination**: Break down large datasets into smaller, more manageable chunks.

By the end of the day, you'll have a secure, feature-rich API that handles large datasets efficiently.

---

## **1. Authentication in DRF**

### **What is Authentication?**

Authentication is the process of verifying the identity of a user or an application. In DRF, this ensures that only authorized users can access your API endpoints.

### **Token Authentication**

In DRF, token-based authentication is commonly used to secure APIs. Users authenticate by providing a token in the request header, rather than relying on cookies or sessions.

### **Steps to Implement Token Authentication:**

1. **Install DRF Simple JWT** (JSON Web Token):

   ```bash
   pip install djangorestframework-simplejwt
   ```

2. **Update `settings.py` to Enable Token Authentication**:
   Add the following to your `INSTALLED_APPS` and `DEFAULT_AUTHENTICATION_CLASSES`:

   ```python
   INSTALLED_APPS = [
       # Add 'rest_framework' to installed apps
       'rest_framework',
       'rest_framework_simplejwt',
   ]

   REST_FRAMEWORK = {
       'DEFAULT_AUTHENTICATION_CLASSES': [
           'rest_framework_simplejwt.authentication.JWTAuthentication',
       ],
   }
   ```

3. **Create Token Views**:
   Add routes for obtaining and refreshing tokens:

   ```python
   from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

   urlpatterns = [
       path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
       path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
   ]
   ```

4. **Use Token Authentication in API Views**:
   You can now secure any view using DRF's `IsAuthenticated` permission class:

   ```python
   from rest_framework.permissions import IsAuthenticated

   class ProductList(APIView):
       permission_classes = [IsAuthenticated]

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

5. **Testing Token Authentication**:

   * **Get Token**: Send a `POST` request to `/api/token/` with `username` and `password`.
   * **Send Token**: In subsequent requests, include the token in the `Authorization` header:

     ```http
     Authorization: Bearer <your_token>
     ```

---

## **2. Permissions in DRF**

### **What Are Permissions?**

Permissions determine whether a user is allowed to access a particular API endpoint. DRF provides several built-in permissions, and you can also create custom ones.

### **Common Built-In Permissions**:

* **IsAuthenticated**: Only authenticated users can access the endpoint.
* **IsAdminUser**: Only admin users can access the endpoint.
* **IsAuthenticatedOrReadOnly**: Allows read-only access for unauthenticated users and full access for authenticated users.

### **Steps to Apply Permissions**:

1. **Apply Built-in Permissions**:
   Add the `permission_classes` attribute to your views:

   ```python
   from rest_framework.permissions import IsAuthenticated

   class ProductList(APIView):
       permission_classes = [IsAuthenticated]

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

2. **Create Custom Permissions**:
   You can define custom permissions to implement more specific access control. For example, only allow a product's creator to edit it:

   ```python
   from rest_framework.permissions import BasePermission

   class IsProductOwner(BasePermission):
       def has_object_permission(self, request, view, obj):
           return obj.owner == request.user
   ```

3. **Apply Custom Permissions**:

   ```python
   class ProductDetail(APIView):
       permission_classes = [IsProductOwner]

       def get(self, request, pk):
           product = get_object_or_404(Product, pk=pk)
           serializer = ProductSerializer(product)
           return Response(serializer.data)
   ```

---

## **3. Filtering in DRF**

### **What is Filtering?**

Filtering allows you to narrow down the dataset based on certain criteria. This is especially useful when you have large amounts of data and need to retrieve specific results.

### **Steps to Implement Filtering**:

1. **Install `django-filter`**:

   ```bash
   pip install django-filter
   ```

2. **Configure Filtering in Views**:
   Use `DjangoFilterBackend` to enable filtering in your API views:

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

3. **Use Filter Parameters**:
   For example, you can filter products by price:

   * `/api/products/?price__lte=100` (Products with price less than or equal to 100)
   * `/api/products/?price__gte=50&quantity__lte=10` (Products with price >= 50 and quantity <= 10)

---

## **4. Searching in DRF**

### **What is Searching?**

Searching enables users to find specific data by matching text within the fields of your model (e.g., searching by product name or description).

### **Steps to Implement Search**:

1. **Add `search_fields` to Your View**:

   ```python
   class ProductList(APIView):
       search_fields = ['name', 'description']

       def get(self, request):
           products = Product.objects.all()
           serializer = ProductSerializer(products, many=True)
           return Response(serializer.data)
   ```

2. **Use Search Parameters**:
   Example query to search for products with the word "laptop" in the name:

   * `/api/products/?search=laptop`

---

## **5. Pagination in DRF**

### **What is Pagination?**

Pagination allows you to split large datasets into smaller, manageable chunks, improving performance and user experience.

### **Steps to Implement Pagination**:

1. **Configure Pagination Globally in `settings.py`**:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
       'PAGE_SIZE': 10,  # Number of items per page
   }
   ```

2. **Apply Pagination to Your View**:
   You can manually apply pagination in your views:

   ```python
   from rest_framework.pagination import PageNumberPagination
   from rest_framework.response import Response

   class ProductList(APIView):
       def get(self, request):
           paginator = PageNumberPagination()
           products = Product.objects.all()
           result_page = paginator.paginate_queryset(products, request)
           serializer = ProductSerializer(result_page, many=True)
           return paginator.get_paginated_response(serializer.data)
   ```

3. **Test Pagination**:

   * Example endpoint: `/api/products/?page=2`
   * This will return the second page of products with 10 items per page.

---

## **Lab Exercise: Apply Authentication, Permissions, Filtering, and Pagination**

### **Task**:

In this lab, you will apply everything you’ve learned today to your own **Product API**. You will:

1. Implement **token-based authentication** to secure your API.
2. Restrict access to the **ProductList** API using **permissions** (i.e., only authenticated users can view products).
3. Add **filtering** and **search** functionality to allow users to filter products by price and search by name.
4. Implement **pagination** to display only a limited number of products per page (e.g., 10 products per page).

---

## **Review and Quiz**

At the end of the lab, you will take a **quiz** to test your understanding of:

* Token-based authentication.
* Permissions.
* Filtering and searching functionality.
* Pagination.

---

## **Conclusion**

By the end of **Day 2**, you should now have a secure, feature-rich API with token-based authentication, permission controls, advanced querying capabilities (filtering and searching), and pagination to handle large datasets.

