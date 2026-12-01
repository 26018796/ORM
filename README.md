# Ex02 Django ORM Web Application
## Date: 25/11/2026

## AIM
To develop a Django Application to store and retrieve data from a E-Commerce Website Database for Amazon or Flipkart using Object Relational Mapping(ORM).


## ENTITY RELATIONSHIP DIAGRAM



## DESIGN STEPS

### STEP 1:
Clone the problem from GitHub

### STEP 2:
Create a new app in Django project

### STEP 3:
Enter the code for admin.py and models.py

### STEP 4:
Execute Django admin and create details for 10 books

## PROGRAM
''' admin.py

from django.contrib import admin from .models import Restaurant, RestaurantAdmin

admin.site.register(Restaurant, RestaurantAdmin)

models.py

from django.db import models from django.contrib import admin

class Restaurant(models.Model): mid = models.IntegerField() mname = models.CharField(max_length=100) price = models.CharField(max_length=100) quantity = models.CharField(max_length=100) rating = models.FloatField()

class RestaurantAdmin(admin.ModelAdmin): list_display = ('mid', 'mname', 'price', 'quantity', 'rating') '''


## OUTPUT

<img width="1007" height="376" alt="Screenshot 2026-11-25 164923" src="https://github.com/user-attachments/assets/69a7f238-a09a-4caf-969b-556adb17b18e" />



## RESULT
Thus the program for creating E-commerce website database using ORM hass been executed successfully
