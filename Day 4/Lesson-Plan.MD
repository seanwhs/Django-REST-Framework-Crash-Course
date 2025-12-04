# **Lesson Plan: Day 4 - Authentication, Permissions, and Deployment**

## **Objective:**

By the end of the session, learners will:

* Understand and implement various authentication methods in DRF (Token Authentication and JWT).
* Learn how to apply built-in and custom permission classes to control access to API endpoints.
* Gain hands-on experience in deploying a DRF API to production (Heroku or DigitalOcean).

## **Duration: 4 Hours**

---

## **Session Breakdown**

| **Time**          | **Topic**                                    | **Details**                                                                                                                                               |
| ----------------- | -------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **00:00 - 00:10** | **Welcome & Introduction**                   | Overview of Day 4’s content and objectives. Introduce Authentication, Permissions, and Deployment.                                                        |
| **00:10 - 00:40** | **Authentication in DRF**                    | Discuss **Session Authentication** vs **Token Authentication**. Walk through implementing token-based authentication using DRF.                           |
| **00:40 - 01:00** | **Hands-On: Implement Token Authentication** | Learners implement token authentication for their **Product API**.                                                                                        |
| **01:00 - 01:30** | **Permissions in DRF**                       | Introduce **permission classes** (`IsAuthenticated`, `IsAdminUser`, `AllowAny`, and custom permissions). Show how to implement permission control in DRF. |
| **01:30 - 02:00** | **Hands-On: Apply Permissions**              | Learners implement **IsAuthenticated** permission and create a custom permission for their **Product API**.                                               |
| **02:00 - 02:10** | **Break**                                    | Short break to refresh and ask questions.                                                                                                                 |
| **02:10 - 02:40** | **Deploying DRF API to Production**          | Guide learners through deploying a DRF API to **Heroku**. Discuss deploying to **DigitalOcean** for more advanced deployment.                             |
| **02:40 - 03:10** | **Hands-On: Deploy API**                     | Learners deploy their **Product API** to **Heroku** or **DigitalOcean** (or any platform of choice).                                                      |
| **03:10 - 03:30** | **Quiz & Review**                            | Administer a quiz to assess understanding of Authentication, Permissions, and Deployment. Review answers.                                                 |
| **03:30 - 04:00** | **Wrap-Up & Q&A**                            | Final discussion, review key points of the day, answer remaining questions, and preview **Day 5**.                                                        |

---

## **Detailed Lesson Plan**

### **00:00 - 00:10**: **Welcome & Introduction**

* **Objective**: Introduce the topics for the day.
* **Activities**:

  * Welcome learners and give a brief overview of what will be covered: authentication, permissions, and deployment.
  * Review **Day 3** briefly and set expectations for today’s session.
  * Discuss the importance of **security** and **production readiness** in real-world applications.
  * Encourage active participation, questions, and hands-on practice.

### **00:10 - 00:40**: **Authentication in DRF**

* **Objective**: Understand how authentication works in DRF and how to implement it.
* **Activities**:

  * **Explain Authentication**: Differentiate between **Session Authentication** (default in Django) and **Token Authentication** (used in APIs, mobile apps).
  * **Introduce Token Authentication**:

    * Explain how token authentication works for stateless API interactions.
    * Discuss why token authentication is often preferred in APIs over session authentication.
  * **Demo**:

    * Install **`djangorestframework-simplejwt`** or **`rest_framework.authtoken`**.
    * Configure `settings.py` to use token authentication.
    * Show how to use the **TokenObtainPairView** and **TokenRefreshView** to manage token issuance and refreshing.
    * Demonstrate how to protect endpoints using token authentication.

### **00:40 - 01:00**: **Hands-On: Implement Token Authentication**

* **Objective**: Learners will implement token-based authentication in their DRF project.
* **Activities**:

  * **Task**: Instruct learners to implement **token authentication** in their **Product API**:

    1. Install the necessary authentication package (`djangorestframework-simplejwt`).
    2. Configure their project to use **token authentication**.
    3. Implement token generation views.
    4. Test the authentication by accessing protected endpoints with the generated token.
  * **Trainer Support**: Walk around and assist learners with common issues like missing packages or misconfigurations.

