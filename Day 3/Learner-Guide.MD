# **Learner Guide: Day 3 - Viewsets, Routers, and Testing DRF APIs**

## **Course Overview**

In this session, we will focus on simplifying our Django Rest Framework (DRF) code by using **viewsets** and **routers**. We’ll also learn how to write and run **tests** for DRF APIs to ensure the reliability and functionality of our endpoints.

### **Objectives for Today**

By the end of this day, you will:

1. Convert traditional API views to **viewsets**, which provide a more streamlined way of handling CRUD operations.
2. Learn how **routers** automatically map viewsets to URLs, eliminating the need for manual URL configuration.
3. Understand how to write **unit tests** and **integration tests** for DRF APIs, ensuring that your endpoints work as expected.

---

## **Agenda**

| **Time**  | **Topic**                                     | **Duration** |
| --------- | --------------------------------------------- | ------------ |
| **00:00** | **Introduction to Day 3**                     | 10 minutes   |
| **00:10** | **Viewsets in DRF**                           | 40 minutes   |
| **00:50** | **Routers in DRF**                            | 40 minutes   |
| **01:30** | **Testing DRF APIs**                          | 50 minutes   |
| **02:20** | **Lab: Apply Viewsets, Routers, and Testing** | 40 minutes   |
| **02:50** | **Quiz & Review**                             | 20 minutes   |
| **03:10** | **Wrap-Up & Preview of Day 4**                | 10 minutes   |

---

## **Key Concepts**

### **1. Viewsets**

* **What is a Viewset?**

  * A **viewset** in DRF is a class that allows us to define a set of views (like list, create, retrieve, update, and delete) for our models with minimal code.
  * By using **viewsets**, we can avoid writing the same logic multiple times for each endpoint.
* **Benefits of Viewsets**:

  * **Less code**: Viewsets automatically provide the standard CRUD actions.
  * **Consistency**: Ensures a uniform interface for interacting with different models.
* **Types of Viewsets**:

  * `ModelViewSet`: Provides CRUD operations for model data.
  * `ReadOnlyModelViewSet`: Only provides read operations (i.e., list and retrieve).

### **2. Routers**

* **What is a Router?**

  * A **router** is a DRF tool that automatically handles URL routing for viewsets, eliminating the need to manually map each view to a URL.

* **Types of Routers**:

  * **DefaultRouter**: Automatically generates routes for CRUD operations like `list`, `create`, `retrieve`, `update`, and `destroy`.
  * **SimpleRouter**: Same as `DefaultRouter` but without the `api-root` route.

* **Benefits of Routers**:

  * **Automatic URL generation**: Reduces manual URL setup.
  * **Cleaner code**: Makes it easier to manage and scale your API.

### **3. Testing DRF APIs**

* **Why Test APIs?**

  * **Ensure correctness**: Tests verify that the API behaves as expected, especially after making changes to the codebase.
  * **Prevent regressions**: Tests help catch errors that could break existing functionality.

* **Testing Tools in DRF**:

  * **APIClient**: A custom test client to simulate requests to your API.
  * **TestCase**: A Django class to write unit and integration tests for your API views and models.

* **Types of Tests**:

  * **Unit Tests**: Test individual views, serializers, or models.
  * **Integration Tests**: Test the entire flow of requests and responses through the API.

---

## **Lab Tasks Overview**

### **Task 1: Convert Product API to Use Viewsets**

* Convert your existing **Product API views** into a **viewset** using `ModelViewSet`.
* This will provide automatic CRUD functionality for products (list, create, retrieve, update, and delete).

**Key Action Steps**:

1. Create a `ProductViewSet` class.
2. Remove the old individual views (`ProductList` and `ProductDetail`).
3. Test the API endpoints after converting to viewsets.

### **Task 2: Set Up Routers to Automatically Handle URLs**

* Use **routers** to automatically generate URLs for your `ProductViewSet`.
* With the router in place, you will no longer need to manually configure URLs for the `list`, `create`, `retrieve`, `update`, and `destroy` actions.

**Key Action Steps**:

1. Set up a **DefaultRouter** to register your `ProductViewSet`.
2. Ensure the correct routing of your product-related endpoints (`/api/products/` for list and creation, `/api/products/{id}/` for retrieving, updating, and deleting).

### **Task 3: Write Unit Tests for the Product API**

* Write **unit tests** for the **Product API** to verify that the CRUD operations work correctly.
* Test scenarios like listing products, creating a new product, retrieving an individual product, updating a product, and deleting a product.

**Key Action Steps**:

1. Create test cases using Django’s `TestCase` class.
2. Use the `APIClient` to simulate requests to your API.
3. Run the tests to verify that everything works as expected.

### **Task 4: Write Authentication Tests (Optional)**

* If your project requires **authentication** (e.g., token-based), write additional tests to ensure that authentication works correctly.
* Test that unauthenticated users cannot access protected endpoints.

**Key Action Steps**:

1. Add authentication to the API (if not already done).
2. Write tests to check that requests without valid authentication fail (return `401 Unauthorized`).
3. Write tests to ensure that authenticated users can access protected endpoints.

---

## **Testing Your Work**

After completing each task, use the following methods to test your implementation:

1. **Run your API endpoints** in a browser or using a tool like **Postman** to check that the API behaves as expected.
2. **Run your tests**:

   * Use the command `python manage.py test` to run all your unit and integration tests.
   * Check that the tests pass and verify that your API behaves correctly.

---

## **Resources**

* **DRF Documentation**: [https://www.django-rest-framework.org/](https://www.django-rest-framework.org/)
* **Django Documentation**: [https://docs.djangoproject.com/en/stable/](https://docs.djangoproject.com/en/stable/)
* **Unit Testing with Django**: [https://docs.djangoproject.com/en/stable/topics/testing/](https://docs.djangoproject.com/en/stable/topics/testing/)

---

## **Wrap-Up**

### **Key Takeaways**

* **Viewsets** simplify CRUD operations in DRF, reducing boilerplate code.
* **Routers** automatically generate URLs for your viewsets, making your code cleaner.
* **Testing** is an essential part of DRF development, ensuring that your APIs are reliable and functional.

### **Next Steps**

* In **Day 4**, we will explore **Deployment**, **Authentication Best Practices**, and **API Versioning**.

