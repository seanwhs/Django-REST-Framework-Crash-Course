# **Day 2: Authentication, Permissions, Filtering, and Pagination**

## **Objective**

By the end of Day 2, you will:

* Implement token-based authentication in DRF.
* Understand and apply various permissions (e.g., IsAuthenticated).
* Add filtering and search functionality to API views.
* Implement pagination to handle large datasets effectively.

---

## **Key Concepts Covered Today**

1. **Authentication**: Secure your APIs by verifying the identity of users using token-based authentication (JWT or DRF’s default Token Authentication).
2. **Permissions**: Control who can access your API endpoints by applying different permission classes.
3. **Filtering and Searching**: Filter and search data from large datasets using query parameters.
4. **Pagination**: Break large datasets into smaller, manageable chunks to improve performance and usability.

---

## **Agenda for Day 2**

* **Introduction to Authentication in DRF** (30 minutes)

  * Overview of authentication methods.
  * Setting up token-based authentication.
  * Hands-on: Implementing authentication for the Product API.

* **Permissions in DRF** (30 minutes)

  * Overview of DRF’s permission classes.
  * Hands-on: Implementing permissions to restrict access to authenticated users only.

* **Filtering and Searching in DRF** (30 minutes)

  * Introduction to filtering with `django-filter`.
  * Adding search functionality using query parameters.
  * Hands-on: Implementing filtering and search on the Product API.

* **Pagination in DRF** (30 minutes)

  * Overview of pagination strategies.
  * Configuring pagination to manage large datasets.
  * Hands-on: Implementing pagination for the Product API.

* **Lab: Apply Authentication, Permissions, Filtering, and Pagination** (40 minutes)

  * Combine all the concepts from today’s lesson.
  * Build an enhanced Product API that supports authentication, permissions, filtering, search, and pagination.

---

## **Requirements for Day 2**

* **Prerequisite Knowledge**: You should have completed Day 1, where you set up Django, created models, and exposed data through a basic API.
* **Dependencies**: Install the following packages:

  * `djangorestframework`
  * `django-filter`
  * `djangorestframework-simplejwt` (for JWT token authentication)

  You can install them using pip:

  ```bash
  pip install djangorestframework django-filter djangorestframework-simplejwt
  ```

---

## **Steps for Day 2**

### **Step 1: Authentication**

1. **Set up Token Authentication**:

   * Install the required package for token authentication (`djangorestframework-simplejwt`).
   * Update `settings.py` to configure DRF’s authentication system.

2. **Create Authentication View**:

   * Create a view that issues JWT tokens upon successful user login.
   * Learn how to include JWT in request headers for secure API access.

### **Step 2: Permissions**

1. **Apply Permissions**:

   * Learn how to use built-in permissions like `IsAuthenticated` to ensure only authorized users can access certain endpoints.
   * Implement custom permissions for more granular control over access (e.g., restricting access to the user who created the product).

2. **Hands-on Exercise**:

   * Secure the `ProductList` API to restrict access to authenticated users only.

### **Step 3: Filtering and Searching**

1. **Configure Filtering**:

   * Learn how to use `django-filter` to add filtering functionality to your API endpoints.
   * Add filter fields to allow filtering by `price`, `quantity`, and other fields in your `Product` model.

2. **Add Search Capability**:

   * Learn how to implement search functionality by defining which fields should be searchable.

3. **Hands-on Exercise**:

   * Add filtering and searching functionality to your `ProductList` API.

### **Step 4: Pagination**

1. **Set Up Pagination**:

   * Learn how to use pagination to split large result sets into smaller, more manageable pages.
   * Configure global pagination settings in DRF and apply them to your API.

2. **Hands-on Exercise**:

   * Implement pagination for the `ProductList` API to display a limited number of products per page.

---

## **Lab Exercise for Day 2**

In today’s lab, you’ll implement all the concepts you’ve learned into your own **Product API**. You’ll:

1. Secure your API with **token authentication**.
2. Restrict access using **permissions** so only authenticated users can access the API.
3. Add **filtering and search** functionality to allow users to filter products by price and search by name.
4. Implement **pagination** to handle large datasets, showing only 10 products per page.

---

## **Quiz for Day 2**

After completing the lab, you will take a short quiz to assess your understanding of:

1. **Token Authentication**: How to set up and use authentication in DRF.
2. **Permissions**: How to restrict access to API views.
3. **Filtering**: How to add query-based filtering to your APIs.
4. **Pagination**: How to paginate large datasets in DRF.

---

## **Resources**

* **DRF Documentation on Authentication**:
  [DRF Authentication Docs](https://www.django-rest-framework.org/api-guide/authentication/)

* **DRF Documentation on Permissions**:
  [DRF Permissions Docs](https://www.django-rest-framework.org/api-guide/permissions/)

* **DRF Documentation on Filtering**:
  [DRF Filtering Docs](https://www.django-rest-framework.org/api-guide/filtering/)

* **DRF Documentation on Pagination**:
  [DRF Pagination Docs](https://www.django-rest-framework.org/api-guide/pagination/)

---

## **Wrap-Up**

By the end of this session, you will have a better understanding of how to secure your APIs, manage user access with permissions, and handle large datasets using filtering and pagination. These skills are fundamental when building production-grade APIs.

