## Enabling default Admin Site##  

./manage.py createsuperuser

##Adding classes to the admin site##  
Create a file called admin.py inside the App
register your classes with admin.site.register(_ClassName_)  

##Optional Model fields##

By default, all fields are mandatory.  You can make a field optional by using blank = True when creating the field
for date and time you also need to set null = True  
Blank means an empty string and Null is nothing

##Admin customization##

previous changes, like optional fields, are model level changes.  However, django admin has its own customizations  
These options live in ModelAdmin classes

