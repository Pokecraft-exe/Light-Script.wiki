# imports

The LS language can import a module everywhere in the code **BUT** if you want to use a function that is in the module, you need to import it before you use it's functions

```batch
import html
%Var%
html.getTagByID("ID")["property"] = "new value"
```

OK

```batch
html.getTagByID("ID")["property"] = "new value"
import html
```

Error