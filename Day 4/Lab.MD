# **Day 4 Lab: Authentication and Permissions in Django REST Framework**

## **Objective**

By the end of this lab, learners will:

1. Implement **authentication** using **Token Authentication** and **Session Authentication**.
2. Apply **permissions** to restrict access to certain views based on user roles (e.g., Admin, User).
3. Work with **custom permissions** to implement complex access control logic.

---

## **Lab Overview**

In this lab, you will:

1. Implement **Token Authentication** and **Session Authentication** in your DRF project.
2. Use DRF’s built-in permissions to control access to views based on user roles.
3. Create custom permissions to enforce more complex access control.

---

## **Pre-requisites**

Before you begin this lab, make sure you have:

* A basic Django REST Framework (DRF) project set up with **CRUD** operations (for example, a Product API or a similar resource).
* Installed `djangorestframework` and `djangorestframework.authtoken` (for Token Authentication).

  ```bash
  pip install djangorestframework
  pip install djangorestframework.authtoken
  ```

---

## **Exercise 1: Implementing Token Authentication**

### **Objective**:

Enable Token-based authentication to allow users to authenticate via tokens rather than sessions.

### **Steps**:

1. **Add Token Authentication to Django Settings**:

   * Open your `settings.py` file and add the following to configure the `DEFAULT_AUTHENTICATION_CLASSES`:

     ```python
     REST_FRAMEWORK = {
         'DEFAULT_AUTHENTICATION_CLASSES': [
             'rest_framework.authentication.TokenAuthentication',
             'rest_framework.authentication.SessionAuthentication',  # Optional, for session-based auth
         ],
     }
     ```

2. **Generate Token for Users**:

   * First, make sure you have the `rest_framework.authtoken` app added to your `INSTALLED_APPS`:

     ```python
     INSTALLED_APPS = [
         ...
         'rest_framework.authtoken',
     ]
     ```

   * Now, run migrations to create the necessary database tables for token authentication:

     ```bash
     python manage.py migrate
     ```

   * Next, create a superuser or any user via the Django shell:

     ```bash
     python manage.py createsuperuser
     ```

3. **Create API View for Token Generation**:

   * Create a view to generate the authentication token for users. Add the following view to your `views.py`:

     ```python
     from rest_framework.authtoken.models import Token
     from rest_framework.response import Response
     from rest_framework.views import APIView
     from rest_framework.permissions import IsAuthenticated
     from django.contrib.auth.models import User

     class ObtainAuthTokenView(APIView):
         def post(self, request):
             user = request.user
             token, created = Token.objects.get_or_create(user=user)
             return Response({"token": token.key})
     ```

4. **Test Token Authentication**:

   * Add the `ObtainAuthTokenView` to your `urls.py`:

     ```python
     from django.urls import path
     from .views import ObtainAuthTokenView

     urlpatterns = [
         path('api/token/', ObtainAuthTokenView.as_view(), name='api-token-auth'),
     ]
     ```

   * Use **Postman** or **cURL** to send a `POST` request to `/api/token/` with the user’s credentials. The response will include the token:

     ```bash
     POST /api/token/ HTTP/1.1
     Content-Type: application/json

     {
         "username": "your_username",
         "password": "your_password"
     }
     ```

     * The response will return a `token` key:

     ```json
     {
       "token": "your_token_here"
     }
     ```

5. **Secure Views with Token Authentication**:

   * Add the `IsAuthenticated` permission to your views to restrict access:

     ```python
     from rest_framework.permissions import IsAuthenticated
     from rest_framework.generics import ListAPIView
     from .models import Product
     from .serializers import ProductSerializer

     class ProductListView(ListAPIView):
         queryset = Product.objects.all()
         serializer_class = ProductSerializer
         permission_classes = [IsAuthenticated]  # Only authenticated users can access
     ```

6. **Test Token Authentication**:

   * In Postman, use the token to authenticate requests. Under the **Authorization** tab, choose **Bearer Token** and paste the generated token.

---

## **Exercise 2: Implementing Session Authentication**

### **Objective**:

Enable **Session Authentication** for users to authenticate via sessions (e.g., using Django’s default session-based login).

### **Steps**:

