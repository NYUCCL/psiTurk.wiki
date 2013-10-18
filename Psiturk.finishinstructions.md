psiturk.finishInstructions

`finishInstructions` is used to change the participant's status code to `2` in the database, indicating that they have begun the actual task. After that point, participant's will not be permitted to reload the page.

Example
```javascript
psiturk = new PsiTurk()
...
psiturk.finishInstructions()
```