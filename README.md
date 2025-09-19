# ext-global
Customize Plesk CSS and JS 


## Examples

### Login Page

Add your imprint or other content to the plesk login page, at the bottom of the form:

Add to your `/usr/local/psa/admin/htdocs/modules/global/global.js` the following:
```
document.addEventListener('DOMContentLoaded', () => {
  const main = document.querySelector('.pul-layout__main');
  if (main && !main.querySelector('.server-info')) {
    const p = document.createElement('p');
    p.className = 'server-info';
    p.innerHTML = '<center>This server is operated by: XYZ <br> <b>Imprint:</b> <a href="https://example.com/imprint" target="_blank" rel="noopener">example.com/imprint</a></center>';
    main.appendChild(p);
  }
});
```