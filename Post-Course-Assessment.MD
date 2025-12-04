# **Post-Course Assessment: Django REST Framework**

### **Objective:**

To evaluate the learners' understanding of the Django REST Framework and their ability to implement key features such as authentication, permissions, serializers, views, throttling, and more.

---

## **Part 1: Multiple Choice Questions**

---

**1. Which of the following is NOT a feature provided by Django REST Framework?**

a) Authentication
b) Serializers
c) Database migrations
d) ViewSets

**Answer**: c) Database migrations

---

**2. What is the purpose of a Serializer in Django REST Framework?**

a) To manage user authentication
b) To serialize Django models into JSON and vice versa
c) To handle database migrations
d) To define the URL routing for APIs

**Answer**: b) To serialize Django models into JSON and vice versa

---

**3. In Django REST Framework, what does the `IsAdminUser` permission class do?**

a) Allows any authenticated user to access the view
b) Grants access to users with `is_staff=True`
c) Restricts access to authenticated users only
d) Grants access to any user, regardless of their role

**Answer**: b) Grants access to users with `is_staff=True`

---

**4. What is the default method used for creating a new resource in a Django REST Framework API?**

a) GET
b) POST
c) PUT
d) DELETE

**Answer**: b) POST

---

**5. Which of the following methods is used in Django REST Framework's `APIView` to handle HTTP GET requests?**

a) `create()`
b) `retrieve()`
c) `list()`
d) `get()`

**Answer**: d) `get()`

---

**6. How do you add API versioning in Django REST Framework?**

a) By using query parameters in the URL
b) By using the `X-API-Version` header
c) By creating different views for each version
d) All of the above

**Answer**: d) All of the above

---

**7. What is the purpose of **`throttling`** in Django REST Framework?**

a) To limit the number of requests a user can make to prevent server overload
b) To speed up the response time of API endpoints
c) To cache data for faster responses
d) To automatically generate API documentation

**Answer**: a) To limit the number of requests a user can make to prevent server overload

---

**8. Which permission class would you use to allow only authenticated users to modify an API resource?**

a) `IsAuthenticated`
b) `AllowAny`
c) `IsAdminUser`
d) `IsAuthenticatedOrReadOnly`

**Answer**: a) `IsAuthenticated`

---

**9. Which Django model method is used to get or create a Token for a user?**

a) `User.get_token()`
b) `Token.objects.create()`
c) `Token.objects.get_or_create()`
d) `User.create_token()`

**Answer**: c) `Token.objects.get_or_create()`

---

**10. In Django REST Framework, which HTTP status code is typically returned after a successful API request to update an existing resource?**

a) 201 Created
b) 400 Bad Request
c) 404 Not Found
d) 200 OK

**Answer**: d) 200 OK

---

## **Part 2: True/False Questions**

---

**11. Django REST Framework allows only one type of authentication method to be used at a time.**

**Answer**: False
(DRF allows multiple authentication methods, such as token authentication and session authentication, to be used simultaneously.)

---

**12. The `ModelSerializer` class in Django REST Framework automatically handles database queries.**

**Answer**: False
(`ModelSerializer` handles the serialization and deserialization of model data, but you still need to define the `queryset` and database queries separately in views.)

---

**13. The `IsAuthenticatedOrReadOnly` permission class allows read access to everyone, but write access only to authenticated users.**

**Answer**: True
(`IsAuthenticatedOrReadOnly` grants access to all users for `GET`, `HEAD`, and `OPTIONS` requests, but requires authentication for `POST`, `PUT`, and `DELETE`.)

---

**14. API versioning is important to ensure that clients continue to work with the API even after breaking changes are introduced.**

**Answer**: True
(API versioning allows you to introduce new features without disrupting existing client applications by maintaining backward compatibility.)

---

**15. Django REST Framework automatically handles throttling of requests with the default settings.**

**Answer**: True
(Django REST Framework provides default throttling settings, such as `UserRateThrottle` and `AnonRateThrottle`, which can be configured in the settings file.)

---

## **Part 3: Short Answer Questions**

---

**16. Explain the difference between `APIView` and `ViewSet` in Django REST Framework.**

**Answer**:

