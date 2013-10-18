psiturk.finishInstructions

`finishInstructions` is used to change the participant's status code to `2` in the database, indicating that they have begun the actual task.

In addition, this adds a `beforeunload` handler such that if people attempt to close (or reload) the page, they will get an alert asking them to confirm that they want to leave the experiment.

Example
```javascript
psiturk = new PsiTurk()
...
psiturk.finishInstructions()
```