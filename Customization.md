HFS 3 customization is very different and not compatible with things made for HFS 2.
In principle, you can do less things, but it's because old system was very easy to break at each update.
Too much power = too much responsibilities.

Customization capabilities are work-in-progress. Feel free to suggest things.

The basic idea is that if you need to make a change, you should use style rules (CSS), or sometimes the translation of text. If you need to remove things, still do it with CSS. In some cases even additions can be obtained with CSS, but in most cases you'll want to type the HTML.

## Adding HTML

Go to `Admin-panel > Custom HTML`, and find the correct "section". For example, you select section "before login", and your HTML will be added inside the login dialog, on top.
There's a "script" section dedicated to Javascript.

There's no documentation telling where the sections apply, yet, but hopefully, the names are clear enough.

All sections are saved to a file `custom.html` that you can edit with any text editor. The syntax (borrowed from HFS2) consists in each section starting with a line like this
> [sectionName]

so that the whole file is divided in different sections.

## Adding CSS

Go to `Admin-panel > Custom HTML`, select section "style".
Example:
```html
#root { background: red }
```

We have currently no documentation on classes and IDs, so please inspect the DOM with your browser to figure out the rules you need (right click > inspect).

Please note we are using some css variables like `--bg` `--text` `--button-bg` that can make your work much easier. Have a look at [blue background example](#blue-background).

## Dev-tools

There's a way to generate the style code by using some a tool that most browsers have, often called developer-tools.

The following example is based on Chrome, and it shows how I can make the backdrop of the login-dialog red.

This is not the only possible way to operate, but one of the easier ones.

https://github.com/rejetto/hfs/assets/1367199/a9c15d72-a840-423b-ade2-59afa596a464

## Images

To include images you have few options
- with a hidden folder:
  - put your image files in a folder, like "images"
  - share it in the VFS
  - remove visibility (Who can see: none)
  - now you can refer to these files in your html/style, because they are accessible like `/images/logo.png`
- [embed small files in style](https://css-tricks.com/data-uris/)
- use emoji

### Icons

All icons used in the interface (starting with HFS 0.56) can be customized by creating a folder "icons" inside the current working directory (cwd), and putting image files whose name match one in [this list](https://github.com/rejetto/hfs/blob/main/frontend/src/sysIcons.ts).
For example, put a file "login.png" into "icons" to customize the login icon.

If you want to customize icons for the files, you may want to give a look at [file-icons plugin](https://github.com/rejetto/file-icons).

## Examples

### Set a wider list
<img width="1919" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/567c1cfa-d16b-4764-aa3e-70fc488f05c8">

Add this text to section "style"
```css
.list-wrapper { max-width: 100em; }
```

### Adding text or image to login dialog

You can add any text ("My test" in the example) and get something like this (screenshot taken with dark theme)

<img width="263" alt="image" src="https://user-images.githubusercontent.com/1367199/223429370-d08e9ada-cf7c-472b-b5fe-93c62e46a024.png">

Just add the text in custom-html, section "before login". But since it's HTML, you can get almost anything, like an image, with some basic code
```html
<img src='http://rejetto.com/pics/rejetto.com.gif'>
```

<img width="311" alt="image" src="https://user-images.githubusercontent.com/1367199/231108676-951e50f1-561a-4e7d-847e-4af5935c4c28.png">

In the example we are using a file hosted on another server.

You probably want to host your image in HFS itself, adding it in the Virtual File System, possibly hidden (removing the "can see" permission), so the address becomes something like `url(/my-hidden-folder/my-logo.png)`

### Blue background

in "style" add this
```css
:root { --bg: #258; --text: #fff; }
a { color: #fff; text-decoration: underline; }
```

We are using underline to distinguish links that are in this example same color as normal text.
The result will look like this

<img width="571" alt="image" src="https://user-images.githubusercontent.com/1367199/224294076-758d7e9f-e52d-4c1b-a6a3-db4aa7c1d722.png">

### Add a "Copy link" to file menu

Add this to section "script"

```js
    HFS.onEvent('fileMenu', ({ entry }) => ({
      label: "Copy link",
      async onClick() { 
        copy(location.origin + entry.uri)
        HFS.dialogLib.alertDialog("Link copied")
      }
    }))

function copy(x) { const d = document; const ta = d.createElement("textarea"); ta.textContent = x; d.body.appendChild(ta); ta.select();  d.execCommand("copy"); d.body.removeChild(ta) }
```

### Consider click on the whole row as if the file/folder entry was clicked

Add this to section "script"
```js
document.addEventListener('click', ({ target: t }) => {
  if (t.tagName === 'LI' && t.closest('ul.dir'))
      t.querySelector('a')?.click()
})
```

### Hide paging bar at the bottom
Add this to section "Style"
```css
#paging { display: none }
```

### Make "Get list" recursive
Add this to section "script"
```js
HFS.onEvent('fileMenu', ({ menu }) => {
  for (let x of menu)
    if (x?.id === 'list')
      x.href += '&depth=*'
})
```

### Clicking the icon/thumbnail will 'show' instead of menu/open
```js
HFS.onEvent('entryIcon', ({ def, entry }, { output }) => {
    const otherPlugin = output.find(Boolean)
    if (otherPlugin)
        output.length = 0 // remove other
    return HFS.h('span', { 
        onClick(e) {
            if (!HFS.fileShow(entry)) return
            e.stopPropagation()
            e.preventDefault()
        } 
    }, otherPlugin || def)
})
```

### Execute another program at a regular interval
Consider a file `myscript.bat` that I want to run once a week; enter this in the "Server code", in admin-panel/options:
```js
exports.init = api => {
  const { exec } = api.require('child_process')
  const { repeat } = api.require('./misc')
  const DAY = 86400*1000
  const cancel = repeat(7 * DAY, () =>
    exec('myscript.bat', err => console.log('myscript error:', err || 'none 👍')) )
  return { unload: cancel }
}
```