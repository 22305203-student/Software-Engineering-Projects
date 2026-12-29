# Lab 3: Use Case Diagrams

## Part 1: Online Bookstore

![Bookstore use case diagram](bookstore-usecase.png)

### Actors
- **Customer:** a visitor who browses books.
- **Registered Customer:** a customer with an account who can buy books.
- **Administrator:** manages books and orders.
- **Payment Gateway:** external service that processes payments.
- **Email System:** external service that delivers messages.

### Use Cases
- **Search Books:** finds books by title, author or genre.
- **Search by Title / Author / Genre:** specific ways of searching.
- **View Book Details:** shows price, description and reviews.
- **Log In:** verifies a registered customer's identity.
- **Add to Cart:** saves a book for purchase.
- **Place Order:** checks out the books in the cart.
- **Enter Shipping and Payment Info:** collects delivery and payment details.
- **Process Payment:** charges the customer through the payment gateway.
- **Send Order Confirmation:** emails a confirmation after successful payment.
- **Add Book:** adds a new book to the inventory.
- **Update Book Details:** changes a book's price or stock quantity.
- **Remove Book:** removes an out-of-print book.
- **View Orders:** shows customer orders.
- **Update Order Status:** marks an order as shipped or delivered.
- **Send Status Notification:** tells the customer that the order status changed.

## Part 2: Term Project - Smart Hospital Management System

![Hospital use case diagram](project-usecase.png)

### Actors
- **Patient:** books appointments, views records and pays bills.
- **Receptionist:** registers patients and books appointments.
- **Doctor:** views records, records diagnoses and writes prescriptions.
- **Lab Technician:** uploads lab results.
- **Pharmacist:** dispenses medicines.
- **Administrator:** manages staff and schedules.
- **Payment Gateway:** external service that processes payments.
- **Email System:** external service that delivers notifications.

### Use Cases
- **Register Patient:** creates a patient account.
- **Log In:** verifies the user's identity.
- **Book Appointment:** reserves a doctor visit.
- **Cancel Appointment:** cancels a doctor visit.
- **View Medical Records:** shows the patient's history and results.
- **Record Diagnosis:** saves the doctor's findings.
- **Write Prescription:** records the medicines ordered.
- **Request Lab Test:** optionally orders a test during diagnosis.
- **Upload Lab Result:** adds a result to the patient's record.
- **Dispense Medicine:** records medicines given to the patient.
- **Pay Bill:** pays for hospital services online.
- **Manage Staff and Schedules:** maintains staff accounts and working hours.
- **Send Notification:** emails the patient about appointments and results.
