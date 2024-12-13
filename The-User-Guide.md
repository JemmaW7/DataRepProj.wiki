
## Introduction
Furever, the Pet Adoption App! This app allows users to browse, add, edit, and adopt pets. It connects to a backend server that stores pet data in a MongoDB database. The app is built using React on the front-end and Express with MongoDB on the back-end.


---

## Features

### 1. **View Pet Listings**
   - The pets page displays a list of available pets for adoption.
   - Here you can see information about them displayed in card format.
   - You can edit details or adopt the pet.


### 2. **Search function**
   - You can filter pets by their **name** or **breed** using the search bar at the top.
   - Pets are displayed with key details like:
     - Pet Name
     - Breed
     - Age
     - Image

### 3. **Add a New Pet for Adoption**
   - To add a new pet, go to the "Add Pet" page and fill in the following details:
     - **Pet Name**: The name of the pet.
     - **Breed**: The breed of the pet.
     - **Age**: The age of the pet.
     - **Image**: A URL for the pet’s image.
   - Once the form is submitted, the pet will be added to the list of pets available for adoption.

### 4. **Edit Pet Details**
   - To edit a pet's details, click on the "Change details" button located on the pet’s page.
   - Modify the fields you want to update (name, breed, age, image), and click **Save Changes** to update the information.

### 5. **Adopt a Pet**
   - To adopt a pet, click the **Adopted** button. This will remove the pet from the list of available pets.

### 6. **Random Pet Carousel**
   - On the homepage, a carousel shows 3 randomly selected pets available for adoption. It displays their name, breed, and image.
   

---

## Setup Instructions

### Prerequisites:
   - **Node.js** installed on your system.
   - **MongoDB** for the database (local or MongoDB Atlas for cloud storage).

### 1. **Clone the Repository**
   ```bash
   git clone https://github.com/yourusername/pet-adoption-app.git
   ```

### 2. **Install Dependencies**
   In the project directory, install the front-end and back-end dependencies:

   - **Frontend (React)**:
     ```bash
     cd frontend
     npm install
     ```

   - **Backend (Express & MongoDB)**:
     ```bash
     cd backend
     npm install
     ```

### 3. **Start the Backend Server**
   Start the server using:
   ```bash
   node server.js
   ```
   This will run the Express server on `http://localhost:4000`.

### 4. **Start the Frontend**
   In the `frontend` directory, run the React development server:
   ```bash
   npm start
   ```
   The React app will be accessible at `http://localhost:3000`.

### 5. **Database Setup**
   Ensure that you have a MongoDB database running locally or use **MongoDB Atlas** for cloud storage. 
   Update the database connection URL in the `backend/server.js` file to match your database setup.

---

## Troubleshooting

### 1. **Page Not Loading**
   - Ensure both the backend and frontend servers are running. 
   - Check that the MongoDB database is connected properly by verifying the connection string.

### 2. **Pet Not Added/Updated**
   - Ensure that the pet's information (name, breed, age, image) is correctly entered in the form.
   - Check the backend server logs for any errors during the API request.

---


### How do I delete a pet from the database?
   - To remove a pet, click the **Adopted** button, which will delete the pet from the available list.

### How do I reset the app's data?
   - You can manually delete all pets from the MongoDB database using MongoDB's shell or by connecting to MongoDB Atlas.

---

## Conclusion
This guide has provided an overview of how to use the Pet Adoption App, from viewing pet listings to adding and managing pet data. I hope you enjoy using the app and helping pets find new homes!
