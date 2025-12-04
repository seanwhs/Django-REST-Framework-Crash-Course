# **Pre-Course Quiz: Django REST Framework**

### **Objective:**

To assess the learners' foundational understanding of Django, RESTful APIs, and Django REST Framework (DRF).

---

## **Part 1: Multiple Choice Questions**

---

**1. What is the purpose of Django REST Framework (DRF)?**

a) To manage databases in Django
b) To create and manage RESTful APIs in Django
c) To authenticate users in Django applications
d) To create dynamic front-end applications in Django

**Answer**: b) To create and manage RESTful APIs in Django

---

**2. Which of the following is NOT a core component of Django REST Framework?**

a) Serializers
b) ViewSets
c) URL routing
d) Widgets

**Answer**: d) Widgets

---

**3. Which HTTP method is typically used for retrieving data in a REST API?**

a) POST
b) PUT
c) GET
d) DELETE

**Answer**: c) GET

---

**4. In Django REST Framework, what is the purpose of a serializer?**

a) To authenticate users
b) To convert complex data types (like Django models) into Python data types
c) To manage database migrations
d) To handle user registration and login

**Answer**: b) To convert complex data types (like Django models) into Python data types

---

**5. Which of the following authentication methods does Django REST Framework support out of the box?**

a) OAuth2
b) JWT (JSON Web Token)
c) Token Authentication
d) LDAP Authentication

**Answer**: c) Token Authentication

---

**6. What is the primary use of Django’s `APIView` class in DRF?**

a) To create a user authentication system
b) To serve static files
c) To define API views for handling HTTP requests
d) To perform database queries directly

**Answer**: c) To define API views for handling HTTP requests

---

**7. Which of the following is a correct way to define a model serializer in DRF?**

a) `class ProductSerializer(ModelSerializer):`
b) `class ProductSerializer(serializers.Model):`
c) `class ProductSerializer(models.Model):`
d) `class ProductSerializer(serializers.Serializer):`

**Answer**: a) `class ProductSerializer(ModelSerializer):`

---

**8. What is the default permission class in Django REST Framework?**

a) `AllowAny`
b) `IsAuthenticated`
c) `IsAdminUser`
d) `IsAuthenticatedOrReadOnly`

**Answer**: b) `IsAuthenticated`

---

**9. Which HTTP status code is typically returned when a resource is successfully created via a POST request?**

a) 400 Bad Request
b) 404 Not Found
c) 200 OK
d) 201 Created

**Answer**: d) 201 Created

---

**10. What does the `django-rest-framework-jwt` package enable in a Django application?**

a) Token-based authentication using JWT (JSON Web Tokens)
b) ViewSet-based routing
c) Versioning of APIs
d) The handling of image uploads

**Answer**: a) Token-based authentication using JWT (JSON Web Tokens)

---

## **Part 2: True/False Questions**

---

**11. Django REST Framework can only be used with Django models and databases.**

**Answer**: False
(DRF can also be used with other data sources, not just Django models.)

---

**12. In DRF, a `ViewSet` automatically generates views for CRUD operations (Create, Read, Update, Delete).**

**Answer**: True
(ViewSets in DRF automatically generate views based on the methods defined, such as `list()`, `create()`, `update()`, and `destroy()`.)

---

**13. API versioning in Django REST Framework is optional but useful for maintaining backward compatibility.**

**Answer**: True
(API versioning is not mandatory but helps ensure that clients continue to work with the API even after breaking changes are introduced.)

---

**14. The `IsAdminUser` permission allows access to any user with a superuser status.**

**Answer**: True
(`IsAdminUser` grants access to any user who has `is_staff=True` in Django’s `User` model.)

---

**15. Django REST Framework allows you to use different authentication methods like Token Authentication, OAuth2, and Session Authentication.**

**Answer**: True
(Django REST Framework provides multiple options for authentication, including Token, OAuth2, and session-based.)

---

## **Part 3: Short Answer Questions**

---

**16. What is a RESTful API?**

**Answer**:
A **RESTful API** is an API that adheres to the principles of REST (Representational State Transfer). It uses HTTP methods (GET, POST, PUT, DELETE) for operations and is stateless, meaning each request from a client to the server must contain all necessary information for the server to fulfill the request. The API typically deals with resources that can be accessed and manipulated using URIs (Uniform Resource Identifiers).

---

**17. What is the purpose of a `ModelSerializer` in Django REST Framework?**

**Answer**:
A `ModelSerializer` in DRF is a type of serializer that automatically creates a serializer class based on a Django model. It simplifies the process of converting model instances into JSON format and vice versa, making it easier to create APIs that interact with Django models.

---

**18. Explain the difference between `APIView` and `ViewSet` in Django REST Framework.**

**Answer**:

* **`APIView`**: A class-based view that provides basic methods (e.g., `get()`, `post()`, `put()`) for handling HTTP requests. You must manually define methods for the actions you want to handle.
* **`ViewSet`**: A higher-level abstraction that automatically handles CRUD operations (create, read, update, delete). It provides default implementations for actions like `list()`, `create()`, and `retrieve()`, making it faster to implement common API patterns.

---

**19. What does the `IsAuthenticated` permission class do in Django REST Framework?**

**Answer**:
The `IsAuthenticated` permission class ensures that only authenticated users can access the view. If the user is not authenticated, DRF will return a `403 Forbidden` response.

---

**20. How would you implement token authentication in a Django REST Framework project?**

**Answer**:
To implement token authentication in DRF:

1. Install the `djangorestframework.authtoken` package.
2. Add `rest_framework.authtoken` to `INSTALLED_APPS`.
3. Run migrations to create the necessary database tables.
4. Configure the `DEFAULT_AUTHENTICATION_CLASSES` in `settings.py` to use `TokenAuthentication`:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_AUTHENTICATION_CLASSES': [
           'rest_framework.authentication.TokenAuthentication',
       ],
   }
   ```
5. Use the `ObtainAuthToken` view to generate tokens for users.

---

## **Part 4: Practical Exercise**

---

**21. Create a simple Django REST Framework API for managing a list of products.**

**Instructions**:

1. Create a `Product` model with fields like `name`, `price`, and `description`.
2. Create a `ProductSerializer` to serialize the `Product` model.
3. Implement a view using `APIView` or `ViewSet` to list and create products.
4. Add token authentication to the API.
5. Test the API using Postman.

**Answer**:
This would be a hands-on exercise where learners are required to build the API. The answer will vary depending on how they implement it, but it should include:

* A model for `Product`.
* A serializer for `Product`.
* A view that handles `GET` and `POST` requests for products.
* Token authentication to secure the API.

---

## **Conclusion**

The **Pre-Course Quiz** will provide valuable insights into your learners' current understanding of Django REST Framework and related concepts. It will also highlight areas where they might need extra attention or clarification during the course.

