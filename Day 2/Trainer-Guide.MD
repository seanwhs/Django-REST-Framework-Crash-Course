# **Day 2 Trainer Guide: Authentication, Permissions, Filtering, and Pagination**

## **Overview**

**Objective**: By the end of Day 2, learners should be able to:

* Secure their APIs using **token-based authentication**.
* Understand and apply **permissions** to control access.
* Implement **filtering and searching** to allow users to query data effectively.
* Set up **pagination** to manage large datasets and optimize API performance.

---

### **Session Breakdown**

| **Time**  | **Topic**                   | **Duration** | **Trainer Notes**                                                                                 |
| --------- | --------------------------- | ------------ | ------------------------------------------------------------------------------------------------- |
| **00:00** | **Introduction to Day 2**   | 10 minutes   | Review of Day 1 and a brief overview of the topics covered today.                                 |
| **00:10** | **Authentication in DRF**   | 30 minutes   | Explain token-based authentication, guide learners through installation and configuration.        |
| **00:40** | **Permissions in DRF**      | 30 minutes   | Walk learners through applying permissions and creating custom permissions.                       |
| **01:10** | **Filtering in DRF**        | 30 minutes   | Demonstrate the use of `django-filter` for advanced filtering.                                    |
| **01:40** | **Searching in DRF**        | 20 minutes   | Guide learners on adding search functionality to their API.                                       |
| **02:00** | **Pagination in DRF**       | 30 minutes   | Explain how to paginate large datasets and improve performance.                                   |
| **02:30** | **Lab: Apply All Concepts** | 40 minutes   | Give learners time to apply token authentication, permissions, filtering, search, and pagination. |
| **03:10** | **Quiz & Review**           | 20 minutes   | Administer a quiz, review key takeaways, and clear up any confusion.                              |
| **03:30** | **Wrap-Up & Preview Day 3** | 10 minutes   | End the session by previewing what will be covered in Day 3.                                      |

---

## **Session Preparation**

* Ensure **Django** and **DRF** are set up, and that learners have access to the necessary packages (`djangorestframework`, `django-filter`, and `djangorestframework-simplejwt`).
* Prepare the **Product API** from Day 1 as a starting point for today’s exercises.
* Have a **code editor** or **IDE** ready for live coding demonstrations.
* Ensure learners have access to **Postman** or **cURL** for testing the API.

---

## **Detailed Trainer Instructions**

### **1. Introduction to Day 2** (10 minutes)

* **Objective**: Briefly recap the key concepts from Day 1 and introduce today’s topics.
* **What to cover**:

  * **Authentication** (Token Authentication)
  * **Permissions** (Controlling access to API endpoints)
  * **Filtering** and **Searching** (Allowing users to query large datasets)
  * **Pagination** (Managing large datasets with pagination)
* **Interactive Question**: Ask the class, "Why do we need authentication for APIs? Why not just open everything up?"

---

### **2. Authentication in DRF** (30 minutes)

#### **Key Concepts**:

* **Token Authentication**: Using tokens instead of sessions to verify user identity.
* **JWT (JSON Web Token)**: A popular standard for token authentication (alternatively, you can use DRF’s default token authentication).

#### **Trainer Instructions**:

1. **Explain Token Authentication**:

   * Explain that token authentication is stateless, meaning the server doesn't need to maintain sessions.
   * Discuss how the `access` token is used to authenticate requests.

