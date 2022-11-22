The LScript can import a module anywhere in your code file.
> ⚠ **Warning** : if you want to use a function that is in the module, you need to import it before use it.

</br>
✅ Correct syntax

```python
import html
html.getTagByID("ID")["property"] = "new value"
```
</br>
❌ Incorrect syntax

```python
html.getTagByID("ID")["property"] = "new value"
import html
```