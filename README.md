# Django Custom User (Mobile Number as Login)

A reusable Django custom user implementation where **mobile number** is used as the primary authentication identifier instead of Django’s default `username`.

This repository is designed to act as a **base authentication foundation** for future Django projects that require user management — which applies to almost all modern web applications.

---

## Why Custom User?

Django’s default `User` model is built around a `username` field.  
In many real-world applications, especially in regions where mobile usage is dominant, **mobile number** is a more practical and user-friendly identifier.

This project demonstrates how to properly implement a custom user model **from the very beginning** of a Django project, which is the recommended best practice.

---

## Key Features

- Custom user model extending `AbstractBaseUser` and `PermissionsMixin`
- **Mobile number** used as the primary login field (`USERNAME_FIELD`)
- Custom `UserManager` with:
  - `create_user`
  - `create_superuser`
- Django admin panel integration
- Clean and minimal design focused on reusability
- Suitable as a starting point for:
  - OTP-based authentication
  - Email login
  - API authentication (DRF, JWT, etc.)

---

## Project Structure

```
django-custom-user/
├── accounts/
│   ├── admin.py
│   ├── apps.py
│   ├── managers.py
│   ├── models.py
│   └── tests.py
├── core/
│   ├── settings.py
│   └── urls.py
├── manage.py
└── README.md
```

---

## Technology Stack

- Python
- Django
- SQLite (for development)

---

## Setup Instructions

### 1. Clone the repository
```bash
git clone https://github.com/mclean98/django-custom-user.git
cd django-custom-user
```

---

### 2. Create and activate virtual environment

**Linux / macOS**
```bash
python -m venv venv
source venv/bin/activate
```

**Windows**
```bash
python -m venv venv
venv\Scripts\activate
```

---

### 3. Install dependencies
```bash
pip install django
```

---

### 4. Run migrations
```bash
python manage.py migrate
```

---

### 5. Create superuser
```bash
python manage.py createsuperuser
```

You will be prompted to enter a **mobile number** and password.

---

### 6. Run development server
```bash
python manage.py runserver
```

Access admin panel at:
```
http://127.0.0.1:8000/admin/
```

---

## Reusing This in Another Django Project

This project is intentionally structured to be reusable.

To use this custom user in another Django project:

1. Copy the `accounts` app into your new project
2. Add it to `INSTALLED_APPS`
   ```python
   INSTALLED_APPS = [
       ...
       'accounts',
   ]
   ```
3. Set the custom user model in `settings.py`
   ```python
   AUTH_USER_MODEL = 'accounts.CustomUser'
   ```
4. Run migrations
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

---

## Design Notes

- This project focuses only on **user identity and authentication basics**
- No application-specific business logic is included
- Additional features like OTP login, profiles, roles, or APIs should be built **on top of this base**, not inside the user model

---

## Intended Use

This repository is suitable for:
- Learning how custom users work in Django
- Acting as a starter template for new Django projects
- Demonstrating Django authentication knowledge in a portfolio

---

## License

This project is open for learning, experimentation, and reuse.
