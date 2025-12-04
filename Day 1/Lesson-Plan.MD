### **Day 1 Lesson Plan: Introduction to Django and DRF**

---

#### **Objective:**

By the end of Day 1, learners will be able to:

* Set up a Django project and configure Django Rest Framework (DRF).
* Create a simple model and API endpoint using Django and DRF.
* Understand how serializers, views, and URLs interact to expose data as an API.

---

#### **Total Duration**: **3 Hours**

---

### **1. Introduction & Icebreaker** (10 minutes)

* **Goal**: Welcome learners, introduce the course structure, and set expectations for Day 1.
* **Activities**:

  * **Instructor Introduction**: Briefly introduce yourself and your experience with Django and DRF.
  * **Course Overview**: Give learners a brief overview of the course, focusing on the topics covered in Day 1.
  * **Icebreaker**: Quick poll or show of hands to gauge prior knowledge of Django or APIs.

---

### **2. What is Django and Django Rest Framework (DRF)?** (20 minutes)

* **Goal**: Introduce the key concepts of Django and DRF, highlighting their roles in web development.
* **Activities**:

  * **Explain the Basics of Django**:

    * Discuss Django as a Python web framework for building scalable, maintainable web apps.
    * Emphasize Django’s features: ORM, authentication, admin interface, etc.
  * **Introduce DRF**:

    * Explain DRF as a toolkit for building RESTful APIs on top of Django.
    * Talk about the importance of APIs and how DRF simplifies building them.
  * **Discuss Core Concepts of DRF**:

    * Serializers
    * Views (API Views and Viewsets)
    * Authentication and Permissions (brief intro)
  * **Visual Aid**: Use the **Slide Deck** to illustrate Django and DRF concepts.

---

### **3. Setting Up the Django Project and DRF** (40 minutes)

* **Goal**: Guide learners through the installation of Django and DRF and the initial setup of a new project.
* **Activities**:

  * **Install Django & DRF**:

    * Guide learners through installing Django (`pip install django`) and DRF (`pip install djangorestframework`).
  * **Create a New Django Project**:

    * Run `django-admin startproject drf_crash_course`.
    * Ensure learners have their project folder structure set up.
  * **Create a New Django App**:

    * Run `python manage.py startapp api`.
    * Explain the difference between projects and apps in Django.
  * **Configure Installed Apps**:

    * Add `'rest_framework'` and `'api'` to `INSTALLED_APPS` in `settings.py`.
  * **Run the Server**:

    * Use `python manage.py runserver` and check if the Django server is running at `http://127.0.0.1:8000/`.

---

### **4. Building the First API (Model, Serializer, View)** (40 minutes)

* **Goal**: Introduce the basic components needed to create an API endpoint in Django using DRF.
* **Activities**:

  * **Create the `Item` Model**:

    * In `models.py`, define a simple model with `name` and `description` fields.
    * Explain how models define the structure of the database.
  * **Create a Serializer**:

    * In `serializers.py`, define a serializer for the `Item` model using `ModelSerializer`.
    * Discuss the importance of serializers in converting model instances to JSON.
  * **Create the View**:

    * Define an API view in `views.py` using DRF’s `APIView`.
    * Explain how views handle HTTP methods like GET, POST, etc.
  * **Set Up URL Routing**:

    * In `urls.py`, create a route for the `/api/items/` endpoint to map to the `ItemList` view.
    * Explain URL routing in Django and how DRF integrates with it.
  * **Test the API**:

    * Run the development server and visit `http://127.0.0.1:8000/api/items/` to check if the endpoint returns an empty list of items.

---

### **5. Lab: Build Your Own Product API** (40 minutes)

* **Goal**: Reinforce the concepts learned by having students build a new API for a `Product` model.
* **Activities**:

  * **Task**:

    * Define a `Product` model with `name`, `price`, and `quantity`.
    * Create a `ProductSerializer` to serialize the product data.
    * Build a `ProductList` view to return a list of products.
    * Set up a URL route for `/api/products/`.
  * **Instructor Support**: Walk around the room to assist students with any questions or issues.
  * **Optional Challenge**: If learners finish early, ask them to add additional fields to the `Product` model (e.g., `description`, `created_at`).

---

### **6. Break** (10 minutes)

* **Goal**: Allow learners to rest and refresh for the next part of the session.

---

### **7. Review & Quiz** (20 minutes)

* **Goal**: Assess learners’ understanding and reinforce key concepts from the day.
* **Activities**:

  * **Review Key Concepts**:

    * Review important topics such as models, serializers, views, and URL routing.
    * Discuss common errors and pitfalls that students may have encountered in the lab.
  * **Quiz**:

    * Administer the **Day 1 Quiz** to test learners’ understanding. Questions should cover:

      * Django basics
      * DRF concepts like serializers, views, and routing
      * Model creation and API testing

---

### **8. Q&A and Wrap-Up** (10 minutes)

* **Goal**: Address any remaining questions and set expectations for Day 2.
* **Activities**:

  * **Q&A Session**: Open the floor for any final questions about today’s material.
  * **Preview of Day 2**: Provide a brief overview of what learners can expect tomorrow (e.g., authentication, permissions, pagination).
  * **Closing Remarks**: Encourage students to review the material and try to experiment with building other API endpoints.

---

#### **Materials for Day 1**:

* **Slides**: Introduction to Django and DRF
* **Learner Guide**: Step-by-step instructions for building the API
* **Trainer Guide**: Instructor’s reference for the session
* **Lab Exercise**: Instructions for the Product API lab
* **Quiz**: A set of questions to assess learning

---

#### **Learning Objectives Recap**

By the end of Day 1, learners should be able to:

1. Set up a Django project and integrate DRF.
2. Create a basic Django model and expose it as an API endpoint.
3. Understand the role of serializers, views, and URL routing in DRF.

---

This **Lesson Plan** provides a structured flow for your Day 1 lesson, with clear time allocations, activities, and goals. It also ensures that learners receive the right mix of theory, hands-on practice, and assessment.

