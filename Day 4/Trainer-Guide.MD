# **Trainer Guide: Day 4 - Authentication, Permissions, and Deployment**

## **Objective of Day 4**

* By the end of the session, learners will be able to implement authentication and permissions in their DRF APIs and deploy their API to a production environment.
* Topics covered:

  1. Authentication in DRF
  2. Permissions in DRF
  3. Deploying DRF API to Production

---

### **Trainer Preparation**

Before the class begins:

1. **Ensure DRF Setup**: Make sure you have a working DRF environment with example apps and code for learners to follow.
2. **Deployment Accounts**: Verify that learners have Heroku or DigitalOcean accounts set up for deployment activities.
3. **Materials**:

   * Prepare slides and ensure they're uploaded or available for learners.
   * Prepare any necessary demo code for authentication, permissions, and deployment.
   * Ensure laptops are preconfigured with necessary packages (e.g., `djangorestframework`, `djangorestframework-simplejwt`, `gunicorn`).

---

## **Lesson Flow**

---

### **0. Welcome & Introduction (10 minutes)**

* **Objective**: Set the tone for the day and briefly review the key topics.
* **Activities**:

  * Greet learners and introduce the agenda.
  * Provide a high-level overview of the topics: **Authentication**, **Permissions**, and **Deployment**.
  * Quick recap of Day 3: Reinforce the importance of securing APIs and preparing them for production environments.
* **Tips**:

  * Encourage learners to ask questions and share challenges they’ve faced so far.
  * Remind learners to take notes during the session, as this will help with today’s activities and future reference.

---

### **1. Authentication in DRF (30 minutes)**

#### **Objective**: Understand how authentication works in DRF and implement token-based authentication.

#### **Key Concepts**:

* **Session Authentication** (default for Django web apps) vs **Token-based Authentication** (common for APIs).
* JWT (JSON Web Tokens) for stateless authentication.

#### **Trainer Instructions**:

1. **Explain Authentication Basics**:

   * Start by explaining what authentication is and why it’s crucial for APIs.
   * Emphasize that authentication is about identifying the user who is making the request.

2. **Walk Through the Code**:

   * Show learners how to set up token-based authentication using the **`djangorestframework-simplejwt`** or **`rest_framework.authtoken`** package.
   * Demonstrate how to configure the settings in `settings.py` and create views for obtaining and refreshing tokens.

   Example Code:

   ```python
   # settings.py
   REST_FRAMEWORK = {
       'DEFAULT_AUTHENTICATION_CLASSES': [
           'rest_framework.authentication.TokenAuthentication',
       ]
   }
   ```

   * Demo the process of generating and sending tokens using `TokenObtainPairView` and `TokenRefreshView`.

3. **Interactive Demo**:

   * Show learners how to request a token via POST (using `curl` or Postman) and include that token in the Authorization header to access a protected endpoint.

#### **Activities**:

* **Activity 1**: Instruct learners to implement **token-based authentication** in their **Product API**.

  * Have them install `djangorestframework-simplejwt` and configure their `settings.py`.
  * Ask learners to create a view to issue tokens and access protected endpoints with the token.

---

### **2. Permissions in DRF (30 minutes)**

#### **Objective**: Learn how to control access to API endpoints using DRF's permission classes.

#### **Key Concepts**:

* **Permissions** in DRF define who can access an API view or a resource.
* Built-in permissions such as **IsAuthenticated**, **IsAdminUser**, and custom permissions.

#### **Trainer Instructions**:

1. **Explain Permissions**:

   * Introduce the **`permission_classes`** attribute in DRF views and ViewSets.
   * Explain **built-in permissions** such as `IsAuthenticated`, `AllowAny`, `IsAdminUser`, and **custom permissions** for fine-grained access control.

2. **Walk Through Example Code**:

   * Show how to use permission classes to restrict access to certain views.

   Example:

   ```python
   from rest_framework.permissions import IsAuthenticated

   class ProductViewSet(viewsets.ModelViewSet):
       queryset = Product.objects.all()
       serializer_class = ProductSerializer
       permission_classes = [IsAuthenticated]  # Only authenticated users can access
   ```

