<h2 align="center">DJANGO – PYTHON</h2>
<h3 align="center">Models</h3>

Relationship between models can be "OneToOneField", "ForeignKey" (OneToManyField) and "ManyToManyField".

Example:

```
from django.db import models

class MyModelName(models.Model):

    # Fields
    my_field_name = models.CharField(max_length=20, help_text='Enter field documentation')
    ...

    # Metadata
    class Meta: 
        ordering = ['-my_field_name']

    # Methods
    def get_absolute_url(self):
        """Returns the url to access a particular instance of MyModelName."""
        return reverse('model-detail-view', args=[str(self.id)])
    
    def __str__(self):
        """String for representing the MyModelName object (in Admin site etc.)."""
        return self.my_field_name
```

***

_**Field Arguments**_

* **verbose_name:** A human-readable name for the field used in field labels. If not specified, Django will infer the default verbose name from the field name.
* **default:** The default value for the field. This can be a value or a callable object, in which case the object will be called every time a new record is created.
* **null:** If True, Django will store blank values as NULL in the database for fields where this is appropriate (a CharField will instead store an empty string).
* **blank:** If True, the field is allowed to be blank in your forms.
* **choices:** A group of choices for this field.
* **primary_key:** Sets the current field as the primary key for the model. If no field is specified as the primary key then Django will automatically add a field for this purpose.

***

**_Metadata_**

Metadata is useful because of its ordering feature: 
```
class Meta:
ordering = ['title', '-pubdate']
```

Other useful attributes allow you to create and apply new "access permissions" for the model, allow ordering based on another field, or to declare that the class is "abstract" (a base class that you cannot create records for, and will instead be derived from to create other models).

***
_**Methods**_

Minimally, in every model you should define the standard Python class method ```__str__()``` to return a human-readable string for each object.
***
_**Model Management**_

Model classes can be used for create, update, delete records and run queries to get all records or a particular group of records. To create a new record, this code can be used: 
```
record = MyModelName(my_field_name="Instance #1")
record.save()
``` 

To reach these records:
```
print(record.id) # should return 1 for the first record. 
print(record.my_field_name) # should print 'Instance #1'

record.my_field_name = "New Instance Name"
record.save()
``` 

To get all the records or filter the records:
```
all_books = Book.objects.all()
wild_books = Book.objects.filter(title__contains='wild')
``` 

[Click for a helpful link about filters !](https://docs.djangoproject.com/en/2.1/ref/models/querysets/#field-lookups)

To filter on a field that defines a one-to-many relationship to another model, you can "index" to fields within the related model with additional double underscores. So for example to filter for books with a specific genre pattern:

```
# Will match on: Fiction, Science fiction, non-fiction etc.
books_containing_genre = Book.objects.filter(genre__name__icontains='fiction')
``` 

The code below allows to set the author to 'Null' if the associated author record is deleted.

``` 
author = models.ForeignKey('Author', on_delete=models.SET_NULL, null=True)
``` 

***

**Resources**
* https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django