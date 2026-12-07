# E-Commerce Store Management System

CP317B - Software Engineering  
Wilfrid Laurier University - Fall 2026  
Group 5

## Project Description

The E-Commerce Store Management System is a web application that allows customers to browse products, manage their shopping cart, place simulated orders and view their order history.

Administrators can add, edit and remove products, manage customer orders and update order statuses.

The project was developed using Python, Flask, SQLite, HTML and CSS.

## Team Members

| Name | Role |
|---|---|
| Kyle Fernandes | Product Owner / Group Leader |
| Trong Pham | Front-End Developer |
| Ryely Squires | Scrum Master / Back-End Developer |
| Zohaib Aamir | Testing / Support |

## Requirements

- Python 3
- Git
- Flask
- Pillow
- Web browser

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/KyleFernandes13/CP317B-Project-Group5.git
cd CP317B-Project-Group5
```

### 2. Install the required packages

```bash
python -m pip install -r requirements.txt
python -m pip install Pillow
```

### 3. Initialize the database

```bash
python database/init_db.py
```

This creates the database tables and test accounts.

### 4. Run the application

```bash
python app.py
```

Open the following address in your web browser:

http://127.0.0.1:5000

Sample products are added automatically when the application starts with a new database.

## Test Accounts

| Account | Email | Password |
|---|---|---|
| Customer | customer@test.com | password123 |
| Administrator | admin@test.com | admin123 |

These accounts are intended for local testing and demonstration only.

## Customer Features

- Log in and log out.
- Browse the product catalogue.
- View product images, prices and descriptions.
- Add products to the shopping cart.
- Update quantities and remove cart items.
- Complete simulated checkout.
- View order history and order details.
- Track order status.

## Administrator Features

- Access protected administrator pages.
- Add, edit and remove products.
- Manage product information and images.
- View customer orders.
- Update order statuses.
- Preserve historical order information when products are removed.

## Product Images

Product images are stored locally in the static/images folder.

A placeholder is displayed when a product image is unavailable.

If product images or image references need to be restored, stop the application and run:

```bash
python setup_product_images.py
```

Pillow must be installed before running this script.

## Project Structure

```text
CP317B-Project-Group5/
    app.py
    requirements.txt
    setup_product_images.py
    README.md
    database/
        init_db.py
        schema.sql
    static/
        css/
        images/
    templates/
```

## Testing

Manual testing was conducted throughout the three development
sprints to verify customer and administrator functionality.

Testing included login, product browsing, shopping cart
operations, simulated checkout, order tracking, administrator
product management and order status updates.

The final application was also tested before submission.

## Known Limitations

- Product search and filtering (UI-5) was deferred.
- Real payment processing is not supported.
- External shipping services are not included.
- Public account registration is not implemented.
- Automated unit testing is not included in the current version.
- The application is intended for local demonstration rather
  than commercial use.

## Final Project Status

The project was developed across two milestones and three sprints.

- Completed user stories: 13 of 14
- Completed story points: 45 of 48
- Deferred user story: UI-5 (Product Search and Filtering)

The completed system supports the main customer and administrator
workflows within the scope of the project.

## Repository

https://github.com/KyleFernandes13/CP317B-Project-Group5