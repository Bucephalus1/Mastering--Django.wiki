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

## Form Validation ##

example:
    `from django import forms

class ContactForm(forms.Form):
    subject = forms.CharField(max_length=100)
    email = forms.EmailField(required=False)
    message = forms.CharField(widget = forms.Textarea)

    def clean_message(self):
        message = self.cleaned_data['message']
        num_words = len(message.split())
        if num_words < 4:
            raise forms.ValidationError("Not enough words")
        return message`

django form system looks for any method whose name starts with clean_ and ends with the name of the field.  if method exists, it's called during validation.  For example, clean_message() will be called after the default validation logic for a given field

## Labels ##

labels default the field name with capital letter and _ are spaces just like verbose_name in models
   