### **01:00 - 01:30**: **Permissions in DRF**

* **Objective**: Learn how to manage access control to your API using DRF’s permission system.
* **Activities**:

  * **Explain Permission Classes**:

    * Discuss built-in permissions like **IsAuthenticated**, **IsAdminUser**, **AllowAny**, and **IsAuthenticatedOrReadOnly**.
    * Emphasize the need for controlling who can read, write, or update data through the API.
  * **Custom Permissions**:

    * Introduce custom permissions by subclassing `BasePermission`.
    * Show an example of creating a custom permission to allow access only to the owner of an object.
    * Discuss how and why custom permissions can be useful in production systems.
  * **Demo**:

    * Show how to use permission classes in **ViewSets**.

### **01:30 - 02:00**: **Hands-On: Apply Permissions**

* **Objective**: Learners will implement permissions to control access to API endpoints.
* **Activities**:

  * **Task**: Instruct learners to apply **IsAuthenticated** and a **custom permission** to their **Product API**:

    1. Apply **IsAuthenticated** to ensure only authenticated users can access the product data.
    2. Create a **custom permission** (e.g., restrict update or delete operations to the product owner).
  * **Trainer Support**: Provide guidance on how to create custom permissions and troubleshoot issues related to access control.

### **02:00 - 02:10**: **Break**

* A short break for learners to refresh and ask questions about the material covered so far.

### **02:10 - 02:40**: **Deploying DRF API to Production**

* **Objective**: Learn the steps for deploying a Django REST Framework API to a production environment.
* **Activities**:

  * **Heroku Deployment**:

    * Discuss the steps involved in deploying a DRF API to **Heroku**, which is ideal for small projects and quick setups.
    * **Demo**:

      1. Install **Gunicorn** to serve the app in production.
      2. Create a `Procfile` to tell Heroku how to run the application.
      3. Use **Git** to deploy the app to Heroku.
  * **DigitalOcean Deployment**:

    * Briefly discuss how to set up a **DigitalOcean Droplet** and configure the server (e.g., installing Gunicorn, Nginx, PostgreSQL).
    * Emphasize the flexibility and control offered by **DigitalOcean** or similar VPS platforms for more complex deployments.

### **02:40 - 03:10**: **Hands-On: Deploy API**

* **Objective**: Learners will deploy their **Product API** to **Heroku** or **DigitalOcean**.
* **Activities**:

  * **Task**: Guide learners through the deployment steps:

    1. Set up the **Heroku app** (or **DigitalOcean Droplet**).
    2. Configure environment variables (e.g., `SECRET_KEY`, `DATABASE_URL`).
    3. Deploy the **Product API** to the chosen platform.
  * **Trainer Support**: Walk around and help learners with common deployment issues (e.g., environment variable setup, Heroku CLI).

### **03:10 - 03:30**: **Quiz & Review**

* **Objective**: Reinforce key concepts through a quiz.
* **Activities**:

  * **Administer Quiz**: A short 5-question quiz covering:

    1. The differences between **Session Authentication** and **Token Authentication**.
    2. How to apply **IsAuthenticated** and **IsAdminUser** permissions.
    3. Steps for deploying a Django app to **Heroku**.
  * **Review Answers**: Go through the quiz and discuss correct and incorrect answers to clarify any misunderstandings.

### **03:30 - 04:00**: **Wrap-Up & Q&A**

* **Objective**: Summarize the day’s learning and answer any final questions.
* **Activities**:

  * **Recap** the main points of the day: Authentication, Permissions, and Deployment.
  * Provide a **preview of Day 5**: Discuss **API Rate Limiting**, **Caching**, and **API Versioning**.
  * Open the floor for any final questions and offer additional resources for learners to explore on their own.

---

## **Materials & Resources**

* **Slides** on Authentication, Permissions, and Deployment.
* **Demo Code** for implementing Token Authentication, Permissions, and Deployment.
* **Heroku/DigitalOcean Setup Documentation** (links for learners to follow for deployment).
* **Quiz** to assess understanding at the end


of the session.

---

This **Lesson Plan** ensures that the session is well-structured and covers all necessary content in an engaging, interactive manner. The hands-on activities and real-world deployment tasks will help learners gain practical skills that they can apply immediately. 
