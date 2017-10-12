In modules that inherit from the List prototypes (server.prototypes.list.List), ViUR provides the function ``listFilter()`` which allows to perform to modify the list filter for security reasons and other things.

The examples on this wiki site refer to the classes and modules provided in the [Training Guide](https://docs.viur.is/latest/training.html) of the ViUR documentation, therefore we make use of the skeleton ``personSkel`` in combination with the module ``Person`` and extend these, but the examples in here can easily be ported to their particular use-cases. The fields we want to filter or order must be configured as ``indexed`` so that they can be involved into a database query: 

**skeletons/person.py**
```python
class personSkel(Skeleton):
   name = stringBone(descr="Name", required=True, indexed=True)
   age = numericBone(descr="Age", indexed=True)
   visible = booleanBone(descr="Visible", indexed=True, defaultValue=True)
```

Some websites created with ViUR may now include links like this, to have an order e.g. on the person names and to only list the persons which shall be visible:

```html
<a href="/person/list?orderby=name&visible=1">Our staff</a>
```

Well this is both uncool and bad implemented for security reasons. The referred links are very long, and the invisible persons become visible when one removes the visible flag. This can be solved much greater using the ``listFilter()`` function of our module ``Person``, with the following requirements:

- If not other order is given, the order shall be by name.
- When the module is used outside the default HTML renderer, all persons still shall be visible.

So let's implement the module ``Person`` to behave this way:

**modules/person.py**
```python
from server.prototypes import List
from server.render.html import default as htmlRender

class Person(List):
   viewTemplate = "person_view" # Name of the template to view one entry
   listTemplate = "person_list" # Name of the template to list entries

   def listFilter(self, query):
      # Set default order
      if not query.getOrders():
         query.order("name")

      # In case of HTML renderer, show only visible entries
      if isinstance(self.render, htmlRender):
         query.filter("visible", True)

      return query
```

That's it!

Chaning the link from above now to

```html
<a href="/person/list">Our staff</a>
```

will give us the exactly same result, with a nicer URL and lesser overload.

A default filtering can also be applied when no other filters are specified using ``query.getFilter()`` and setting a desired filter constraint if the filter is not yet provided.

# When working with dates

Let's have another example, where the default behavior should be ordering the persons by birthdate, given the following example skeleton:

**skeletons/person.py**
```python
class personSkel(Skeleton):
   name = stringBone(descr="Name", required=True, indexed=True)
   birthdate = dateBone(descr="Birthdate", indexed=True)
```

Surely this can be resolved by calling ``/person/list?orderby=birthdate`` or by setting the birthdate default order like the way above. But what if we want to have ``/person/list?orderby=birthdate&orderdir=1`` as the desired default behavor? Here, we have to specifiy the order directly in the ``query.order()`` call:

**modules/person.py**
```python
from server import db
from server.prototypes import List

class Person(List):

   def listFilter(self, query):
      # Set default order
      if not query.getOrders():
         query.order(("birthdate", db.DESCENDING))

      return query
```