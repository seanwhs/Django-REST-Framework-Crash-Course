# **Day 5: Lesson Plan - API Rate Limiting, Caching, and Versioning**

## **Session Duration**: 2 Hours

* **Time**: 10:00 AM - 12:00 PM (Adjust as needed based on your schedule)
* **Target Audience**: Intermediate learners with basic Django REST Framework experience.

---

## **Learning Objectives**

By the end of the session, learners should be able to:

1. **API Rate Limiting**:

   * Understand the need for rate limiting in production APIs.
   * Implement `UserRateThrottle` and `AnonRateThrottle` in DRF.
   * Test rate limiting using tools like Postman or `curl`.

2. **Caching**:

   * Understand caching strategies and their benefits in API performance.
   * Implement view-level caching using Django's `cache_page` decorator.

3. **API Versioning**:

   * Learn why versioning is important for maintaining backward compatibility.
   * Implement URL-based and header-based versioning in DRF.

---

## **Materials Needed**

* A Django REST Framework project (preferably the Product API from previous lessons).
* Laptop/Computer with Django and DRF installed.
* Postman or another HTTP client for testing API calls.
* Code editor (e.g., VS Code, PyCharm).

---

## **Pre-requisites**

* Learners should have completed Days 1–4 and be familiar with basic DRF concepts (Serializers, ViewSets, Routing, and Authentication).

---

## **Session Breakdown**

### **Introduction to the Topic (00:00 - 00:10)**

#### **Objective**:

Set the stage for the day's lesson and explain the importance of the concepts covered (Rate Limiting, Caching, and Versioning).

#### **What to Cover**:

* Explain why **API rate limiting**, **caching**, and **versioning** are essential for building production-ready APIs.
* Provide an overview of how these techniques help improve API performance, scalability, and maintainability.

#### **Discussion Questions**:

* Why is rate limiting important for public APIs?
* How does caching improve API performance?
* Why is it important to version an API over time?

---

### **Module 1: API Rate Limiting (00:10 - 00:40)**

#### **Objective**:

Introduce the concept of rate limiting and demonstrate how to implement it in DRF.

#### **What to Cover**:

* **Rate Limiting Concept**: Explain that rate limiting helps prevent abuse, ensures fair usage, and protects the server from being overwhelmed by too many requests.
* **Throttling Classes in DRF**: Introduce `UserRateThrottle`, `AnonRateThrottle`, and `ScopedRateThrottle`.
* **Configuration in DRF**: Show how to configure throttling in `settings.py`.

#### **Demo**:

* Configure `UserRateThrottle` and `AnonRateThrottle` in `settings.py`:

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
* Show how the `HTTP 429 Too Many Requests` error is returned when the rate limit is exceeded.
* **Test the rate limiting** by sending multiple requests to the API using Postman.

#### **Hands-On Exercise** (00:30 - 00:40):

* Ask learners to implement rate limiting on their own project or the example product API.
* Let them test it by sending more than 10 requests (for `AnonRateThrottle`).

---

### **Module 2: Caching (00:40 - 01:10)**

#### **Objective**:

Introduce caching and show how it can improve the performance of DRF APIs.

#### **What to Cover**:

* **Caching Concept**: Explain that caching stores the result of expensive operations (like database queries) and serves the same result for subsequent requests, improving performance.
* **Types of Caching**: Discuss in-memory caching, file-based caching, and view-level caching.
* **Using `cache_page`**: Show how to cache the response of a view for a set period of time.

#### **Demo**:

* Apply `cache_page` decorator to a view in `views.py`:

  ```python
  from django.views.decorators.cache import cache_page
  from django.utils.decorators import method_decorator

  @method_decorator(cache_page(60*15), name='dispatch')  # Cache for 15 minutes
  class ProductListView(ListAPIView):
      queryset = Product.objects.all()
      serializer_class = ProductSerializer
  ```
* **Test the caching** by making multiple requests and observing the response times.

  * Modify the database and observe the effect of caching on serving old data until the cache expires.

#### **Hands-On Exercise** (01:00 - 01:10):

* Let learners implement caching for one of their API views and test how it reduces response times.
* Encourage them to update the database and see how the cached responses behave.

---

### **Module 3: API Versioning (01:10 - 01:40)**

#### **Objective**:

Explain the importance of API versioning and show how to implement versioning in DRF.

#### **What to Cover**:

* **Why Versioning**: Discuss how versioning helps ensure that changes to the API do not break existing clients and that new features can be introduced safely.
* **Versioning Strategies**: Explain URL-based and header-based versioning strategies.
* **Implementing Versioning in DRF**: Show how to create multiple versions of an API and how to configure versioning in `urls.py` and `settings.py`.

#### **Demo**:

1. **URL-based Versioning**: Create two versions of an endpoint (`v1` and `v2`).

   * In `urls.py`:

     ```python
     urlpatterns = [
         path('v1/products/', ProductListViewV1.as_view(), name='product-list-v1'),
         path('v2/products/', ProductListViewV2.as_view(), name='product-list-v2'),
     ]
     ```
   * In `views.py`, create two views: `ProductListViewV1` and `ProductListViewV2` with different serializers (e.g., one with `name` and `description`, another with `name`, `description`, and `price`).

2. **Header-based Versioning** (Optional):

   * Modify `settings.py` to use `HeaderVersioning`.

     ```python
     REST_FRAMEWORK = {
         'DEFAULT_VERSIONING_CLASS': 'rest_framework.versioning.HeaderVersioning'
     }
     ```
   * Show how the API can be accessed via the `X-API-Version` header.

#### **Hands-On Exercise** (01:30 - 01:40):

* Let learners implement URL-based versioning on their API.
* Test both versions of the API to ensure backward compatibility.

---

### **Conclusion & Q&A (01:40 - 02:00)**

#### **Objective**:

Summarize the session, answer any remaining questions, and provide additional resources.

#### **What to Cover**:

* Summarize the key points:

  * **Rate Limiting**: Controls the number of requests to prevent abuse.
  * **Caching**: Improves performance by reducing the load on the database.
  * **Versioning**: Ensures that breaking changes do not disrupt existing clients.
* Provide additional resources for learners to explore these topics further (e.g., DRF documentation on [Rate Limiting](https://www.django-rest-framework.org/api-guide/throttling/), [Caching](https://www.django-rest-framework.org/api-guide/serializers/), [Versioning](https://www.django-rest-framework.org/api-guide/versioning/)).

#### **Q&A** (01:50 - 02:00):

* Open the floor for questions from the learners.
* Answer any questions about rate limiting, caching, or versioning that learners may have.

---

## **Trainer Tips**

* **Encourage Active Participation**: Ask learners to share their experiences with rate limiting, caching, and versioning.
* **Walk Around**: As learners implement the features, walk around the class to provide support.
* **Focus on Real-World Scenarios**: Use real-world examples, such as popular public APIs (e.g., GitHub API, Twitter API), to explain the importance of these features.
* **Clarify Key Concepts**: Ensure learners understand the purpose behind each technique. For example, rate limiting is not just for controlling usage but also for preventing abuse and DDoS attacks.

---

## **Additional Notes**

* You can adjust the duration of each module depending on how much time learners need for hands-on practice.
* The **lab** session can be extended into the remaining time if more practice is required.

---

This **Lesson Plan** provides a clear structure for the session, ensuring that all topics are covered in depth and that learners get practical, hands-on experience with key concepts. 