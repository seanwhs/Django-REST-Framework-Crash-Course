
### **Day 2 Lesson Plan: Authentication, Permissions, Filtering, and Pagination**

#### **Objective:**

By the end of Day 2, learners will be able to:

* Implement token-based authentication in DRF.
* Understand and apply different types of permissions (e.g., IsAuthenticated).
* Add filtering and pagination to API views to manage large datasets.

---

#### **Total Duration**: **3 Hours**

---

### **1. Recap of Day 1** (10 minutes)

* **Goal**: Refresh learners’ memories on key concepts from Day 1.
* **Activities**:

  * Quick review of core DRF concepts:

    * Models, serializers, views, and URL routing.
  * Discuss any challenges learners faced during the lab or quiz on Day 1.
  * Brief Q&A session to clarify any lingering questions.

---

### **2. Introduction to Authentication in DRF** (30 minutes)

* **Goal**: Teach learners how to secure their APIs using token-based authentication.
* **Activities**:

  * **Explain Authentication**:

    * Authentication verifies who the user is. Discuss the difference between authentication and authorization.

  * **Token-Based Authentication**:

    * Introduce DRF’s token authentication system.
    * Discuss how token-based authentication is often used for APIs that need to verify users without maintaining sessions (stateless authentication).

  * **Setting Up Token Authentication**:

    * Install the `djangorestframework-simplejwt` library for JWT authentication (or `djangorestframework` token authentication if preferred).

      ```bash
      pip install djangorestframework-simplejwt
      ```
    * **Setup**:

      * Update `INSTALLED_APPS` and configure DRF’s authentication settings in `settings.py`.
      * Demonstrate how to generate JWT tokens for users and send them with API requests for authentication.

  * **Implementation**:

    * Create an authentication view that issues a token upon receiving the correct credentials.
    * Update the API views to require token authentication using `IsAuthenticated`.

    ```python
    # settings.py
    INSTALLED_APPS = [
        ...
        'rest_framework',
        'rest_framework.authtoken',
    ]

    REST_FRAMEWORK = {
        'DEFAULT_AUTHENTICATION_CLASSES': [
            'rest_framework.authentication.TokenAuthentication',
        ],
    }
    ```

  * **Demo**:

    * Show how to use `curl` or Postman to request a token by sending `POST` requests to the `/api/token/` endpoint.
    * Demonstrate using the token to access secured views.

  * **Hands-On Exercise**:

    * Learners will implement token-based authentication for their own `Product` API from Day 1.
    * After that, they'll secure the `ProductList` API so that only authenticated users can view products.

---

### **3. Permissions in DRF** (30 minutes)

* **Goal**: Teach learners how to control who has access to their API endpoints.
* **Activities**:

  * **Explain Permissions**:

    * Permissions define who can access a particular API endpoint. Discuss common permissions such as `IsAuthenticated`, `IsAdminUser`, `IsOwner`, etc.
    * Introduce DRF’s built-in permission classes.
  * **Apply Permissions**:

    * Demonstrate how to apply the `IsAuthenticated` permission to restrict access to authenticated users only.
    * Explain how `IsAdminUser` can be used to limit access to admins.
  * **Hands-On Exercise**:

    * Learners will add the `IsAuthenticated` permission to their `ProductList` API to ensure that only logged-in users can access it.
    * Implement a custom permission that allows only the product creator to update or delete their product.

    ```python
    # Example: Restricting view to authenticated users
    from rest_framework.permissions import IsAuthenticated

    class ProductList(APIView):
        permission_classes = [IsAuthenticated]

        def get(self, request):
            products = Product.objects.all()
            serializer = ProductSerializer(products, many=True)
            return Response(serializer.data)
    ```

---

### **4. Filtering and Searching in DRF** (30 minutes)

