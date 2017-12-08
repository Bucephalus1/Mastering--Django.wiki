[Django Form Tutorial](https://docs.djangoproject.com/en/2.0/topics/forms/)

Forms live in forms.py inside the app folder

use django.forms library
forms are set up like models where there is a class and attributes of that class are also classes for
the type of attribute (email, charfield, etc)

The view instantiates an instance of the form.  There is usually an if statement to separate POST and GET
calls.  GETs being an empty form and POST being a submittal.

    'def contact(request):
        if request.method == 'POST':
            form = ContactForm(request.POST)
        if form.is_valid():
            do something
        return HttpResponseRedirect('/contact/thanks/')
        else:
            form = ContactForm()
        return render(request,'contact_form.html',{'form':form})` 

The form is a class setup like a Model
    `from django import forms

    class ContactForm(forms.Form):
        subject = forms.CharField()
        email = forms.EmailField(required=False)
        message = forms.CharField(widget = forms.Textarea)`

The Field classes represent the validation logic, for example, what to expect for an Email field.  
The widget represent the presentation of that field


