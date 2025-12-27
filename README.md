# Django Blog Web Application

A Django-based web application for creating, viewing, and managing blog posts.  
Users can register, log in, create their own blogs, edit or delete them, and browse posts published by other users.

---

## Features

### Blog Management
- Create, read, update, and delete (CRUD) blog posts
- Only authors can edit or delete their own blogs
- Pagination for improved readability
- Search blogs by title or description
- Filter blogs by date range

### User Authentication
- Secure user registration and login
- Logout functionality
- Password recovery using email (SMTP)

### Contact Page
- Users can send messages directly to the admin through a contact form

---

## Tech Stack
- **Backend**: Python, Django
- **Frontend**: HTML, CSS, Bootstrap
- **Database**: SQLite
- **Authentication**: Django built-in auth system
- **Email Service**: SMTP
- **Version Control**: Git, GitHub

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Gsrikamal/the_blog.git
   cd the_blog

2. Create and activate a virtual environment:
   python -m venv venv
   venv\Scripts\activate

3. Install dependencies:
   pip install -r requirements.txt

4. Apply migrations:
   python manage.py makemigrations
   python manage.py migrate

5. Run the development server:
   python manage.py runserver

6. Open in browser:
   http://127.0.0.1:8000/

   ## Usage

### Creating and Managing Blogs
- Users can register and log in to their accounts.
- After logging in, users can create new blog posts.
- Authors can edit or delete only their own blog posts.

### Viewing Blogs
- Users can browse and read blogs created by other users.
- Edit and delete permissions are restricted to the blog owner.

### Searching and Filtering
- Blogs can be searched using keywords from the title or description.
- Users can filter blogs by selecting a start date and end date.

### Password Recovery
- Users can reset their password using the “Forgot Password” option.
- Password reset instructions are sent to the registered email address.

### Contact Page
- Users can submit queries or messages using the contact form.
- Messages are sent to the admin via email.

---

## Technologies Used

- **Backend**: Python, Django  
- **Frontend**: HTML, CSS, Bootstrap (Django Templates)  
- **Database**: SQLite  
- **Authentication**: Django built-in authentication system  
- **Email Service**: SMTP  
- **Version Control**: Git, GitHub  

---

## SMTP Email Configuration

To enable email features such as password recovery and contact messages:

```python
EMAIL_BACKEND = 'django.core.mail.backends.smtp.EmailBackend'
EMAIL_HOST = 'smtp.gmail.com'
EMAIL_PORT = 587
EMAIL_USE_TLS = True
EMAIL_HOST_USER = '<your-email@example.com>'
EMAIL_HOST_PASSWORD = '<your-app-password>'

## Notes

This project was developed as a learning and portfolio project.  
The base structure was inspired by open-source Django blog applications and further customized with personal branding, local data, and documentation.

---

## Author

Developed and maintained by **Gsrikamal**  
GitHub: https://github.com/Gsrikamal





  