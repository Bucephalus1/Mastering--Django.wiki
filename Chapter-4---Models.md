## Models##

models represent the database structure

Classes = db table
class attribute = table column

## Models API ##

_Class_.objects.all() = returns all publishers from the database

CreateObject = _Class_.objects.create()  /  This creates an object and saves directly to database in one command  
CreateObject = _Class_()  / Creates object but does not save
SaveObject = _Class_.objects.save() = This saves all changes to the Db by updating all columns in a row
UpdateObject = _Class_.objects.filter(id=52).update(name=" ") = This updates only one field  
DeleteObject = _Class_.objects.get(" ").delete()
FilterDb = _Class_.objects.filter()  = This returns a queryset.  Useful for returning more than one
FilterDb = _Class_.objects.get() = returns single row from database  
SortResults = _Class_.objects.order_by("attribute1",'att2')
RevResults = _Class_.objects.order_by('-attribute1')

You can also set a default order by adding a class Meta inside the database table class
class Publisher(models.Model):
    class Meta:
        ordering = ['name']