1. **Enable Session Authentication**:

   * If you haven't already, ensure `SessionAuthentication` is added to the `DEFAULT_AUTHENTICATION_CLASSES` in `settings.py`:

     ```python
     REST_FRAMEWORK = {
         'DEFAULT_AUTHENTICATION_CLASSES': [
             'rest_framework.authentication.SessionAuthentication',  # Session-based authentication
             'rest_framework.authentication.TokenAuthentication',  # Optional
         ],
     }
     ```

2. **Login via Django’s Admin or Login API**:

   * Use Django’s admin interface or create a login view to authenticate users.
   * Example login view:

     ```python
     from django.contrib.auth import authenticate, login
     from rest_framework.views import APIView
     from rest_framework.response import Response

     class LoginView(APIView):
         def post(self, request):
             username = request.data.get('username')
             password = request.data.get('password')
             user = authenticate(username=username, password=password)
             
             if user is not None:
                 login(request, user)
                 return Response({"message": "Login successful"})
             else:
                 return Response({"message": "Invalid credentials"}, status=400)
     ```

3. **Test Session Authentication**:

   * In Postman, use the **Cookies** tab to simulate a session or use Django's login form to obtain a session cookie.
   * After logging in, test API access with an authenticated session.

---

## **Exercise 3: Implementing Permissions**

### **Objective**:

Apply DRF’s built-in permissions (e.g., `IsAuthenticated`, `IsAdminUser`) to restrict access to certain views based on user roles.

### **Steps**:

1. **Restrict Access to Authenticated Users**:

   * For example, make sure only authenticated users can access product details:

     ```python
     class ProductDetailView(RetrieveAPIView):
         queryset = Product.objects.all()
         serializer_class = ProductSerializer
         permission_classes = [IsAuthenticated]  # Only authenticated users
     ```

2. **Restrict Access to Admin Users**:

   * Use the `IsAdminUser` permission to allow only admin users to access certain views:

     ```python
     from rest_framework.permissions import IsAdminUser

     class AdminProductListView(ListAPIView):
         queryset = Product.objects.all()
         serializer_class = ProductSerializer
         permission_classes = [IsAdminUser]  # Only admins can access this view
     ```

3. **Custom Permissions**:

   * Create a custom permission to restrict access to products based on ownership or other criteria:

     ```python
     from rest_framework.permissions import BasePermission

     class IsProductOwner(BasePermission):
         def has_object_permission(self, request, view, obj):
             return obj.owner == request.user  # Only the owner can edit their product
     ```

4. **Test Permissions**:

   * Test different scenarios by logging in as both an admin user and a regular user.
   * Verify that only authorized users can access restricted views.

---

## **Exercise 4: Implementing Custom Permissions**

### **Objective**:

Create a custom permission that allows access based on more specific business logic.

### **Steps**:

1. **Create a Custom Permission Class**:

   * For instance, you might want to only allow users to view products created in the last 30 days.

     ```python
     from datetime import timedelta
     from django.utils import timezone
     from rest_framework.permissions import BasePermission

     class RecentProductPermission(BasePermission):
         def has_permission(self, request, view):
             # Only allow access to products created in the last 30 days
             thirty_days_ago = timezone.now() - timedelta(days=30)
             return request.user.product_set.filter(created__gte=thirty_days_ago).exists()
     ```

2. **Apply the Custom Permission**:

   * Apply this custom permission to a view:

     ```python
     class RecentProductListView(ListAPIView):
         queryset = Product.objects.all()
         serializer_class = ProductSerializer
         permission_classes = [RecentProductPermission]
     ```

3. **Test the Custom Permission**:

   * Make sure to test the custom permission by checking if users can access products based on the defined criteria.

---

## **Submission & Review**

1. **Lab Checklist**:

   * Implemented **Token Authentication**.
   * Tested **Session Authentication**.
   * Applied **permissions** (e.g., `IsAuthenticated`, `IsAdminUser`).
   * Created and tested **custom permissions**.
   * Verified all authentication and permission strategies with Postman.

2. **Code Review**:

   * Review the implemented code to ensure the authentication and permission logic is correctly applied to the views.

---

## **Conclusion**

Congratulations! You’ve now successfully implemented **authentication**, **permissions**, and **custom permission logic** in your


Django REST Framework application. These are foundational skills for building secure and efficient APIs.

