# **Learner Guide: Day 4 - Authentication, Permissions, and Deployment**

## **Overview of Day 4**

Today, we will explore three critical aspects of developing and deploying a secure Django REST Framework (DRF) API:

1. **Authentication** – Securing your API by verifying the identity of users.
2. **Permissions** – Controlling access to your API based on user roles or custom rules.
3. **Deployment** – Making your DRF API available to the world by deploying it to a production environment.

By the end of the day, you will be able to:

* Implement various authentication methods for your API.
* Apply built-in and custom permissions to restrict access to API endpoints.
* Deploy your API to platforms like **Heroku** or **DigitalOcean**.

---

## **1. Authentication in DRF**

### **What is Authentication?**

* Authentication ensures that the user or client making a request to your API is who they say they are.
* DRF provides several authentication mechanisms, but today we’ll focus on:

  * **Session-based authentication** (default for Django web apps).
  * **Token-based authentication** (typically used for APIs, mobile apps, and SPAs).

---

### **Token-Based Authentication**

#### **Why Token Authentication?**

* Tokens are more suitable for stateless communication, which is ideal for APIs that are consumed by mobile apps or third-party services.
* **JWT** (JSON Web Tokens) is the most common form of token authentication, but you can also use DRF’s built-in `TokenAuthentication`.

#### **How to Implement Token Authentication**:

1. Install the required package:

   ```bash
   pip install djangorestframework-simplejwt  # For JWT
   # or
   pip install djangorestframework.authtoken  # For basic token auth
   ```

2. In your `settings.py`, update the **authentication class** to use token authentication:

   ```python
   REST_FRAMEWORK = {
       'DEFAULT_AUTHENTICATION_CLASSES': [
           'rest_framework.authentication.TokenAuthentication',  # For basic token auth
           # 'rest_framework_simplejwt.authentication.JWTAuthentication',  # For JWT
       ]
   }
   ```

3. Add views to issue tokens:

   ```python
   from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

   urlpatterns = [
       path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
       path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
   ]
   ```

---

## **2. Permissions in DRF**

### **What Are Permissions?**

* Permissions are used to restrict access to your API based on the user’s role or other conditions.
* DRF provides several built-in permission classes that can be used to enforce access control rules.

#### **Common Built-in Permission Classes:**

1. **`IsAuthenticated`**: Restricts access to only authenticated users.
2. **`IsAdminUser`**: Restricts access to admin users.
3. **`AllowAny`**: Makes the API endpoint accessible to everyone (no authentication required).
4. **`IsAuthenticatedOrReadOnly`**: Allows read-only access to unauthenticated users.

#### **Creating Custom Permissions**

You can create custom permissions by subclassing `BasePermission`. For example, you might want to restrict access to certain resources based on a custom rule (e.g., only allowing the owner of a resource to edit it).

Here’s an example of a custom permission that only allows owners of objects to edit them:

```python
from rest_framework.permissions import BasePermission

class IsOwnerOrReadOnly(BasePermission):
    def has_object_permission(self, request, view, obj):
        # Allow read-only access for all users
        if request.method in SAFE_METHODS:
            return True
        # Allow write access only if the user is the owner
        return obj.owner == request.user
```

---

### **Applying Permissions to ViewSets**

To apply permissions to a **ViewSet**, use the `permission_classes` attribute:

```python
from rest_framework import viewsets
from rest_framework.permissions import IsAuthenticated

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
    permission_classes = [IsAuthenticated]  # Only authenticated users can access
```

---

## **3. Deploying DRF API to Production**

### **Why Deploy?**

* Deployment makes your DRF API publicly available.
* You can deploy to **Heroku**, **DigitalOcean**, **AWS**, or **GCP**.
* Today, we'll focus on **Heroku** and **DigitalOcean** as our main deployment platforms.

---

### **Deploying to Heroku**

Heroku is a **Platform-as-a-Service (PaaS)** that simplifies the deployment of Django apps.

#### **Steps to Deploy on Heroku**:

1. **Install Gunicorn** (production server for Django):

   ```bash
   pip install gunicorn
   ```

2. **Create a `Procfile`**: This file tells Heroku how to run your app.

   * The `Procfile` should contain:

   ```bash
   web: gunicorn myproject.wsgi
   ```

3. **Deploy to Heroku**:

   * Initialize a git repository (if you haven't already):

   ```bash
   git init
   ```

   * Create a Heroku app:

   ```bash
   heroku create
   ```

   * Push your changes to Heroku:

   ```bash
   git push heroku master
   ```

4. **Set up the environment**:

   * Add necessary environment variables (e.g., `DEBUG=False`, `DATABASE_URL`, `SECRET_KEY`).

---

### **Deploying to DigitalOcean (or VPS)**

For more control over your environment, you can use **DigitalOcean** or a similar **VPS** (Virtual Private Server).

#### **Steps**:

1. **Create a Droplet** (a virtual machine) on DigitalOcean.
2. **Install Dependencies**: You’ll need to install Django, Gunicorn, Nginx, and PostgreSQL.
3. **Configure Nginx** to serve your app.
4. **Set up PostgreSQL**: Use a production-ready database service like PostgreSQL.
5. **Set up Gunicorn**: Use it as the WSGI server to serve your Django app.
6. **Use Supervisor**: To ensure your Gunicorn server keeps running in the background.

---

## **Activity: Implement Authentication and Permissions**

1. **Objective**: Implement token-based authentication for your **Product API**.
2. **Tasks**:

   * Install and configure token authentication.
   * Create a view to issue tokens.
   * Implement the `IsAuthenticated` permission in your views.
   * Try implementing custom permissions to restrict access based on certain conditions (e.g., only the owner can update a product).

---

## **Activity: Deploy Your API**

1. **Objective**: Deploy your **Product API** to either **Heroku** or **DigitalOcean**.
2. **Tasks**:

   * Choose a deployment platform.
   * Set up environment variables (e.g., `DEBUG`, `DATABASE_URL`, `SECRET_KEY`).
   * Deploy your app using Heroku CLI or set up a VPS if using DigitalOcean.

---

## **Quiz & Review**

At the end of the session, you’ll take a short quiz to test your understanding of:

1. Authentication methods in DRF.
2. Permissions and custom permission classes.
3. Steps for deploying your Django API to production.

---

## **Next Steps**

* Review the code you’ve worked on today and ensure your API is secured with proper authentication and permissions.
* Experiment with deploying your app to different platforms (e.g., AWS, GCP) for added learning.
* In **Day 5**, we will dive deeper into more advanced topics such as **Rate Limiting**, **Caching**, and **API Versioning**.

---

## **Additional Resources**

* [Django REST Framework Authentication Documentation](https://www.django-rest-framework.org/api-guide/authentication/)
* [Django REST Framework Permissions Documentation](https://www.django-rest-framework.org/api-guide/permissions/)
* [Deploying Django to Heroku](https://devcenter.heroku.com/articles/django-app-configuration)
* [Deploying Django to DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-deploy-django-to-ubuntu-18-04)

---

This **Learner Guide** provides a structured way for learners to follow the content of **Day 4**. It covers authentication, permissions, and deployment with hands-on activities and clear steps for implementation. 