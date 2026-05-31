# 📝 Firebase Notes App

A Flutter-based Notes Application that allows users to securely create an account, log in, and manage their personal notes using Firebase. The project integrates Firebase Authentication for user login and registration, and Cloud Firestore for storing, updating, retrieving, searching, and deleting notes in real time.

This project demonstrates complete CRUD (Create, Read, Update, Delete) operations using Firestore while providing a clean and responsive user interface.

---

## ✨ Features

* Firebase Authentication
* User Registration & Login
* Cloud Firestore Integration
* Create Notes
* Read Notes in Real Time
* Update Existing Notes
* Delete Notes
* Search & Filter Notes
* Responsive Flutter UI
* Real-Time Database Synchronization

---

## 🔥 Firebase Services Used

### Firebase Authentication

Used to securely register new users and allow existing users to log into the application.

### Cloud Firestore

Used as the database for storing, retrieving, updating, and deleting notes in real time.

---

## 📱 App Screens

### 🔐 Registration Screen

New users can create an account using Firebase Authentication. User credentials are securely managed by Firebase, allowing seamless account creation and authentication.

<p align="center">
  <img src="images/img1.png" width="300">
</p>

---

### 🔑 Login Screen

Existing users can log into their accounts using Firebase Authentication. Once authenticated, users gain access to their personal notes stored in Firestore.

<p align="center">
  <img src="images/img2.png" width="300">
</p>

---

### 🏠 Notes Home Screen

The main dashboard of the application where users can view all their saved notes. The screen includes a search bar for filtering notes, options to create new notes, and actions to edit or delete existing notes.

<p align="center">
  <img src="images/img3.png" width="300">
</p>

---

### ➕ Create Note

When users click the Create button, a dialog box appears allowing them to enter note details. Once submitted, the note is instantly stored in Cloud Firestore.

The second image shows the newly created note successfully stored inside Firestore.

<p align="center">
  <img src="images/img4.png" width="250">
  <img src="images/img5.png" width="350">
</p>

---

### ✏️ Edit Note

Users can modify any existing note through an edit dialog. After updating the content, the changes are immediately reflected in Cloud Firestore.

The second image demonstrates the updated note inside Firestore.

<p align="center">
  <img src="images/img6.png" width="250">
  <img src="images/img7.png" width="350">
</p>

---

### 🗑️ Delete Note

When a user attempts to remove a note, a confirmation dialog is displayed before deletion. Once confirmed, the note is removed both from the application and from Firestore.

<p align="center">
  <img src="images/img8.png" width="300">
</p>

---

### 🔍 Search & Filter Notes

The search functionality allows users to quickly find specific notes. As text is entered into the search field, the notes list updates dynamically to display only matching results.

<p align="center">
  <img src="images/img9.png" width="300">
</p>

---

## 🛠️ Tech Stack

* Flutter
* Dart
* Firebase Authentication
* Cloud Firestore
* Material Design

---

## 🎯 Key Concepts Demonstrated

* Firebase Integration
* User Authentication
* Firestore Database Operations
* CRUD Functionality
* Real-Time Data Synchronization
* Search & Filtering
* Dialog & Alert Management
* State Management
* Flutter UI Development
* Responsive Design

---

## 🚀 Future Improvements

* Note Categories
* Rich Text Notes
* Cloud Backup
* User Profile Management
* Note Sharing
* Dark Mode Support
* Note Attachments
* Offline Synchronization
