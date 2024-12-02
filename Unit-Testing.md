# Testing Framework for ShopEasy
This page describes the testing framework implemented for ShopEasy, covering the purpose, scope, and implementation details of our unit and integration tests. The framework ensures high reliability, usability, and maintainability of the platform.

## Purpose of Testing
The primary goals of testing in ShopEasy are:

* To verify that all functionalities (e.g., product management, user authentication, and order processing) behave as expected.
* To ensure a smooth user experience across authenticated and unauthenticated flows.
* To identify and resolve bugs early in the development lifecycle.

## Testing Framework
We use Django's built-in testing framework, which is based on Python's _**unittest**_ module.

### Features of the Framework
* Automated tests for both views and business logic.
* Mock data for consistent and reproducible results.
* Separate testing for authenticated and unauthenticated access.
* Role-based testing for users and administrators.

## Test Cases Overview
### User Authentication
**1. Login:**
* Verify login functionality for both valid and invalid credentials.
* Ensure a successful login redirects users to the appropriate page.
**2. Logout:**
* Test the logout functionality, ensuring user sessions are terminated properly.
**3. Register:**
* Validate successful user registration with matching passwords.
* Test handling of mismatched passwords.

### Product Management
**1. Add Products:**
* Ensure only administrators can add new products.
* Verify all fields (e.g., name, price, category) are saved correctly in the database.
**2. Offers:**
* Test the application of discounts by admins.
* Verify updates in product pricing based on discounts.

### Cart and Order Management
**1. Add to Cart:**
* Validate adding items to the cart for authenticated users.
* Ensure appropriate error handling for unauthenticated users.
**2. Order Tracking:**
* Test viewing and managing order details.
* Ensure integration of transaction data with order details.

### General Views
**1. Homepage:**
* Verify the homepage displays categories, offers, and products correctly.
* Ensure visibility of personalized cart items for authenticated users.
**2. Contact Us:**
* Test the submission of queries through the contact form.
* Validate the storage of contact information in the database.


## Sample Test Implementation
### Login Test

```python
def test_login(self):
    response = self.client.post(reverse('login'), {'email': 'user@example.com', 'password': 'password'})
    self.assertEqual(response.status_code, 200)`
```

### Add Product as Admin

```python
def test_add_products_superuser(self):
    self.client.login(username='admin', password='password')
    response = self.client.post(reverse('add_products'), {
        'name': 'New Product',
        'price': 200,
        'description': 'New Description',
        'category': self.category.id,
        'discount': 20,
        "img": ""
    })
    self.assertEqual(response.status_code, 302)
    self.assertTrue(Products.objects.filter(name='New Product').exists())
```

## Testing Coverage
### Tested Modules
1. Authentication (Login, Logout, Register)
2. Product Management (Add/Edit/Delete Products, Offers)
3. Cart Operations (Add to Cart, Cart View)
4. General Pages (Home, Contact Us)
5. Role-Based Access Control (Admin vs User)

## How to Run Tests
Follow these steps to run the test suite:

1. Navigate to the project directory.
2. Run the Django test command:

``` bash
python manage.py test
```

3. Review the test results, including any failures or errors, in the console output.

## Conclusion
The testing framework for ShopEasy ensures a robust and bug-free user experience. It continuously evolves as new features are introduced, maintaining the reliability and performance of the platform.

For any queries or suggestions, feel free to raise an issue in this repository.