`psiturk.showPage(pagename)`

Set the `BODY` content using an HTML object that has been preloaded using `psiturk.preloadPages`.

Example:
```javascript
psiturk.preloadPages(['instructions.html', 'block1.html', 'block2.html');

psiturk.showPage('instructions.html');

```