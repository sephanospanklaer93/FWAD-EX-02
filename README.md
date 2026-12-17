EX-02  ORM Web Application
AIM

To develop a Django Application to store and retrieve data from a Course Registration Database using ORM.

DESIGN STEPS

STEP 1:
Clone the problem from GitHub

STEP 2:
Create a new app in Django project

STEP 3:
Enter the code for admin.py and models.py

STEP 4:
Detect changes and create migration files that describe how to modify the database schema

STEP 5:
Execute the migration files and update the database schema to match your Django models

STEP 6:
Create a superuser with full access rights to all models and data through the admin interface.

STEP 7:
Apply the migration files of the created app to the database

STEP 8:
Execute Django admin using localhost and create details for 10 entries

PROGRAM:
```
models.py
from django.db import models
from django.contrib import admin
class User(models.Model):
    Number = models.IntegerField(primary_key=True)
    Name = models.CharField(max_length=100)
    Email = models.EmailField()
    Address = models.TextField()
    City = models.CharField(max_length=50)
    Pincode = models.IntegerField()
    Password = models.CharField(max_length=100)

class UserAdmin(admin.ModelAdmin):
    list_display= ["Number","Name","Email","Address","City","Pincode","Password"]

admin.py
from django.contrib import admin
from .models import User,UserAdmin
admin.site.register(User,UserAdmin)
```
OUTPUT:

<img width="1446" height="640" alt="image" src="https://github.com/user-attachments/assets/67d5e332-2133-4601-a6ba-33afb4e01897" />

RESULT

Thus, the program for creating a Course Registration Database  using ORM has been executed successfully.
