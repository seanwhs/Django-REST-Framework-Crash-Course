## **Day 5 Quiz: API Rate Limiting, Caching, and Versioning**

### **Part 1: Multiple Choice Questions**

---

**1. What is the primary purpose of API rate limiting?**
a) To make sure that the API can handle a large number of users simultaneously
b) To prevent clients from overusing the API by limiting the number of requests per time period
c) To improve the performance of database queries
d) To version the API and maintain backward compatibility

**Answer**: b) To prevent clients from overusing the API by limiting the number of requests per time period

---

**2. Which of the following is NOT a throttling class in Django REST Framework (DRF)?**
a) `UserRateThrottle`
b) `AnonRateThrottle`
c) `IPRateThrottle`
d) `ScopedRateThrottle`

**Answer**: c) `IPRateThrottle`
(Note: There is no `IPRateThrottle` class by default in DRF.)

---

**3. In Django REST Framework, which of the following decorators is used to cache the output of a view?**
a) `cache_control`
b) `cache_page`
c) `cache_method`
d) `cache_data`

**Answer**: b) `cache_page`

---

**4. What happens when the rate limit is exceeded in a DRF API that has rate limiting enabled?**
a) The request is ignored
b) The API returns a `HTTP 429 Too Many Requests` response
c) The API returns a `HTTP 500 Internal Server Error` response
d) The API continues to process the requests as usual

**Answer**: b) The API returns a `HTTP 429 Too Many Requests` response

---

**5. Which of the following is a benefit of API versioning?**
a) It ensures that only one version of the API is available to all users.
b) It allows for the introduction of new features or changes without breaking existing client applications.
c) It reduces the time taken to process requests.
d) It automatically scales the API as traffic increases.

**Answer**: b) It allows for the introduction of new features or changes without breaking existing client applications.

---

### **Part 2: True/False Questions**

---

**6. API rate limiting is only useful for public APIs and does not need to be applied to internal APIs.**

**Answer**: False
(While rate limiting is crucial for public APIs, internal APIs can also benefit from rate limiting to prevent abuse or overuse of resources.)

---

**7. Caching improves API performance by reducing the load on the database and decreasing response times.**

**Answer**: True

---

**8. API versioning can only be done using URL-based versioning in Django REST Framework.**

**Answer**: False
(DRF supports multiple versioning strategies, including URL-based, header-based, and accept-header-based versioning.)

---

**9. Throttling in DRF can be set globally or for individual views.**

**Answer**: True
(Django REST Framework allows you to define global throttling settings or customize throttling for specific views.)

---

**10. Caching an API view ensures that every request, regardless of changes in the underlying data, will return the same cached response until the cache expires.**

**Answer**: True

---

### **Part 3: Short Answer Questions**

---

**11. Explain the difference between `UserRateThrottle` and `AnonRateThrottle`.**

**Answer**:

* `UserRateThrottle`: This limits the number of requests a **authenticated user** can make in a specified time period. It tracks requests based on the authenticated user.
* `AnonRateThrottle`: This limits the number of requests made by **unauthenticated users** (i.e., users who are not logged in). It tracks requests based on the user's IP address or an anonymous session.

---

**12. Why is caching important in API development?**

**Answer**:
Caching is important because it speeds up API responses by storing the results of expensive or repetitive operations. It reduces the load on the database and minimizes unnecessary computational work. Cached responses can be served quickly for frequently requested data, improving overall performance and reducing latency.

---

**13. Describe how URL-based versioning works in Django REST Framework.**

**Answer**:
URL-based versioning involves including the version number directly in the API endpoint’s URL path (e.g., `/api/v1/products/` for version 1 of the product API, and `/api/v2/products/` for version 2). This allows clients to specify which version of the API they want to access simply by changing the URL. This versioning strategy is easy to implement and understand, making it widely used.

---

**14. What is the role of the `cache_page` decorator in Django, and how does it improve performance?**

**Answer**:
The `cache_page` decorator in Django is used to cache the entire response of a view for a specified amount of time (e.g., 15 minutes). By doing so, it prevents the server from reprocessing the same request multiple times and serves the cached response for subsequent requests, thus reducing database queries and improving response times. It is particularly useful for views that return static or rarely changing data.

---

**15. How can versioning help prevent breaking changes in your API?**

**Answer**:
Versioning helps maintain backward compatibility by allowing different versions of an API to coexist. When new features or breaking changes are introduced, they can be added in a new version of the API (e.g., `/api/v2/products/`), while older clients continue using the existing version (e.g., `/api/v1/products/`). This ensures that clients using older versions are not affected by changes in the API and can continue working without interruption.

---

### **Part 4: Practical Coding Question**

---

**16. Implement a simple API versioning strategy for the `Product` model in Django REST Framework.**

**Instructions**:

* Create two versions of the `ProductListView`:

  * Version 1 (`ProductListViewV1`): Returns basic information about products (e.g., `name`, `description`).
  * Version 2 (`ProductListViewV2`): Returns additional fields (e.g., `name`, `description`, `price`).

**Code Sample**:

1. **`urls.py`**:

   ```python
   urlpatterns = [
       path('v1/products/', ProductListViewV1.as_view(), name='product-list-v1'),
       path('v2/products/', ProductListViewV2.as_view(), name='product-list-v2'),
   ]
   ```

2. **`views.py`**:

   ```python
   # Version 1 of Product List
   class ProductListViewV1(ListAPIView):
       queryset = Product.objects.all()
       serializer_class = ProductSerializerV1  # Basic serializer with name and description

   # Version 2 of Product List
   class ProductListViewV2(ListAPIView):
       queryset = Product.objects.all()
       serializer_class = ProductSerializerV2  # Enhanced serializer with name, description, and price
   ```

3. **`serializers.py`**:

   ```python
   # Version 1 Serializer
   class ProductSerializerV1(serializers.ModelSerializer):
       class Meta:
           model = Product
           fields = ['name', 'description']

   # Version 2 Serializer
   class ProductSerializerV2(serializers.ModelSerializer):
       class Meta:
           model = Product
           fields = ['name', 'description', 'price']
   ```

---

## **Conclusion**

The quiz is designed to test learners on their understanding of **API rate limiting**, **caching**, and **versioning**. It includes multiple-choice, true/false, short-answer, and practical coding questions to assess both theoretical knowledge and practical implementation skills.

After learners complete the quiz, go over the answers and clarify any misunderstandings.