* **`APIView`**: A lower-level class that requires explicit definition of methods (`get()`, `post()`, `put()`, etc.) for handling each HTTP request. It's more flexible but requires more boilerplate code.
* **`ViewSet`**: A higher-level abstraction that automatically provides implementations for common actions like `list()`, `create()`, `retrieve()`, and `destroy()`. It simplifies code when creating APIs with standard CRUD operations.

---

**17. How can you implement custom authentication in Django REST Framework?**

**Answer**:
To implement custom authentication, you need to create a custom authentication class that inherits from `BaseAuthentication`. The `authenticate` method should check the request and return either `None` (if authentication fails) or a `User` instance (if authentication succeeds). For example:

```python
from rest_framework.authentication import BaseAuthentication
from rest_framework.exceptions import AuthenticationFailed

class CustomAuthentication(BaseAuthentication):
    def authenticate(self, request):
        token = request.headers.get('Authorization')
        if not token:
            raise AuthenticationFailed('No token provided')

        # Custom logic to validate the token
        user = self.get_user_from_token(token)
        if user is None:
            raise AuthenticationFailed('Invalid token')

        return (user, token)
```

---

**18. What is the purpose of using `@action` in Django REST Framework's `ViewSet`?**

**Answer**:
The `@action` decorator is used to add custom actions to a `ViewSet`. These actions can correspond to custom endpoints that do not necessarily fit into the standard `list()`, `create()`, `retrieve()`, `update()`, or `destroy()` actions. For example, you can create a custom action like `mark_as_featured()`.

```python
from rest_framework.decorators import action

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer

    @action(detail=True, methods=['post'])
    def mark_as_featured(self, request, pk=None):
        product = self.get_object()
        product.is_featured = True
        product.save()
        return Response({'status': 'Product marked as featured'})
```

---

**19. What is the `Throttle` class used for in Django REST Framework? Provide an example.**

**Answer**:
The `Throttle` class is used to control the rate of requests that clients can make to your API. It helps prevent abuse or overuse of resources. DRF includes several throttling classes, such as `UserRateThrottle` and `AnonRateThrottle`.

Example of configuring throttle in `settings.py`:

```python
REST_FRAMEWORK = {
    'DEFAULT_THROTTLE_CLASSES': [
        'rest_framework.throttling.UserRateThrottle',
        'rest_framework.throttling.AnonRateThrottle',
    ],
    'DEFAULT_THROTTLE_RATES': {
        'user': '100/day',
        'anon': '10/day',
    }
}
```

---

**20. What is the role of `cache_page` in Django REST Framework?**

**Answer**:
The `cache_page` decorator is used to cache the response of a view for a specified amount of time. This can significantly improve performance for views that are expensive to generate (e.g., database queries or third-party API calls). The cached response is served for subsequent requests, reducing the load on the server.

Example:

```python
from django.views.decorators.cache import cache_page
from django.utils.decorators import method_decorator

@method_decorator(cache_page(60*15), name='dispatch')
class ProductListView(ListAPIView):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
```

---

## **Part 4: Practical Exercise**

---

**21. Create a Django REST Framework API for managing a blog with the following features:**

* **Models**: `Post` (fields: title, content, author, created_at, updated_at) and `Comment` (fields: post, content, author, created_at).
* **Endpoints**:

  * List all posts and create a new post (authenticated users only).
  * List comments for a post and create a new comment (authenticated users only).
* **Permissions**: Only authenticated users can create posts and comments. Only the author of a post can edit or delete it.

**Steps**:

1. Define the `Post` and `Comment` models.
2. Create serializers for


the models.
3. Implement views using `ModelViewSet` for posts and comments.
4. Add permissions to ensure only authenticated users can perform certain actions.
5. Configure routing using DRF’s `DefaultRouter`.
6. Test the API using Postman or cURL.

**Answer**:
This will be a hands-on exercise where learners create models, serializers, views, and apply permissions. The code should follow the standard patterns of DRF and include necessary steps to protect views based on authentication and ownership.

---

## **Conclusion**

The **Post-Course Assessment** evaluates whether learners have acquired the knowledge and skills to build robust APIs with Django REST Framework. It also identifies areas for improvement and reinforces key concepts covered in the course.
