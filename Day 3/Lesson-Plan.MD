# **Lesson Plan: Day 3 - Viewsets, Routers, and Testing DRF APIs**

### **Objectives for the Day:**

By the end of the day, learners will:

1. Understand how to use **viewsets** to simplify CRUD operations in DRF.
2. Learn how to use **routers** to automate URL routing for viewsets.
3. Be able to write **unit and integration tests** for DRF APIs to ensure correctness and reliability.

---

### **Time Breakdown & Activities**

| **Time**  | **Activity**                                  | **Details**                                                                                              | **Materials**                   |
| --------- | --------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------- |
| **00:00** | **Welcome and Introduction**                  | Introduce the objectives of the day and a quick recap of the previous days.                              | Slides, Instructor Introduction |
| **00:10** | **Introduction to Viewsets**                  | Introduce the concept of **viewsets** and their benefits in DRF. Provide examples.                       | Slide on Viewsets               |
| **00:30** | **Converting API Views to Viewsets**          | Demonstrate converting a regular API view to a `ModelViewSet` and explain the benefits.                  | Code walkthrough, Demo Code     |
| **00:50** | **Activity: Convert Product API to Viewsets** | Learners will convert their own **Product API views** to use `ModelViewSet`. Provide assistance.         | Laptop, DRF Setup               |
| **01:20** | **Break**                                     | A short break to refresh.                                                                                |                                 |
| **01:30** | **Introduction to Routers**                   | Explain how **routers** automate URL routing for viewsets. Demonstrate the use of `DefaultRouter`.       | Slide on Routers                |
| **01:50** | **Setting Up Routers in DRF**                 | Walk through the process of setting up a `DefaultRouter` to automatically generate routes for viewsets.  | Code walkthrough, Demo Code     |
| **02:10** | **Activity: Set Up Routers in Product API**   | Learners will set up **routers** in their **Product API** to simplify URL routing.                       | Laptop, DRF Setup               |
| **02:30** | **Introduction to Testing DRF APIs**          | Introduce the importance of testing DRF APIs and how to write tests using **APIClient**.                 | Slide on Testing DRF APIs       |
| **02:50** | **Writing Unit Tests for DRF APIs**           | Demonstrate how to write unit tests for CRUD operations using Django’s `TestCase` class and `APIClient`. | Code walkthrough, Demo Code     |
| **03:10** | **Activity: Write Tests for Product API**     | Learners will write unit tests for their **Product API** to verify the functionality of CRUD operations. | Laptop, DRF Setup               |
| **03:30** | **Review and Q&A**                            | Review key concepts from the day. Address any questions from learners.                                   | Slide, Interactive Q&A          |
| **03:50** | **Quiz and Wrap-Up**                          | Administer a short quiz to assess learners' understanding of the day's topics. Summarize the next steps. | Quiz, Instructor Summary        |

---

### **Detailed Lesson Breakdown**

---

#### **0. Welcome and Introduction (10 minutes)**

* **Objective**: Set expectations for the day and provide a quick recap of previous lessons.
* **Activities**:

  * Briefly review **Day 1 and Day 2** topics (CRUD operations, authentication, permissions, and serializers).
  * Outline the goals for Day 3: learning **viewsets**, **routers**, and **testing DRF APIs**.
* **Resources**:

  * Welcome Slide
  * High-level agenda for the day.

---

#### **1. Introduction to Viewsets (20 minutes)**

* **Objective**: Introduce the concept of **viewsets** and explain how they simplify the DRF code.
* **Key Points**:

  * A **viewset** is a DRF class that automatically provides the **list**, **create**, **retrieve**, **update**, and **destroy** operations for a model.
  * The benefits of using viewsets: less boilerplate code, standardized actions, and improved maintainability.
  * Introduce **ModelViewSet** (full CRUD) vs **ReadOnlyModelViewSet** (read-only).
* **Activities**:

  * Discuss the theory behind **viewsets**.
  * Show an example of a **ModelViewSet** and explain its structure.
* **Resources**:

  * Slide on **Viewsets** in DRF.
  * Code demo converting a standard view to a **ModelViewSet**.

---

#### **2. Converting API Views to Viewsets (30 minutes)**

* **Objective**: Walk learners through converting their API views to use **viewsets**.
* **Activities**:

  * Demo how to create a `ProductViewSet` for a `Product` model.
  * Show how CRUD operations are handled automatically by `ModelViewSet`.
