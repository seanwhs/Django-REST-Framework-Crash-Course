### **Slide 1: Title Slide**

---

#### **Day 2: Authentication, Permissions, Filtering, and Pagination**

* **Topic**: Enhancing APIs with Authentication and Permissions
* **Learning Objectives**:

  * Implement token-based authentication in DRF.
  * Set up permissions for secure access.
  * Add filtering, searching, and pagination to APIs.

---

### **Slide 2: Authentication Overview**

---

#### **What is Authentication?**

* **Definition**: Authentication verifies the identity of a user or application.
* **Goal**: Secure your API by ensuring only authorized users can access certain resources.
* **Types of Authentication in DRF**:

  * Session-based authentication (default in Django)
  * Token-based authentication (commonly used for APIs)

**Authentication Flow**:

1. User logs in with credentials.
2. Server verifies credentials.
3. Server issues a token.
4. User sends token with subsequent requests for authentication.

---

### **Slide 3: Token Authentication in DRF**

---

#### **Setting Up Token Authentication**

* **Step 1**: Install the necessary package

  ```bash
  pip install djangorestframework-simplejwt
  ```

* **Step 2**: Update `settings.py` to configure token authentication.

  ```python
  REST_FRAMEWORK = {
      'DEFAULT_AUTHENTICATION_CLASSES': [
          'rest_framework.authentication.TokenAuthentication',
      ],
  }
  ```

* **Step 3**: Create an API endpoint to issue the token.

  ```python
  from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

  urlpatterns = [
      path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
      path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
  ]
  ```

---

### **Slide 4: Securing APIs with Token Authentication**

---

#### **How Token Authentication Works**

* **Login**:

  * User sends `username` and `password` to `/api/token/`.
  * Server returns a JWT token (`access` and `refresh` tokens).
* **Accessing Secured API Endpoints**:

  * User sends the token in the `Authorization` header:

    ```http
    Authorization: Bearer <your_token>
    ```
* **Example**:

  ```python
  from rest_framework.permissions import IsAuthenticated

  class ProductList(APIView):
      permission_classes = [IsAuthenticated]

      def get(self, request):
          # Secure the endpoint
          products = Product.objects.all()
          serializer = ProductSerializer(products, many=True)
          return Response(serializer.data)
  ```

---

### **Slide 5: Permissions in DRF**

---

#### **What Are Permissions?**

* **Definition**: Permissions determine whether a user can access a particular resource.
* **Common Permission Classes**:

  * `IsAuthenticated`: Allows access only to authenticated users.
  * `IsAdminUser`: Grants access only to admin users.
  * `IsAuthenticatedOrReadOnly`: Read access for anyone, write access for authenticated users.

#### **Applying Permissions in Views**

* **Example**:

  ```python
  from rest_framework.permissions import IsAuthenticated

  class ProductList(APIView):
      permission_classes = [IsAuthenticated]

      def get(self, request):
          products = Product.objects.all()
          serializer = ProductSerializer(products, many=True)
          return Response(serializer.data)
  ```

---

### **Slide 6: Custom Permissions**

---

#### **Creating Custom Permissions**

* **Custom Permission**: Write your own rules to control access.
* **Example**: Only the creator of a product can edit or delete it.

```python
from rest_framework.permissions import BasePermission

class IsProductOwner(BasePermission):
    def has_object_permission(self, request, view, obj):
        return obj.owner == request.user
```

* Apply to a view:

  ```python
  class ProductDetail(APIView):
      permission_classes = [IsProductOwner]

      def get(self, request, pk):
          product = get_object_or_404(Product, pk=pk)
          serializer = ProductSerializer(product)
          return Response(serializer.data)
  ```

---

### **Slide 7: Filtering in DRF**

---

#### **Why Filtering?**

* **Purpose**: Filter data to retrieve only the relevant records.
* **Common Use Cases**:

  * Filtering by date, price, category, etc.
  * Useful for large datasets.

#### **Using `django-filter` for Filtering**

1. Install `django-filter`:

   ```bash
   pip install django-filter
   ```

2. Configure Filtering in Views:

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

* **Example Query**: `/api/products/?price__lte=100`

---

### **Slide 8: Searching in DRF**

---

#### **Adding Search Functionality**

* **Purpose**: Allow users to search for specific fields (e.g., by `name` or `description`).
* **Steps**:

  * Define which fields should be searchable using the `search_fields` attribute.

#### **Example**:

```python
class ProductList(APIView):
    search_fields = ['name', 'description']

    def get(self, request):
        products = Product.objects.all()
        serializer = ProductSerializer(products, many=True)
        return Response(serializer.data)
```

* **Example Query**: `/api/products/?search=laptop`

---

### **Slide 9: Pagination in DRF**

---

#### **Why Pagination?**

* **Purpose**: Break large datasets into smaller, more manageable chunks to improve performance.
* **Default Pagination in DRF**:

  * `PageNumberPagination`: Display a specific number of results per page.

#### **Configuring Pagination**:

1. Update `settings.py`:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
       'PAGE_SIZE': 10,
   }
   ```

2. **Apply Pagination**:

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

---

### **Slide 10: Recap of Day 2**

---

#### **Key Takeaways**

* **Token Authentication**: Secures your API by verifying users via tokens.
* **Permissions**: Control access using built-in or custom permissions.
* **Filtering and Searching**: Help users efficiently query large datasets.
* **Pagination**: Break down large datasets into manageable pages for better performance and usability.

---

### **Slide 11: Lab Time**

---

#### **Lab: Implement Authentication, Permissions, Filtering, and Pagination**

* **Task**: Build and enhance the `Product API` to:

  * Secure endpoints with **token-based authentication**.
  * Restrict access with **permissions**.
  * Implement **filtering** and **search** features.
  * Add **pagination** to the product list.

* **Instructor Support**: Assist with implementing these features and troubleshooting any issues.

---

### **Slide 12: Quiz and Wrap-Up**

---

#### **Day 2 Quiz**

* Test your understanding of:

  * Token authentication setup.
  * Applying permissions to API views.
  * Filtering and searching data.
  * Implementing pagination for large datasets.

#### **Looking Ahead to Day 3**

* On Day 3, we will dive into **Viewsets**, **Routers**, and **Testing DRF APIs**.

---

### **End of Day 2 Slide Deck**

---

This **Slide Deck** covers the core topics of Day 2 with concise explanations and clear visuals/code snippets. 