* **Goal**: Introduce filtering and searching capabilities in DRF to manage large datasets.
* **Activities**:

  * **Explain Filtering**:

    * Filtering is used to limit the data returned by the API. This is especially useful for large datasets.
    * Introduce `django-filter` library, which integrates well with DRF for query-based filtering.
    * **Installation**:

      ```bash
      pip install django-filter
      ```
  * **Filter Backend in DRF**:

    * Configure DRF to use `DjangoFilterBackend` for filtering.
    * Show learners how to filter products by price, quantity, etc., using query parameters (e.g., `/api/products/?price__lte=100`).
  * **Implementing Search**:

    * Introduce the `search_fields` option to enable search functionality in APIs.
    * Show how to implement search by `name` or `category` using query parameters.
  * **Hands-On Exercise**:

    * Learners will add filtering and searching to their `ProductList` API, allowing filtering by `price` and searching by `name`.
    * They will test it by making API calls with different query parameters (e.g., `/api/products/?price__lte=100`).

    ```python
    # Example: Adding filtering and search to Product API
    from django_filters.rest_framework import DjangoFilterBackend
    from rest_framework import filters

    class ProductList(APIView):
        permission_classes = [IsAuthenticated]
        filter_backends = (DjangoFilterBackend, filters.OrderingFilter)
        filterset_fields = ['price', 'quantity']
        search_fields = ['name']

        def get(self, request):
            products = Product.objects.all()
            serializer = ProductSerializer(products, many=True)
            return Response(serializer.data)
    ```

---

### **5. Pagination in DRF** (30 minutes)

* **Goal**: Introduce pagination to split large datasets into smaller, manageable chunks.
* **Activities**:

  * **Explain Pagination**:

    * Discuss the importance of pagination in APIs that deal with large datasets, allowing the client to request data in pages rather than all at once.
  * **Configure Pagination**:

    * Show how to configure global pagination in `settings.py`:

      ```python
      REST_FRAMEWORK = {
          'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
          'PAGE_SIZE': 10
      }
      ```
    * Introduce `LimitOffsetPagination` and `CursorPagination` as alternatives.
  * **Hands-On Exercise**:

    * Learners will implement pagination in their `ProductList` API.
    * They will test the pagination feature by calling `/api/products/` and examining the paginated response.

    ```python
    # Example: Pagination in DRF
    from rest_framework.pagination import PageNumberPagination
    from rest_framework.response import Response

    class ProductList(APIView):
        permission_classes = [IsAuthenticated]

        def get(self, request):
            paginator = PageNumberPagination()
            products = Product.objects.all()
            result_page = paginator.paginate_queryset(products, request)
            serializer = ProductSerializer(result_page, many=True)
            return paginator.get_paginated_response(serializer.data)
    ```

---

### **6. Lab: Apply Authentication, Permissions, Filtering, and Pagination** (40 minutes)

* **Goal**: Allow learners to apply what they've learned by building an enhanced API.
* **Activities**:

  * **Task**: Learners will enhance their `Product API` by implementing the following:

    1. **Token-based authentication** to secure the API.
    2. **Permissions**: Only authenticated users can access product data.
    3. **Filtering and Searching**: Allow filtering by `price` and `quantity`, and searching by `name`.
    4. **Pagination**: Paginate the list of products to show 10 products per page.
  * **Instructor Support**: Walk around the room, assisting learners as they implement these features.

---

### **7. Quiz & Review** (20 minutes)

* **Goal**: Test learners' understanding of the day’s concepts.
* **Activities**:

  * **Quiz**:

    * Administer a short quiz covering authentication, permissions, filtering, and pagination in DRF.
  * **Review**:

    * Go through the quiz answers and clarify any misunderstandings.
    * Discuss common mistakes learners might encounter while applying these concepts.

---

### **8. Wrap-Up and Preview of Day 3** (10 minutes)

* **Goal**: Conclude the session and provide a preview of Day 3.
* **Activities**:

  * **Key Takeaways**:

    * DRF offers powerful tools for managing authentication, permissions, filtering, and pagination.
    * Proper API security and handling of large datasets are critical in modern web applications.
  * **Preview of Day 3**:

    * Day 3 will dive into advanced topics like **Viewsets**, **Routers**, and **Testing APIs**.

---

#### **Materials for Day 2**:

* **Slides**: Authentication, Permissions, Filtering, and Pagination.
* **Learner Guide**: Detailed instructions for implementing token-based authentication, permissions, filtering, and pagination.
* **Trainer Guide**: Instructor’s reference for guiding learners through the session.
* **Quiz**: Assessment


to evaluate the understanding of authentication, permissions, filtering, and pagination concepts.

---

This **Day 2 Lesson Plan** covers authentication, permissions, filtering, and pagination in DRF, key concepts that help in building more secure, flexible, and efficient APIs.
