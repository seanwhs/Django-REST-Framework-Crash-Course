# **Quiz: Day 4 - Authentication, Permissions, and Deployment**

### **Multiple Choice Questions**

1. **What is the main advantage of using token-based authentication over session-based authentication in DRF?**

   * a) Token authentication allows users to be authenticated across multiple devices or sessions.
   * b) Token authentication is more secure than session authentication.
   * c) Token authentication is only supported in Django REST Framework.
   * d) Token authentication does not require any additional libraries.

   **Answer**: a) Token authentication allows users to be authenticated across multiple devices or sessions.

---

2. **Which of the following permission classes in DRF allows access only to authenticated users?**

   * a) `IsAdminUser`
   * b) `AllowAny`
   * c) `IsAuthenticated`
   * d) `IsAuthenticatedOrReadOnly`

   **Answer**: c) `IsAuthenticated`

---

3. **Which of the following is a correct way to deploy a DRF application on Heroku?**

   * a) Push the code directly to the Heroku server without using Git.
   * b) Use Gunicorn as the production server and create a `Procfile` to specify the command.
   * c) Use Apache as the production server instead of Gunicorn.
   * d) Use SQLite as the production database in Heroku.

   **Answer**: b) Use Gunicorn as the production server and create a `Procfile` to specify the command.

---

4. **Which permission class allows only the owner of an object to edit it, while permitting read-only access to everyone else?**

   * a) `IsAuthenticated`
   * b) `AllowAny`
   * c) `IsOwnerOrReadOnly`
   * d) `IsAdminUser`

   **Answer**: c) `IsOwnerOrReadOnly`

---

### **True/False Questions**

5. **Token authentication in Django REST Framework requires the use of a database to store user sessions.**

   **Answer**: False

   **Explanation**: Token authentication does not require a session database. Tokens are stateless, meaning they are not stored on the server but passed in HTTP headers to authenticate users.

---

6. **The `IsAuthenticatedOrReadOnly` permission class in DRF restricts write operations to authenticated users but allows read-only access to unauthenticated users.**

   **Answer**: True

---

7. **JWT (JSON Web Tokens) are not suitable for mobile apps or SPAs (Single Page Applications) because they are not stateless.**

   **Answer**: False

   **Explanation**: JWTs are ideal for stateless APIs and are commonly used for mobile apps or SPAs because the token can be passed in headers and does not require server-side session management.

---

### **Short Answer Questions**

8. **Explain the difference between `IsAuthenticated` and `AllowAny` permissions in DRF.**

   **Answer**:

   * `IsAuthenticated` ensures that only authenticated users can access the view. Any request from an unauthenticated user will be rejected with a 401 Unauthorized status.
   * `AllowAny` allows any user, whether authenticated or not, to access the view. It has no restrictions.

---

9. **What is the purpose of a `Procfile` when deploying a Django application to Heroku?**

   **Answer**:
   A `Procfile` is used to specify the command that Heroku should run to start the application. For Django applications, it typically contains the command to run **Gunicorn**, which serves the Django app in production:

   ```bash
   web: gunicorn myproject.wsgi
   ```

---

10. **What are the steps to implement token-based authentication in DRF? List them briefly.**

    **Answer**:

    1. Install the necessary package (e.g., `djangorestframework-simplejwt` or `rest_framework.authtoken`).
    2. Add the authentication class in `settings.py`:

       ```python
       REST_FRAMEWORK = {
           'DEFAULT_AUTHENTICATION_CLASSES': [
               'rest_framework.authentication.TokenAuthentication',
           ],
       }
       ```
    3. Create views to issue and refresh tokens (e.g., using `TokenObtainPairView` for JWT or `obtain_auth_token` for basic tokens).
    4. Add the token URLs to `urls.py` to allow users to obtain and refresh their tokens.

---

### **Scenario-Based Question**

11. **You have an API endpoint that allows users to update their profile. However, only the user who owns the profile should be able to make changes to it. How would you implement this in DRF?**

    **Answer**:

    * You would implement a **custom permission** class that checks if the current user is the owner of the profile object. This permission would only allow access to modify the object if the user making the request is the owner.

    * The custom permission could look like this:

      ```python
      from rest_framework.permissions import BasePermission

      class IsOwnerOrReadOnly(BasePermission):
          def has_object_permission(self, request, view, obj):
              if request.method in SAFE_METHODS:
                  return True  # Allow read-only methods
              return obj.owner == request.user  # Allow write actions only if the user is the owner
      ```

    * Then, in your viewset, you would apply this custom permission:

      ```python
      class ProfileViewSet(viewsets.ModelViewSet):
          queryset = Profile.objects.all()
          serializer_class = ProfileSerializer
          permission_classes = [IsOwnerOrReadOnly]
      ```

---

### **Bonus Question (Optional)**

12. **What is the primary reason you might choose to deploy a DRF API to DigitalOcean (or another VPS) over Heroku?**

    **Answer**:
    The primary reason to choose **DigitalOcean** (or another VPS) over **Heroku** is to have **more control** over the server environment. On a VPS, you can customize server settings, manage databases, and configure services exactly how you want, which is ideal for larger, more complex applications. On the other hand, Heroku is more suited for simple projects and quick deployments but offers less flexibility in terms of configuration and scaling.

---

### **Scoring and Review**

* **Multiple Choice Questions**: 1 point each.
* **True/False Questions**: 1 point each.
* **Short Answer Questions**: 2 points each.
* **Scenario-Based Question**: 3 points.
* **Bonus Question**: 2 points.

---

### **Quiz Review Process:**

1. After learners have completed the quiz, go over the answers as a class.
2. Provide explanations for each question, especially for the scenario-based and short-answer questions.
3. Encourage learners to ask follow-up questions if they are unsure about any of the concepts.

---

This **quiz** should give a good indication of whether learners have grasped the concepts covered during Day 4 and will also help to reinforce the material. You can adjust the difficulty of the questions as needed based on your learners' experience levels! 