2. **Walkthrough**:

   * Guide learners to install the `djangorestframework-simplejwt` package.
   * Show how to add the JWT authentication settings in `settings.py`.

     ```python
     INSTALLED_APPS = [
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

   * Show how to create the `/api/token/` endpoint to obtain JWT tokens:

     ```python
     from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

     urlpatterns = [
         path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
         path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
     ]
     ```

4. **Test Token Authentication**:

   * Instruct learners to test the `/api/token/` endpoint by sending a `POST` request with their `username` and `password` to obtain an access token.
   * Show how to authenticate subsequent requests by passing the token in the `Authorization` header.

5. **Lab Task**:

   * Have learners implement **token authentication** for their Product API and secure it with the `IsAuthenticated` permission class.

---

### **3. Permissions in DRF** (30 minutes)

#### **Key Concepts**:

* **Permissions**: Control access to views based on the user’s authentication status.
* **Common Permissions**:

  * `IsAuthenticated`
  * `IsAdminUser`
  * Custom permissions (e.g., allow access only to the creator of a product).

#### **Trainer Instructions**:

1. **Explain Permissions**:

   * Discuss how permissions are applied globally via settings or locally on a per-view basis.
   * Introduce `IsAuthenticated` and other built-in permissions.

2. **Walkthrough**:

   * Guide learners through applying the `IsAuthenticated` permission to the `ProductList` API.

     ```python
     from rest_framework.permissions import IsAuthenticated

     class ProductList(APIView):
         permission_classes = [IsAuthenticated]

         def get(self, request):
             products = Product.objects.all()
             serializer = ProductSerializer(products, many=True)
             return Response(serializer.data)
     ```

3. **Create Custom Permissions**:

   * Show how to create a custom permission to allow only the owner of a product to edit or delete it:

     ```python
     from rest_framework.permissions import BasePermission

     class IsProductOwner(BasePermission):
         def has_object_permission(self, request, view, obj):
             return obj.owner == request.user
     ```

4. **Lab Task**:

   * Learners should apply **permissions** to their Product API, ensuring only authenticated users can access the `ProductList` endpoint.
   * Challenge them to create a **custom permission** that only allows the owner to update or delete their product.

---

### **4. Filtering in DRF** (30 minutes)

#### **Key Concepts**:

* **Filtering**: Limit the data returned by the API based on query parameters.

#### **Trainer Instructions**:

1. **Explain Filtering**:

   * Introduce filtering as a way to limit data, useful for large datasets.
   * Discuss how `django-filter` integrates with DRF.

2. **Walkthrough**:

   * Guide learners to install `django-filter`:

     ```bash
     pip install django-filter
     ```

   * Show how to add `DjangoFilterBackend` and define filterable fields in the view:

     ```python
     from django_filters.rest_framework import DjangoFilterBackend
     from rest_framework import filters

     class ProductList(APIView):
         filter_backends = (DjangoFilterBackend, filters.OrderingFilter)
         filterset_fields = ['price', 'quantity']

         def get(self, request):
             products = Product.objects.all()
             serializer = ProductSerializer(products, many=True)
             return Response(serializer.data)
     ```

3. **Lab Task**:

   * Have learners implement **filtering** in their `ProductList` API to filter by price or quantity (e.g., `/api/products/?price__lte=100`).

---

### **5. Searching in DRF** (20 minutes)

#### **Key Concepts**:

* **Searching**: Allow users to search through the dataset using query parameters.

#### **Trainer Instructions**:

1. **Explain Searching**:

   * Show how to add search functionality with `search_fields` to allow searching by product name or category.

2. **Walkthrough**:

   * Guide learners to add the `search_fields` attribute:

     ```python
     class ProductList(APIView):
         search_fields = ['name', 'category']

         def get(self, request):
             products = Product.objects.all()
             serializer = ProductSerializer(products, many=True)
             return Response(serializer.data)
     ```

3. **Lab Task**:

   * Learners should enable **searching** on their `ProductList` API, allowing search by name or category (e.g., `/api/products/?search=laptop`).

---

### **6. Pagination in DRF** (30 minutes)

#### **Key Concepts**:

* **Pagination**: Split large datasets into pages for easier handling and better performance.

#### **Trainer Instructions**:

1. **Explain Pagination**:

   * Discuss the importance of pagination when dealing with large datasets to avoid overwhelming the client and server.

2. **Walkthrough**:

   * Show how to enable pagination in `settings.py`:

     ```python
     REST_FRAMEWORK = {
     ```


````
     'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
     'PAGE_SIZE': 10,
 }
 ```
````

* Demonstrate how to paginate query results in views:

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

3. **Lab Task**:

   * Have learners implement **pagination** on their `ProductList` API to limit the number of products per page.

---

### **7. Lab: Apply All Concepts** (40 minutes)

* **Objective**: Learners apply all the concepts from today’s session:

  1. Implement **token authentication**.
  2. Add **permissions** for authenticated access.
  3. Enable **filtering** and **searching**.
  4. Implement **pagination**.

* **Trainer's Role**: Circulate and assist learners with any issues during the lab. Ensure they understand how to apply the concepts and troubleshoot common issues.

---

### **8. Quiz & Review** (20 minutes)

* Administer a **quiz** covering the topics of authentication, permissions, filtering, and pagination.
* **Quiz Questions Example**:

  1. What is the purpose of token authentication in DRF?
  2. How would you restrict an API view to authenticated users only?
  3. What is the difference between filtering and searching in DRF?
  4. How can you paginate API responses in DRF?

---

### **9. Wrap-Up & Preview Day 3** (10 minutes)

* Summarize the key concepts covered today.
* Give learners a preview of **Day 3**, which will cover **Viewsets**, **Routers**, and **Testing APIs**.