3. **Custom Permissions**:

   * Walk through creating a custom permission class that restricts access based on ownership or other conditions.

   ```python
   from rest_framework.permissions import BasePermission

   class IsOwnerOrReadOnly(BasePermission):
       def has_object_permission(self, request, view, obj):
           if request.method in SAFE_METHODS:
               return True
           return obj.owner == request.user
   ```

#### **Activities**:

* **Activity 2**: Have learners apply **permissions** to their **Product API**.

  * Ask them to implement `IsAuthenticated` for their `ProductViewSet`.
  * Then, guide them in creating and applying a custom permission (e.g., restricting updates to only the owner of a product).

---

### **3. Deploying DRF API to Production (30 minutes)**

#### **Objective**: Deploy the DRF API to **Heroku** or **DigitalOcean** and make it accessible in a production environment.

#### **Key Concepts**:

* The steps to deploy a Django application to a cloud service (Heroku, DigitalOcean, etc.).
* **Gunicorn** for serving the application in production.
* Environment variables for secure and flexible configuration.

#### **Trainer Instructions**:

1. **Overview of Deployment**:

   * Explain the concept of deploying a Django app to a production environment.
   * Discuss the benefits of using **Heroku** for simple deployment and **DigitalOcean** for more control and flexibility.
2. **Heroku Deployment**:

   * Walk through the steps to deploy on **Heroku**:

     1. Install **Gunicorn** as the production server.
     2. Create a **Procfile** to instruct Heroku on how to run the app.
     3. Push the code to Heroku using **Git**.

   Example `Procfile`:

   ```
   web: gunicorn myproject.wsgi
   ```

   * Demonstrate how to use **Heroku CLI** to deploy and manage the app.
3. **DigitalOcean Deployment**:

   * Explain the steps to deploy on **DigitalOcean** (or a similar VPS).
   * Show how to set up a **Droplet**, install necessary dependencies (Django, Gunicorn, PostgreSQL), and configure the server to serve the app.

#### **Activities**:

* **Activity 3**: Instruct learners to deploy their **Product API** to **Heroku** (or **DigitalOcean**).

  * Provide learners with step-by-step instructions to deploy their app.
  * Ensure learners set up **environment variables** (e.g., `DEBUG=False`, `SECRET_KEY`, `DATABASE_URL`).

---

### **4. Break (10 minutes)**

* Let learners take a break. Encourage them to discuss what they’ve learned so far.

---

### **5. Activity & Review (20 minutes)**

#### **Objective**: Reinforce the concepts by reviewing and completing activities.

* **Review** the key concepts: authentication, permissions, and deployment.
* Encourage learners to share their experience deploying their API. Address any deployment issues or questions.
* **Q&A**: Answer any questions that arose during the activities.

---

### **6. Quiz & Wrap-Up (20 minutes)**

#### **Objective**: Test learners' knowledge of the day's concepts and prepare them for the next session.

* Administer a short quiz (5 questions) to evaluate learners' understanding of:

  1. Authentication methods in DRF.
  2. Permissions and custom permission classes.
  3. Steps for deploying a Django app to Heroku or DigitalOcean.
* **Review Quiz Answers** with the class.
* Provide a **brief preview** of **Day 5**: API rate limiting, caching, and versioning.

---

## **Trainer Tips and Notes**

* **Engagement**: Encourage learners to discuss their challenges and solutions with each other. This promotes peer learning.
* **Real-World Use**: Share some real-world use cases for why **authentication** and **permissions** are crucial in API development (e.g., e-commerce platforms, social media apps).
* **Deployment**: Take the time to troubleshoot any issues learners encounter during the **deployment activities**. It’s common to run into small configuration issues, so be prepared to walk through these together.

---

This **Trainer Guide** provides a clear and organized approach to delivering **Day 4** content. The guide includes explanations, key concepts, hands-on activities, and additional tips to ensure a smooth session. 
