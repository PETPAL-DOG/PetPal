# PetPal

A Django website where people can browse and list pets, shop for pet accessories, chat with other users and pay online. Built as a 5th-semester group project.

## How it works

Users register or log in and can browse pet breeds and available pets. Sellers can list pets for sale or adoption. Buyers can add pets or accessories to a wishlist and cart, and the site processes their orders and payments. Admin users can manage pets, users, accessories and listings.

## Tech used

Python, Django, PostgreSQL, HTML, CSS, JavaScript, eSewa, Jazzmin

## How to run

1. Clone the project:
   ```bash
   git clone https://github.com/NKSMDR/PetPal.git
   cd PetPal
   ```
2. Create a virtual environment and install the required packages:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Create a `.env` file in the project root and fill in your database settings:
   ```env
   DB_NAME=
   DB_USER=
   DB_PASSWORD=
   DB_HOST=
   DB_PORT=
   ```
4. Set up the database and create an admin account:
   ```bash
   python manage.py migrate
   python manage.py createsuperuser
   ```
5. Start the server:
   ```bash
   python manage.py runserver
   ```

Open http://127.0.0.1:8000/ in your browser. The admin panel is at http://127.0.0.1:8000/admin/.

## Notes and limitations

- This is a local Django web app and needs PostgreSQL to run properly.
- The payment features would need real configuration before being used in production.
- Uploaded pet and accessory images are stored locally.