* **Resources**:

  * Code Demo: Show how `ProductList` and `ProductDetail` views can be simplified using a `ModelViewSet`.

---

#### **3. Activity: Convert Product API to Viewsets (30 minutes)**

* **Objective**: Learners convert their **Product API views** to **viewsets**.
* **Instructions**:

  * Learners will replace individual views with a **ProductViewSet**.
  * Provide guidance and assist learners as needed.
* **Resources**:

  * DRF setup code.
  * Instructor assistance during the activity.

---

#### **4. Break (10 minutes)**

* Give learners a chance to refresh and stretch.

---

#### **5. Introduction to Routers (20 minutes)**

* **Objective**: Introduce **routers** in DRF and explain how they automate URL routing for viewsets.
* **Key Points**:

  * Routers eliminate the need for manually defining routes for each CRUD action.
  * Use of `DefaultRouter` and `SimpleRouter` to automatically generate routes for viewsets.
* **Activities**:

  * Demonstrate how to set up a `DefaultRouter` and register the `ProductViewSet`.
* **Resources**:

  * Slide on **Routers in DRF**.
  * Code Demo on setting up the router.

---

#### **6. Setting Up Routers in DRF (20 minutes)**

* **Objective**: Walk learners through setting up **routers** in their DRF project to automatically route viewsets.
* **Activities**:

  * Show how to register `ProductViewSet` with `DefaultRouter` in `urls.py`.
  * Explain the routes generated for list, create, retrieve, update, and delete.
* **Resources**:

  * Code Demo on setting up the router in `urls.py`.

---

#### **7. Activity: Set Up Routers in Product API (20 minutes)**

* **Objective**: Learners will configure routers in their **Product API** to automatically handle URL routing.
* **Instructions**:

  * Learners will replace the manual URLs with a **DefaultRouter** for the `ProductViewSet`.
  * Guide learners through the process and ensure that the API routes work as expected.
* **Resources**:

  * DRF setup code.
  * Instructor assistance during the activity.

---

#### **8. Introduction to Testing DRF APIs (20 minutes)**

* **Objective**: Introduce the importance of testing DRF APIs and how to use **APIClient** for writing tests.
* **Key Points**:

  * The importance of writing unit tests and integration tests for APIs.
  * Overview of the **TestCase** class and the **APIClient** for testing DRF views.
* **Activities**:

  * Walkthrough of how to write tests for CRUD operations using `APIClient`.
* **Resources**:

  * Slide on **Testing DRF APIs**.
  * Code Demo on writing simple unit tests.

---

#### **9. Writing Unit Tests for DRF APIs (30 minutes)**

* **Objective**: Teach learners how to write **unit tests** for their DRF APIs using Django's `TestCase` class.
* **Activities**:

  * Demonstrate how to test the **Product API** for listing, creating, updating, and deleting products using `APIClient`.
  * Walk learners through creating a test file and running their tests.
* **Resources**:

  * Code Demo on writing tests for the **Product API**.

---

#### **10. Activity: Write Tests for Product API (30 minutes)**

* **Objective**: Learners will write their own unit tests to verify that their **Product API** works correctly.
* **Instructions**:

  * Learners will write tests for CRUD operations.
  * Provide guidance on using `APIClient` and `TestCase`.
* **Resources**:

  * DRF setup code.
  * Instructor assistance during the activity.

---

#### **11. Review and Q&A (20 minutes)**

* **Objective**: Review key concepts and address any learner questions.
* **Activities**:

  * Go over major takeaways from the session: **viewsets**, **routers**, and **testing DRF APIs**.
  * Answer any outstanding questions from learners.

---

#### **12. Quiz and Wrap-Up (20 minutes)**

* **Objective**: Test learners' knowledge with a short quiz, then preview the topics for Day


4.

* **Activities**:

  * Administer a quiz to assess understanding of **viewsets**, **routers**, and **testing DRF APIs**.
  * Briefly discuss the agenda for **Day 4**.
  * Collect feedback from learners about the day's session.

---

### **Materials and Resources**

* **Slides**: For introducing viewsets, routers, and testing.
* **Code Examples**: Ready-to-use code for **viewsets**, **routers**, and **unit tests**.
* **Laptop Setup**: Ensure learners have the correct environment set up to work on the exercises.
* **Quiz**: Prepared quiz questions to assess learners’ understanding of the day’s content.

---

This **Lesson Plan** is designed to be comprehensive, ensuring learners gain a solid understanding of **viewsets**, **routers**, and **testing DRF APIs** in a hands-on manner. 