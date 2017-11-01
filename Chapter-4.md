## Models##

models represent the database structure

Classes = db table
class attribute = table column

## Models API ##

_Class_.objects.all() = returns all publishers from the database

CreateObject = _Class_.objects.create()  /  This creates an object and saves directly to database in one command  
CreateObject = _Class_()  / Creates object but does not save
FilterDb = _Class_.objects.filter()  = This returns a queryset.  Useful for returning more than one
FilterDb = _Class_.objects.get() = returns single row from database

