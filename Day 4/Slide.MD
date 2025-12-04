# **Day 4: Authentication, Permissions, and Deployment**

---

## **Slide 1: Welcome to Day 4!**

* **Objective**: Secure your API and deploy it to a production environment.
* Topics:

  1. Authentication in DRF
  2. Permissions in DRF
  3. Deploying your API to production

---

## **Slide 2: Authentication in DRF**

### What is Authentication?

* Authentication verifies the identity of a user or client making a request.
* Common methods:

  * **Session Authentication**
  * **Token-based Authentication**

---

## **Slide 3: Types of Authentication in DRF**

### **Session Authentication**

* Default authentication mechanism for Django.
* Relies on cookies to track logged-in users.
* Best suited for web apps.

### **Token-based Authentication**

* Relies on tokens (e.g., JWT) passed in headers.
* Ideal for APIs, mobile apps, or single-page apps (SPAs).

---

## **Slide 4: Implementing Token-Based Authentication**

### Steps to Implement Token Authentication:

1. Install the required packages:

   * `pip install djangorestframework-simplejwt` for JWT.
   * OR `pip install djangorestframework` and `pip install djangorestframework.authtoken` for basic token auth.
2. Add the authentication class in `settings.py`.
3. Create the view for token generation and obtain a token.

```python
# settings.py
INSTALLED_APPS = [
    'rest_framework',
    'rest_framework.authtoken',  # or 'rest_framework_simplejwt'
]

REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': [
        'rest_framework.authentication.TokenAuthentication',  # For token auth
    ],
}
```

---

## **Slide 5: Token Authentication - Demo**

### Create Token View

* Use **`TokenObtainPairView`** for JWT tokens (using `djangorestframework-simplejwt`).
* Add the token view to your `urls.py` to allow users to authenticate.

```python
# urls.py
from rest_framework_simplejwt.views import TokenObtainPairView, TokenRefreshView

urlpatterns = [
    path('api/token/', TokenObtainPairView.as_view(), name='token_obtain_pair'),
    path('api/token/refresh/', TokenRefreshView.as_view(), name='token_refresh'),
]
```

---

## **Slide 6: Permissions in DRF**

### What Are Permissions?

* Permissions determine who has access to specific views or actions in the API.
* Built-in permissions:

  * `IsAuthenticated`: Only authenticated users can access the view.
  * `IsAdminUser`: Only admin users can access the view.
  * `AllowAny`: No restrictions, everyone has access.
  * `IsAuthenticatedOrReadOnly`: Allows read-only access to unauthenticated users.

---

## **Slide 7: Built-in Permission Classes**

### Common Permission Classes in DRF:

* `IsAuthenticated`: Restricts access to authenticated users.
* `IsAdminUser`: Restricts access to admin users.
* `AllowAny`: Open to all, no restrictions.
* `IsAuthenticatedOrReadOnly`: Read-only access for unauthenticated users.

---

## **Slide 8: Custom Permissions**

### Create a Custom Permission Class:

```python
from rest_framework.permissions import BasePermission

class IsOwnerOrReadOnly(BasePermission):
    def has_object_permission(self, request, view, obj):
        # Allow read-only access
        if request.method in SAFE_METHODS:
            return True
        # Allow write access only if the user is the owner
        return obj.owner == request.user
```

---

## **Slide 9: Demo - Applying Permissions**

### Applying Permissions to a ViewSet

```python
from rest_framework import viewsets
from .models import Product
from .serializers import ProductSerializer
from rest_framework.permissions import IsAuthenticated, IsAdminUser

class ProductViewSet(viewsets.ModelViewSet):
    queryset = Product.objects.all()
    serializer_class = ProductSerializer
    permission_classes = [IsAuthenticated]
```

---

## **Slide 10: Deploying DRF API to Production**

### Why Deploy?

* To make your API publicly accessible.
* To provide access to mobile apps, frontend applications, or other services.

### Deployment Options:

1. **Heroku**: Simple deployment process, especially for small apps.
2. **DigitalOcean/VPS**: More control and flexibility, but requires more configuration.
3. **AWS/GCP**: For large-scale production apps with more complex needs.

---

## **Slide 11: Preparing for Deployment**

### Steps to Deploy:

1. **Set up a production environment**:

   * Use environment variables for sensitive data (e.g., API keys, DB credentials).
   * Set `DEBUG = False` in `settings.py`.
2. **Database Setup**: Ensure your database is production-ready.
3. **Static Files**: Use `django-storages` to handle media files in production (e.g., on AWS S3).

---

## **Slide 12: Deploying to Heroku**

### Steps:

1. **Create a `Procfile`**:

   * A file that tells Heroku how to run your application.

   ```bash
   web: gunicorn myproject.wsgi
   ```

2. **Install Gunicorn** (for production server):

   ```bash
   pip install gunicorn
   ```

3. **Push to Heroku**:

   * Initialize a git repository, commit your changes, and deploy to Heroku.

   ```bash
   git init
   heroku create
   git push heroku master
   ```

---

## **Slide 13: Deploying to DigitalOcean (or VPS)**

### Steps:

1. **Set Up a Droplet** (a virtual machine) on DigitalOcean.
2. **Install Dependencies**: Django, Gunicorn, Nginx, PostgreSQL, etc.
3. **Configure Nginx** to serve your app.
4. **Set up a PostgreSQL database** for production.
5. **Use Supervisor** to manage Gunicorn processes.

---

## **Slide 14: Activity - Deploy Your API**

### Objective:

* Learners will deploy their DRF API to either **Heroku** or **DigitalOcean** (or another platform of choice).
* Provide support for setting up environment variables and configuring production settings.

---

## **Slide 15: Quiz & Review**

### Quick Quiz:

* 1. What is the difference between **Token Authentication** and **Session Authentication** in DRF?
* 2. Name at least two built-in **permission classes** in DRF.
* 3. What is the purpose of the **`IsAuthenticated`** permission?
* 4. What steps are needed to deploy a Django app to **Heroku**?

---

## **Slide 16: Wrap-Up**

### Key Takeaways:

* DRF allows for customizable **authentication** and **permissions** to secure your API.
* You can deploy your DRF app to **Heroku**, **DigitalOcean**, or other cloud providers.
* Deployment involves configuring your application for a production environment and using cloud services to serve your app.

---

### **Next Steps:**

* Review the code from today’s session.
* Try deploying to another platform or setting up your API for more complex use cases.

---

This slide deck will guide you through the core concepts of **authentication**, **permissions**, and **deployment**. Each slide is designed to be informative, with key concepts presented concisely, and includes demo code for practical understanding.

