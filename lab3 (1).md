<a id="top"></a>

<div align="center">

<h1>🎯 Use Case Diagrams</h1>
<h3>CMPE314 – Software Engineering · Lab 3</h3>

<img src="https://img.shields.io/badge/Sample-Online%20Bookstore-1f6feb?style=for-the-badge" alt="Sample: Online Bookstore">
<img src="https://img.shields.io/badge/Term%20Project-Smart%20Hospital-2ea44f?style=for-the-badge" alt="Term project: Smart Hospital">

<p><i>Who uses each system, and what can they do?</i></p>

</div>

---

<table>
  <tr>
    <th width="50%">📚 Online Bookstore</th>
    <th width="50%">🏥 Smart Hospital (Term Project)</th>
  </tr>
  <tr>
    <td align="center" valign="top"><a href="bookstore-usecase.png"><img src="bookstore-usecase.png" alt="Bookstore use case diagram" width="100%"></a></td>
    <td align="center" valign="top"><a href="project-usecase.png"><img src="project-usecase.png" alt="Hospital use case diagram" width="100%"></a></td>
  </tr>
  <tr>
    <td>Customers browse and buy books. Administrators manage books and orders.</td>
    <td>Patients book appointments and pay bills. Staff manage records, lab results and medicines.</td>
  </tr>
</table>

🔍 *Click a diagram to see it in full size.*

---

## 📚 Online Bookstore

<details markdown="1">
<summary><b>👤 Actors</b> (click to open)</summary>

| Actor | Who they are |
|---|---|
| 🛒 **Customer** | Browses books |
| ⭐ **Registered Customer** | A customer with an account who can buy |
| 🛠️ **Administrator** | Manages books and orders |
| 💳 **Payment Gateway** | External payment service |
| 📧 **Email System** | External email service |

</details>

<details markdown="1">
<summary><b>⚙️ Use Cases</b> (click to open)</summary>

| Use case | Purpose |
|---|---|
| **Search Books** | Find books by title, author or genre |
| **Search by Title / Author / Genre** | Specific types of search |
| **View Book Details** | See price, description and reviews |
| **Log In** | Verify the customer's identity |
| **Add to Cart** | Save a book to buy |
| **Place Order** | Check out the cart |
| **Enter Shipping and Payment Info** | Give delivery and payment details |
| **Process Payment** | Charge the customer |
| **Send Order Confirmation** | Email the order confirmation |
| **Add Book** | Add a new book |
| **Update Book Details** | Change price or stock |
| **Remove Book** | Remove an out-of-print book |
| **View Orders** | See customer orders |
| **Update Order Status** | Mark as shipped or delivered |
| **Send Status Notification** | Tell the customer about status changes |

</details>

---

## 🏥 Smart Hospital Management System

<details markdown="1">
<summary><b>👤 Actors</b> (click to open)</summary>

| Actor | Who they are |
|---|---|
| 🧑 **Patient** | Books appointments, views records, pays bills |
| 🛎️ **Receptionist** | Registers patients and books appointments |
| 🩺 **Doctor** | Diagnoses and prescribes |
| 🔬 **Lab Technician** | Uploads lab results |
| 💊 **Pharmacist** | Gives out medicines |
| 🛠️ **Administrator** | Manages staff and schedules |
| 💳 **Payment Gateway** | External payment service |
| 📧 **Email System** | External email service |

</details>

<details markdown="1">
<summary><b>⚙️ Use Cases</b> (click to open)</summary>

| Use case | Purpose |
|---|---|
| **Register Patient** | Create a patient account |
| **Log In** | Verify the user's identity |
| **Book Appointment** | Reserve a doctor visit |
| **Cancel Appointment** | Cancel a doctor visit |
| **View Medical Records** | See patient history and results |
| **Record Diagnosis** | Save the doctor's findings |
| **Write Prescription** | Record ordered medicines |
| **Request Lab Test** | Order a test if needed |
| **Upload Lab Result** | Add a result to the record |
| **Dispense Medicine** | Record medicines given |
| **Pay Bill** | Pay for hospital services |
| **Manage Staff and Schedules** | Manage staff accounts and hours |
| **Send Notification** | Email the patient |

</details>

---

<div align="center">

<a href="#top">⬆️ Back to top</a>

</div>
