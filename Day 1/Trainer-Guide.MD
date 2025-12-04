### **Day 1 Trainer Guide - Introduction & Setup**

---

#### **Overview of Day 1**

Welcome to **Day 1** of the **Django Rest Framework (DRF) Crash Course**. Today, we’ll be setting up Django and DRF, and creating a basic API endpoint. This session serves as the foundation for more advanced topics that we'll cover in future days.

By the end of today, learners should be able to:

1. Understand the key concepts of Django and DRF.
2. Set up a Django project and integrate DRF to build APIs.
3. Create a simple API using Django models, serializers, and views.

---

### **Lesson Flow for Day 1**

**Total Time**: ~3 hours (can be adjusted based on the pace of the class)

* **Introduction to Django & DRF** (20 minutes)
* **Setting Up Django & DRF** (40 minutes)
* **Building a Simple API** (40 minutes)
* **Lab Exercise: Create a Product API** (40 minutes)
* **Quiz & Review** (20 minutes)
* **Wrap-Up & Preview of Day 2** (10 minutes)

---

### **Pre-Class Preparation**

* Ensure that all learners have Django and DRF installed, or guide them through the installation at the start of class. This can be done ahead of time or during the first 10 minutes.
* Prepare any slides or handouts for the lesson, including code examples.
* Set up a GitHub repository or shared folder for learners to push their code after the session (optional).
* If working with virtual environments, make sure the class understands how to set up and activate one.

---

### **Trainer Notes for Each Section**

---

#### **1. Introduction to Django and DRF (20 minutes)**

**Goal**: Help learners understand what Django and DRF are, and why they are useful for web development and building APIs.

* **Key Talking Points**:

  * **What is Django**: Explain Django as a Python-based web framework for creating secure and maintainable web applications. Emphasize its built-in features (like ORM and admin interface) and how it accelerates web development.
  * **What is DRF**: Explain that DRF extends Django, making it easy to create RESTful APIs. Highlight the importance of APIs in modern web development and how DRF simplifies serialization, authentication, and permissions.

* **Discussion Questions**:

  * What kinds of applications would you build with Django?
  * Why do you think DRF is necessary when building an API on top of Django?

* **Tips**: Keep this section interactive by asking the learners to share their previous experience with web development and APIs (if any). If learners are new to Django, emphasize that DRF is a tool for enhancing Django’s capabilities to build APIs.

---

#### **2. Setting Up Django & DRF (40 minutes)**

**Goal**: Guide learners through setting up a Django project, installing DRF, and creating a new app.

* **Key Steps**:

  1. **Install Django and DRF**: Ensure learners can successfully install the required packages. Monitor the class for any errors during installation (e.g., Python version conflicts or package errors).

  2. **Create a Django Project and App**: Walk learners through the commands for creating a new Django project and app (`startproject`, `startapp`), and make sure they add the necessary apps to the `INSTALLED_APPS` setting.

  3. **Run the Development Server**: Help learners run `python manage.py runserver` and access the Django welcome page at `http://127.0.0.1:8000/`. This is important to ensure that everything is set up correctly.

* **Common Issues & Solutions**:

  * **ModuleNotFoundError**: Ensure that the learners are activating their virtual environments correctly, or guide them on installing packages globally.
  * **Port conflicts**: If learners get errors like "Port 8000 is already in use," help them either resolve the conflict or run the server on a different port (`python manage.py runserver 8001`).

* **Trainer Tip**: Explain that setting up Django and DRF is a critical first step, and encourage students to practice creating multiple projects and apps over time.

---

#### **3. Building a Simple API (40 minutes)**

**Goal**: Walk learners through the process of creating a simple API by defining a model, creating a serializer, and setting up views.

* **Steps**:

  1. **Create a Model**: Show learners how to define a basic Django model (`Item`), with fields like `name` and `description`. Emphasize the importance of models as the foundation for database interaction.

  2. **Create a Serializer**: Guide learners through creating a `ModelSerializer` to serialize the `Item` model into JSON format. Clarify that serializers are what allow us to transform data for use in APIs.

  3. **Create a View**: Walk through the process of using DRF’s `APIView` to create a view that will return the list of `Item` objects in JSON format.

* **Key Concept**: Ensure that learners understand the role of each component:

  * **Model**: Represents the database schema.
  * **Serializer**: Converts model instances into JSON format.
  * **View**: Handles the HTTP requests and returns the serialized data.

* **Trainer Tip**: While explaining serializers, make sure to highlight that serializers can do more complex tasks, like validation and data transformation, later in the course.

---

#### **4. Lab Exercise: Create a Product API (40 minutes)**

**Goal**: Allow learners to apply what they’ve learned by creating a second API for a `Product` model.

* **Task**: Instruct learners to create a `Product` model with fields `name`, `price`, and `quantity`. They should:

  1. Define the `Product` model in `api/models.py`.
  2. Create a `ProductSerializer` in `api/serializers.py`.
  3. Create a view that lists all `Product` objects in `api/views.py`.
  4. Set up URL routing for the `/api/products/` endpoint.

* **Trainer Tip**: Walk around the room and provide assistance. Common mistakes include forgetting to add `Product` to the `INSTALLED_APPS`, or incorrectly defining model fields.

* **Challenge Option**: For more advanced learners, encourage them to add more fields to the `Product` model, like a `description` or `created_at` timestamp.

---

#### **5. Quiz & Review (20 minutes)**

**Goal**: Assess learners' understanding and reinforce key concepts from the day.

* **Instructions**: Ask the class to individually answer the quiz questions, either on paper or in an online platform like Google Forms.

* **Quiz Questions**:

  1. What is Django Rest Framework (DRF) and why is it useful for building APIs?
  2. How do you create a new Django app? What command is used?
  3. What is the purpose of a serializer in DRF?
  4. How do you configure URL routing for an API in DRF?
  5. What’s the difference between a `GET` and `POST` request in the context of APIs?

* **Discussion**: After completing the quiz, review the answers with the class. Discuss any common misunderstandings.

---

#### **6. Wrap-Up & Preview of Day 2 (10 minutes)**

**Goal**: Conclude the session and provide a preview of the next lesson.

* **Key Takeaways**:

  * Django is a powerful framework for building web applications.
  * DRF simplifies creating APIs on top of Django by handling serialization, authentication, and view management.
  * Today, you learned how to set up a Django project, create models, serializers, and views, and build a basic API.

* **Preview of Day 2**:

  * **Authentication**: We’ll explore how to secure your API using token-based authentication.
  * **Permissions**: Learn how to control who can access your API.
  * **Filtering & Pagination**: Understand how to filter and paginate large datasets.

* **Closing**: Thank the learners for their participation and remind them to review the material before tomorrow’s class. Encourage them to experiment with creating different APIs.

---

### **Trainer Tips for Day 1**

* **Pacing**: Be mindful of the learners' progress. If the class is struggling with a concept, slow down and walk through it step by step.
* **Engagement**: Keep the learners engaged by asking questions like, “What do you think happens if…?” or “Why do you think we need to do this?”
* **Hands-On Support**: Offer hands-on help during the lab session. Walk around the room to assist learners who may be stuck on a particular step.
* **Clear Explanations**: Emphasize the importance of clear and concise explanations. A learner might not understand why they need a serializer or view until you explain it in simple terms.

---

This **Trainer Guide** is designed to help you effectively teach **Day 1** of the Django Rest Framework Crash Course. It provides clear instructions for each section and tips to facilitate smooth teaching and ensure learners stay engaged.
