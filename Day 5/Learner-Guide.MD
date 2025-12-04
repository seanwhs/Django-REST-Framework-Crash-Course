# **Day 5: Learner Guide - API Rate Limiting, Caching, and Versioning**

## **Overview**

Welcome to Day 5! Today, you will learn how to optimize and manage your Django REST Framework (DRF) APIs for real-world applications by focusing on:

1. **API Rate Limiting**: Prevent overuse or abuse of your API by limiting the number of requests a client can make.
2. **Caching**: Improve performance by storing the results of expensive API calls.
3. **API Versioning**: Manage changes in your API without breaking existing clients.

By the end of this session, you will be able to implement these features effectively in your DRF projects.

---

## **Learning Objectives**

By the end of today, you should be able to:

* Explain the importance of rate limiting, caching, and API versioning.
* Implement rate limiting strategies (user-based, IP-based, global).
* Apply caching mechanisms to views or parts of API responses.
* Implement URL-based and header-based API versioning.

---

## **Prerequisites**

* Familiarity with Django and DRF basics (serializers, viewsets, routing, authentication).
* Completed exercises from Day 1–4 (Product API project).

---

## **Module 1: API Rate Limiting**

### **Concept**

Rate limiting controls how many requests a client can make to your API over a specific time period.

* Protects API from abuse.
* Ensures fair distribution of server resources.
* Prevents DDoS attacks.

---

### **DRF Rate Limiting Tools**

* **UserRateThrottle**: Limit requests per authenticated user.
* **AnonRateThrottle**: Limit requests per unauthenticated user (anonymous).
* **ScopedRateThrottle**: Limit requests based on specific API scopes.

---

### **Hands-On: Implement Rate Limiting**

1. Open `settings.py` in your project.
2. Add the following settings:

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
3. Test your API:

   * Try making more requests than allowed to see the throttling in action.
   * Observe the `HTTP 429 Too Many Requests` response when the limit is exceeded.

---

## **Module 2: Caching**

### **Concept**

Caching stores results of expensive operations to serve repeated requests faster.

* Reduces server load and database queries.
* Improves API response time.

---

### **Types of Caching**

* **In-memory** (e.g., Redis, Memcached)
* **File-based**
* **Database caching**
* **View caching** (Django decorator `cache_page`)

---

### **Hands-On: Implement Caching**

1. Open `views.py`.
2. Import the caching decorator:

   ```python
   from django.views.decorators.cache import cache_page
   from django.utils.decorators import method_decorator
   ```
3. Cache an API view (e.g., Product List):

   ```python
   @method_decorator(cache_page(60*15), name='dispatch')  # Cache for 15 minutes
   class ProductListView(ListAPIView):
       queryset = Product.objects.all()
       serializer_class = ProductSerializer
   ```
4. Test your API:

   * Make multiple requests and observe faster response times.
   * Update the database and note that cached responses may still return old data until cache expires.

---

## **Module 3: API Versioning**

### **Concept**

API versioning allows you to evolve your API without breaking existing clients.

**Benefits:**

* Maintain backward compatibility.
* Introduce new features safely.
* Allow clients to choose which version to use.

---

### **Versioning Strategies**

| Strategy      | Example                               | Notes                                            |
| ------------- | ------------------------------------- | ------------------------------------------------ |
| URL-based     | `/api/v1/products/`                   | Simple and intuitive; works well for most cases. |
| Header-based  | `X-API-Version: 1`                    | Cleaner URLs; version info is in HTTP headers.   |
| Accept Header | `Accept: application/json; version=1` | Flexible but requires client support.            |

---

### **Hands-On: Implement API Versioning**

**URL-based Versioning Example**:

1. Update `urls.py`:

   ```python
   urlpatterns = [
       path('v1/products/', ProductListView.as_view(), name='product-list-v1'),
       path('v2/products/', ProductListViewV2.as_view(), name='product-list-v2'),
   ]
   ```
2. Test both endpoints:

   * `/v1/products/` → old version
   * `/v2/products/` → new version

**Header-based Versioning Example**:

1. Add versioning to `settings.py`:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.HeaderVersioning'
   }
   ```
2. Specify header in requests:

   ```
   X-API-Version: 1
   ```

---

## **Exercises**

1. **Rate Limiting**:

   * Implement user-based and IP-based throttling on your Product API.
   * Test limits by sending multiple requests.

2. **Caching**:

   * Cache the product list API for 10 minutes.
   * Test that repeated requests return faster responses.

3. **Versioning**:

   * Create a second version of your Product API.
   * Add a new field in the serializer for the new version.
   * Test both versions to ensure backward compatibility.

---

## **Quiz Topics**

* Differences between `UserRateThrottle` and `AnonRateThrottle`.
* Caching types and how `cache_page` works.
* URL-based vs header-based versioning.
* Implementing and testing API versioning in DRF.

---

## **Tips for Success**

* Always test your changes in a development environment before deploying.
* Monitor throttling behavior using tools like Postman or curl.
* Keep caching expiration times reasonable to avoid serving stale data.
* Version your APIs thoughtfully; maintain documentation for each version.

---

This guide equips learners with both **conceptual knowledge** and **hands-on exercises** for rate limiting, caching, and versioning in DRF, making it a practical resource for Day 5.

