`psiturk.preloadPages(pagelist)`

For each path in `pagelist`, this will request the html and store in the psiturk object. A given page can then be loaded later using `psiturk.getPage(pagename)`.

Example:
```javascript
psiturk.preLoadPages(['instructions.html', 'block1.html', 'block2.html'])
...
$('body').html(psiturk.getPage('block1.html'))

```