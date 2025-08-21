<div align="center">
<h1 align="center">Python Django Blog Website</h1>
A Blog application in Django that contains all the features of a Blog site such as user login/register, creating blog posts with title, description and image, along with options to edit or delete posts.
</div>

<br />

## 📃 Description

This Blog Application is built with Django and provides an interactive UI where users can view posts created by others. It includes an admin panel to manage users and blog posts.

<br>

## ✨ Features 

- **Manage Blog** – CRUD operations: add, edit, delete blog posts.  
- **User Authentication** – Secure login & registration system.  
- **Admin Panel** – Manage all users and blog posts.  
- **Media Support** – Upload and display images in posts.  
- **Responsive Templates** – Built using HTML, CSS, JavaScript.  

<br>

## 🚀 Setup / Installation Requirements

1. Clone the repository:  
   ```bash
   git clone https://github.com/fardin-limbadiya/Blog-Application.git
   cd Blog-Application


2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   venv\Scripts\activate   # For Windows
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Apply migrations:

   ```bash
   python manage.py migrate
   ```

5. Create a superuser (for admin access):

   ```bash
   python manage.py createsuperuser
   ```

6. Run the development server:

   ```bash
   python manage.py runserver
   ```

Now open `http://127.0.0.1:8000/` in your browser.

<br>

## 🛠 Built With

* **Python** (Django Framework)
* **HTML, CSS, JavaScript** (Frontend)
* **SQLite / Any Database supported by Django**

<br>
