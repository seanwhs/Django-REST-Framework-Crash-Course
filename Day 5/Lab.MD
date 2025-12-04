# **Day 5 Lab: API Rate Limiting, Caching, and Versioning**

## **Objective**

By the end of this lab, you will:

* Implement **rate limiting** to control the number of requests users can make to your API.
* Use **caching** to speed up response times and reduce server load.
* Implement **API versioning** to manage different versions of your API and ensure backward compatibility.

## **Lab Overview**

In this lab, you will work through a series of practical exercises based on the **Product API** project that you've built in previous days. You will:

1. Set up **rate limiting** to limit the number of requests.
2. Apply **caching** to reduce response time.
3. Set up **versioning** to support multiple versions of the API.

---

## **Pre-requisites**

Before starting this lab, ensure you have:

* A working **Django REST Framework** project (preferably the Product API project from previous lessons).
* Installed the necessary Django and DRF packages:

  ```bash
  pip install django djangorestframework
  ```

---

## **Exercise 1: Implement API Rate Limiting**

### **Objective**:

Apply rate limiting to your API to control the number of requests users can make in a specific time period.

### **Steps**:

1. Open the `settings.py` file of your Django project.

2. Add the following throttling classes to the `REST_FRAMEWORK` configuration:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_THROTTLE_CLASSES': [
           'rest_framework.throttling.UserRateThrottle',  # User-based rate limiting
           'rest_framework.throttling.AnonRateThrottle',  # Anonymous user rate limiting
       ],
       'DEFAULT_THROTTLE_RATES': {
           'user': '100/day',  # Users can make 100 requests per day
           'anon': '10/day',   # Anonymous users can make 10 requests per day
       }
   }
   ```

3. **Test the rate limiting**:

   * Using Postman or `curl`, make more than 10 requests to an endpoint (if using the `AnonRateThrottle`).
   * You should see an `HTTP 429 Too Many Requests` error once the limit is exceeded.

4. **Bonus**: Try using `ScopedRateThrottle` for more granular control over rate limits (e.g., based on different API endpoints).

---

## **Exercise 2: Apply Caching to API Views**

### **Objective**:

Improve API response time by caching the results of expensive database queries or views.

### **Steps**:

1. Open your `views.py` file and import the caching decorator:

   ```python
   from django.views.decorators.cache import cache_page
   from django.utils.decorators import method_decorator
   ```

2. Choose a view you want to cache (for example, the `ProductListView`). Apply the `cache_page` decorator:

   ```python
   @method_decorator(cache_page(60*15), name='dispatch')  # Cache for 15 minutes
   class ProductListView(ListAPIView):
       queryset = Product.objects.all()
       serializer_class = ProductSerializer
   ```

3. **Test the caching**:

   * Make a request to the `ProductListView` endpoint.
   * After the first request, subsequent requests within 15 minutes should return faster (cached response).

4. **Clear the cache**:

   * Modify the data in your database (e.g., add or update a product).
   * Send a request again to see that the cached data will still be served until the cache expires.

---

## **Exercise 3: Implement API Versioning**

### **Objective**:

Ensure backward compatibility and allow your API to evolve without breaking existing clients by implementing versioning.

### **Steps**:

1. **URL-based Versioning**:

   * In your `urls.py` file, create two versions of the product API endpoints:

   ```python
   urlpatterns = [
       path('v1/products/', ProductListViewV1.as_view(), name='product-list-v1'),
       path('v2/products/', ProductListViewV2.as_view(), name='product-list-v2'),
   ]
   ```

2. **Create the V2 View**:

   * Duplicate the `ProductListView` and update the `ProductListViewV2` to reflect new fields or changes (e.g., add a `price` field):

   ```python
   class ProductListViewV2(ListAPIView):
       queryset = Product.objects.all()
       serializer_class = ProductSerializerV2  # Create a new serializer with the new field
   ```

3. **Test URL-based Versioning**:

   * Make requests to the endpoints `/v1/products/` and `/v2/products/` to verify that both versions return the correct data.

4. **Header-based Versioning** (Optional):

   * Alternatively, configure **header-based versioning** in your `settings.py`:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.HeaderVersioning'
   }
   ```

   * Now, API clients can specify the version using the `X-API-Version` header:

   ```
   X-API-Version: 1
   ```

5. **Test Header-based Versioning**:

   * Make requests to `/products/` with different headers (`X-API-Version: 1` or `X-API-Version: 2`).

---

## **Exercise 4: Bonus Challenge - Scoped Rate Limiting**

### **Objective**:

Use **Scoped Rate Limiting** to apply different rate limits for different API endpoints or views.

### **Steps**:

1. **Configure Scoped Rate Limiting**:

   * In your `settings.py`, add `ScopedRateThrottle` for different views:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_THROTTLE_CLASSES': [
           'rest_framework.throttling.ScopedRateThrottle',  # Apply rate limits to different views
       ],
       'DEFAULT_THROTTLE_RATES': {
           'view1': '5/minute',
           'view2': '10/day',
       }
   }
   ```

2. **Assign Scopes to Views**:

   * In your views, assign scopes to different API views:

   ```python
   class ProductListView(ListAPIView):
       throttle_scope = 'view1'
       queryset = Product.objects.all()
       serializer_class = ProductSerializer

   class ProductDetailView(RetrieveAPIView):
       throttle_scope = 'view2'
       queryset = Product.objects.all()
       serializer_class = ProductSerializer
   ```

3. **Test Scoped Rate Limiting**:

   * Make requests to the `ProductListView` and `ProductDetailView` to observe how different rate limits apply to different views.

---

## **Submission & Review**

1. Once you’ve completed the exercises, ensure that:

   * The **rate limiting** works as expected for both authenticated and unauthenticated users.
   * The **caching** reduces response times after the first request.
   * The **versioning** correctly serves different versions of your API.
2. **Bonus**: If time allows, experiment with other types of caching or versioning strategies, or configure **header-based versioning**.

---

## **Lab Submission Checklist**

* [ ] Implemented **Rate Limiting** for users and anonymous users.
* [ ] Applied **caching** to the product list view using the `cache_page` decorator.
* [ ] Created multiple versions of the product API (URL-based versioning).
* [ ] (Optional) Experimented with **Scoped Rate Limiting** for different views.
* [ ] Tested all features and verified expected behavior.

---

## **Conclusion**

Congratulations on completing the lab! By now, you should have a solid understanding of **rate limiting**, **caching**, and **API versioning** in Django REST Framework. These are key techniques for building production-ready, efficient, and scalable APIs.

---

This **lab** allows learners to apply their knowledge in practical scenarios, giving them hands-on experience with the techniques discussed in the session. 