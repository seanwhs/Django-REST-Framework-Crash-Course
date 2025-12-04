# **Day 2 Quiz: Authentication, Permissions, Filtering, Searching, and Pagination**

### **Multiple Choice Questions (MCQ)**

1. **What is the primary purpose of token-based authentication in Django Rest Framework (DRF)?**

   * a) To keep the server stateful
   * b) To allow users to log in via cookies
   * c) To provide a stateless mechanism for authenticating users
   * d) To allow any user to access any API endpoint

   **Correct Answer**: c) To provide a stateless mechanism for authenticating users

---

2. **Which of the following permission classes would you use in DRF to ensure that only authenticated users can access an API endpoint?**

   * a) `IsAuthenticatedOrReadOnly`
   * b) `IsAdminUser`
   * c) `IsAuthenticated`
   * d) `AllowAny`

   **Correct Answer**: c) `IsAuthenticated`

---

3. **In Django Rest Framework, which of the following classes would you use to implement filtering for the `ProductList` API by product price and quantity?**

   * a) `OrderingFilter`
   * b) `DjangoFilterBackend`
   * c) `SearchFilter`
   * d) `Pagination`

   **Correct Answer**: b) `DjangoFilterBackend`

---

4. **What does the `IsAuthenticatedOrReadOnly` permission class do?**

   * a) Allows only unauthenticated users to view the API
   * b) Grants access only to users with admin rights
   * c) Allows read-only access to unauthenticated users and full access to authenticated users
   * d) Denies all access to authenticated users

   **Correct Answer**: c) Allows read-only access to unauthenticated users and full access to authenticated users

---

5. **Which of the following is the correct syntax for setting up pagination globally in DRF’s `settings.py`?**

   * a)

     ```python
     REST_FRAMEWORK = {
         'PAGE_SIZE': 20
     }
     ```
   * b)

     ```python
     REST_FRAMEWORK = {
         'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
         'PAGE_SIZE': 10
     }
     ```
   * c)

     ```python
     REST_FRAMEWORK = {
         'DEFAULT_PAGINATION_CLASS': 'django.rest_framework.pagination.PageNumberPagination',
         'PAGE_SIZE': 10
     }
     ```
   * d)

     ```python
     REST_FRAMEWORK = {
         'DEFAULT_PAGINATION_CLASS': 'rest_framework.paginators.PageNumberPagination',
         'PAGE_SIZE': 20
     }
     ```

   **Correct Answer**: b)

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.PageNumberPagination',
       'PAGE_SIZE': 10
   }
   ```

---

### **True or False**

6. **Token-based authentication requires the user to log in with their username and password every time they make a request to the API.**

   * True
   * False

   **Correct Answer**: False
   (Once the user logs in and receives a token, they can use the token to authenticate subsequent requests without needing to log in again.)

---

7. **Custom permissions in DRF can only be applied globally and not at the view level.**

   * True
   * False

   **Correct Answer**: False
   (Custom permissions can be applied to specific views by using the `permission_classes` attribute.)

---

8. **Filtering and ordering in DRF can be enabled using the `DjangoFilterBackend` and `OrderingFilter` classes.**

   * True
   * False

   **Correct Answer**: True

---

9. **Pagination in DRF is used to limit the number of results returned by an API view, typically when dealing with large datasets.**

   * True
   * False

   **Correct Answer**: True

---

### **Short Answer Questions**

10. **What is the role of the `IsProductOwner` permission class in DRF?**

* **Answer**:
  The `IsProductOwner` permission class ensures that only the user who created a product (i.e., the owner) can access, update, or delete that product. This is done by comparing the `owner` field of the product object to the `request.user` to confirm ownership.

---

11. **How can you enable search functionality in a DRF view? Provide a code snippet showing how to add a `search_fields` attribute to a view.**

* **Answer**:
  You can enable search functionality by adding the `search_fields` attribute to your view. Here’s an example:

  ```python
  class ProductList(APIView):
      search_fields = ['name', 'category']

      def get(self, request):
          products = Product.objects.all()
          serializer = ProductSerializer(products, many=True)
          return Response(serializer.data)
  ```

  This will allow users to search for products by `name` or `category`.

---

12. **What is the difference between filtering and searching in Django Rest Framework?**

* **Answer**:
  **Filtering** is used to limit the dataset based on specific criteria, such as price or quantity, using query parameters like `price__lte=100`.
  **Searching** allows users to find data by matching a search term across specified fields (e.g., `search=laptop`), typically using the `search_fields` attribute in DRF.

---

13. **Explain how pagination is implemented in DRF. Provide an example of how you would paginate a list of products using `PageNumberPagination`.**

* **Answer**:
  Pagination in DRF can be configured globally via `settings.py` or manually within views. To use pagination manually, you can create a `PageNumberPagination` instance and apply it to your dataset as follows:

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

  This will paginate the product list and return only a subset of the products per page, based on the query parameter `page`.

---

### **Fill in the Blanks**

14. **To enable token authentication in Django Rest Framework, you need to install the package `__________`.**

* **Answer**: `djangorestframework-simplejwt`

---

15. **To allow filtering by fields like `price` and `quantity` in DRF, you should use the class `__________`.**

* **Answer**: `DjangoFilterBackend`

---

16. **To implement pagination in DRF, you can use the pagination class `__________`.**

* **Answer**: `PageNumberPagination`

---

### **Practical Task**

17. **In this practical task, you need to:**

* Implement **Token Authentication** in a DRF-based product API.
* Restrict access to the `ProductList` view so only authenticated users can view the products.
* Allow users to filter the products by `price` and `quantity` using query parameters.
* Implement pagination to display only 10 products per page.

**Solution Outline**:

1. Set up **JWT authentication** in `settings.py` and add token endpoints.
2. Apply the `IsAuthenticated` permission to the `ProductList` API.
3. Use `DjangoFilterBackend` to allow filtering by `price` and `quantity`.
4. Implement **pagination** using `PageNumberPagination`.

---

### **Quiz Review**

* After completing the quiz, review the answers with the class and clarify any doubts.
* Discuss the practical task and walk through a sample solution if needed.

