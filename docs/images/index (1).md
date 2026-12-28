# Lab 2: Gantt Chart and Project Schedule

## Part 2: Sample Gantt Chart

### Lab 2 – Gantt Chart Timeline
![Lab 2 Gantt Timeline](docs/images/lab2-chart.png.png)

### Lab 2 – Task Table
![Lab 2 Task Table](docs/images/lab2-table.png.png)

---

# Lab 3: Resource Allocation and Project Planning

## Part 1: Sample Gantt Chart with Resource Assignments

### Part 1 – Gantt Chart Timeline
![Lab 3 Part 1 Gantt Timeline](docs/images/lab3-part1-chart.png.png)

### Part 1 – Task and Resource Table
![Lab 3 Part 1 Resource Table](docs/images/lab3-part1-table.png.png)

**Resource Allocation Explanation:**
- **Alex Chen (Project Manager):** Requirements gathering, use case analysis, UAT, documentation.
- **Jamie Lee (Lead Developer/Backend):** System architecture, database design, backend development, API integration, bug fixing.
- **Taylor Smith (Frontend Developer):** UI/UX prototyping, frontend development, API integration.
- **Morgan Brown (QA/Tester):** Unit/integration testing, UAT, bug fixing.
- **Casey Johnson (DevOps/Support):** Environment setup, deployment preparation, final deployment, documentation.

---

## Part 2: Term Project Plan and Gantt Chart

### Part 2 – Term Project Gantt Timeline
![Lab 3 Part 2 Gantt Timeline](docs/images/lab3-part2-chart.png.png)

### Part 2 – Term Project Task and Resource Table
![Lab 3 Part 2 Resource Table](docs/images/lab3-part2-table.png.png)

**Project Plan Description & Assumptions:**
This Gantt chart outlines our term project plan across requirements, design, implementation, testing, and documentation/deployment. We assume frontend and backend development run in parallel after architecture, wireframes, and repository setup are complete.

**Team Roles:**
- **Alex Chen:** Project Manager – user stories, UAT, documentation
- **Jamie Lee:** Lead Developer/Backend – architecture, database, backend API
- **Taylor Smith:** Frontend Developer – wireframes, frontend UI
- **Morgan Brown:** QA/Tester – testing, UAT, bug fixing
- **Casey Johnson:** DevOps/Support – GitHub setup, deployment, documentation

---

# Lab 3: Use Case Diagrams

## Part 1: Online Bookstore System

![Use case diagram of the Online Bookstore System](docs/images/bookstore-use-case.png)

### Actors
- **Customer:** A visitor who searches and views books.
- **Registered Customer:** A type of Customer with an account who can log in, use the cart and place orders.
- **Administrator:** A staff member who manages inventory and order status.
- **Payment Gateway (external):** A system that processes payments.
- **Email System (external):** A system that delivers emails to customers.

### Use Cases
- **Search Books:** Find books by title, author or genre.
- **View Book Details:** See a book's price, description and reviews.
- **Add to Cart:** Put a selected book in the shopping cart.
- **Login:** Sign in to an account. It extends Place Order when the customer is not already logged in.
- **Place Order:** Check out the cart and provide shipping and payment information.
- **Process Payment:** Charge the customer through the Payment Gateway.
- **Send Order Confirmation:** Email a confirmation after successful payment.
- **Manage Inventory:** Add, update or remove books, including price and stock quantity.
- **Manage Order Status:** View and update an order, for example to shipped or delivered.
- **Send Status Notification:** Notify the customer when an order status changes.

## Part 2: Term Project - Library Management System

![Use case diagram of the Library Management System](docs/images/library-use-case.png)

### Actors
- **Student:** A library member who searches, borrows and returns books.
- **Librarian:** A staff member who manages books and checks what is borrowed.
- **Email System (external):** A system that delivers reminder emails to students.

### Use Cases
- **Search Books:** Find books by title or author.
- **View Book Details:** See information about a selected book.
- **Log In:** Sign in to an account. It extends Borrow Book when the student is not already logged in.
- **Borrow Book:** Take an available book on loan.
- **Check Availability:** Confirm that a copy is free. Borrow Book always includes this.
- **Return Book:** Record that a borrowed book has been returned.
- **Manage Books:** Add, edit or remove books.
- **View Borrowed Books:** See which books are on loan and when they are due.
- **Send Due Date Reminder:** Email a student before a book is due.
