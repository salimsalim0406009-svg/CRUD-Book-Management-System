# CRUD-Book-Management-System
# Exercise: Django MVT – CRUD Operations
# Title: Book Management System
## Register No:26018196
## Date:05-12-26

**Title:** Book Management System

**Aim:** To develop a simple Book Management System using Django MVT architecture and perform CRUD operations using Django ORM.

**Problem Statement:**

Create a Django web application to manage book details. The application should allow users to add, view, update, and delete book records.

**Model Details:**

Create a `Book` model with the following fields:

1. `title` – CharField
2. `author` – CharField
3. `price` – IntegerField

**Tasks to Perform:**

1. Create a Django project and an application.
2. Define the `Book` model and perform database migrations.
3. Implement the Create operation to add new book details.
4. Implement the Read operation to display all books.
5. Implement the Update operation to modify a book's price.
6. Implement the Delete operation to remove a book record.
7. Configure URL routing and create the required HTML templates.
8. Test all CRUD operations in the browser.
 ## Source Code:

 ```python
from django.db import models


class Book(models.Model):
    title = models.CharField(max_length=200)
    author = models.CharField(max_length=200)
    price = models.IntegerField()

    def __str__(self):
        return self.title
```
## Output:
<img width="1253" height="567" alt="crud  12345" src="https://github.com/user-attachments/assets/d949bad7-c6e1-4982-9354-2775ea15243a" />
<img width="1257" height="516" alt="crud 1234" src="https://github.com/user-attachments/assets/21d506a8-afbe-4db5-8d56-0399d5fd4df9" />
<img width="1235" height="475" alt="crud 1234567" src="https://github.com/user-attachments/assets/8d85aea7-c56d-4210-8e5d-fb2338540b1b" />
<img width="1231" height="552" alt="crud 123456" src="https://github.com/user-attachments/assets/65884057-e6a2-4e01-85f0-f850ad272ae1" />


**Expected Result:**

A working Django MVT application that performs Create, Read, Update, and Delete operations on book records using Django ORM.
