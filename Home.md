1. Created Virtual Environment inside the TO DO App folder

![Screenshot (240)](https://user-images.githubusercontent.com/54612462/97068657-6e912280-157e-11eb-83dc-a964cea43848.png)


2. Installed Django using Terminal

![Screenshot (241)](https://user-images.githubusercontent.com/54612462/97068650-6c2ec880-157e-11eb-8dba-77b313e0ffbb.png)


3. Run TO DO App 

![Screenshot (242)](https://user-images.githubusercontent.com/54612462/97068651-6cc75f00-157e-11eb-8502-2730b2aee385.png)


4. Created Superuser

![Screenshot (243)](https://user-images.githubusercontent.com/54612462/97068653-6df88c00-157e-11eb-8e0d-08b73da1d381.png)


5. Run the App on local server

![Screenshot (245)](https://user-images.githubusercontent.com/54612462/97068655-6e912280-157e-11eb-908f-12b37e3b4f7d.png)


6. To Do App on local server

![Screenshot (244)](https://user-images.githubusercontent.com/54612462/97068654-6df88c00-157e-11eb-9651-9973f564d4e6.png)


* How to run Django App (Step By Step)
1. Activate virtualenv: "C:/Users/Student/Desktop/DjangoApp/djangoapp/Scripts/activate.bat"
2. Cmd command: pip install django
3. Create Project: django-admin startproject todo
                * Open todo folder in vscode > settings.py 
                * In cmd: cd todo > python manage.py runserver
4. Migrate database & create user:
                * For database(sqlite): In cmd : python manage.py migrate
                * Cmd: python manage.py createsuperuser
                * Again: python manage.py runserver
5. Create app:
                * python manage.py startapp tasks
                * Add tasks to settings.py in installedapp
6. URL Routing:
                * In app, views.py > return HttpResponse by making index function
                * Make urls.py file (tasks) > urlpatterns list
7. Templates: Tasks > template > tasks > list.html
8. Create model > task >> Models.py > class task
                * In cmd > python manage.py makemigrations > then python manage.py migrate
                * python manage.py runserver
                * Admin.py > register task model
9. Render data (Tasks) in template
10. Model form > forms.py
11. Create item
12. Update item
13. Delete item
14. Cross out complete items
15. Style template