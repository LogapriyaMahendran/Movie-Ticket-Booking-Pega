<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b1c5b4fd-6e14-477b-b2b8-26b30464f81b" />
# Movie Ticket Booking Management Application (Pega Platform)

## 📌 Overview
This project is an end-to-end **Movie Ticket Booking Management Application** developed using **Pega Infinity Platform**. The application automates the customer journey of searching for movies, selecting showtimes, booking seats, processing payment requests, and receiving digital confirmation tickets.

---

## 🚀 Key Features & Case Lifecycle Stages

### 1. Information Collection
* **Collect Customer Details:** Captures essential user information including Name, Email, and Phone Number.
* **Capture Movie Preferences:** Allows customers to select Movie Title, Show Date, Show Time, and Theater details.
* **Seat Selection:** Configures seat options and availability.

### 2. Payment Processing
* Verifies chosen payment methods.
* Processes booking charges and validates payment receipts.

### 3. Ticket Generation
* Generates unique booking identifiers and digital barcodes.
* Reserves selected theater seats and formats ticket details.

### 4. Booking Completion
* Updates system seat inventory.
* Records the booking transaction and sends final digital confirmations to the customer.

---

## 🛠️ Technical Stack
* **Low-Code Platform:** Pega App Studio / Dev Studio
* **Architecture:** Case Management, Data Objects (Movie, Show, Seat, Customer), Constellation UX Architecture
* **Version:** Pega Infinity '25.1

---

## 📦 How to Import into Pega

1. Download the `.zip` / `.rap` application bundle from this repository.
2. Log into your **Pega Deployment Environment**.
3. Go to **Configure > Application > Distribution > Import**.
4. Choose the downloaded `.zip` file and follow the import wizard.
5. Launch **App Studio** and run the **Movie Ticket Request** case type.

---

## 👤 Author
* **Developer:** Logapriya Mahendran
* **Platform/Track:** SkillWallet National Internship Program
