<a name="creating_psiturk"/>
# Creating the PsiTurk object

A `PsiTurk` object must be created at the beginning of your experiment in order to use the javascript library.

```javascript
// Create the psiturk object
var psiturk = PsiTurk();

// Add some data and save
psiturk.addUnstructuredData('age', 24)
psiturk.saveData();
```