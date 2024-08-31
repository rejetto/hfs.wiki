HFS 3 customization is very different and not compatible with things made for HFS 2.
You can do less things, but it's because old system was very easy to break at each update.
Too much power = too much responsibilities.

Customization capabilities are work-in-progress. Feel free to suggest things.

Current capabilities are mostly based on style rules.
You can freely add style by going to `Admin-panel > Custom HTML`, select an adequate section like `top of html body`, and adding a <style> tag, with anything in it.
Example:
```html
<style>
#root { background: red }
</style>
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

## Examples

### Set a wider list
<img width="1919" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/567c1cfa-d16b-4764-aa3e-70fc488f05c8">

Add this text to section "top of html body" or "html head"
```html
<style>
.list-wrapper { max-width: 100em; }
</style>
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

in "top of html body" add this
```html
<style>
:root { --bg: #258; --text: #fff; }
a { color: #fff; text-decoration: underline; }
</style>
```

We are using underline to distinguish links that are in this example same color as normal text.
The result will look like this

<img width="571" alt="image" src="https://user-images.githubusercontent.com/1367199/224294076-758d7e9f-e52d-4c1b-a6a3-db4aa7c1d722.png">

### Append HTML content from a special file entering a folder

This example will read content from files named "readme.html" and will add it after the list.

Add this to section "After list":

```html
<div id='inject-readme'></div>

<style>
ul.dir { flex: unset }
</style>

<script>
let lastPath = ''
HFS.onEvent('entry', ({ entry }) => {
    let el = document.getElementById('inject-readme')
    let {pathname} = location
    if (pathname !== lastPath) { // reset
        lastPath = pathname
        el.innerHTML = ''
    }
    if (entry.n === 'readme.html') // load
        fetch(entry.n).then(x => x.text()).then(x => 
            el.innerHTML = x)
})
</script>
```

<img width="880" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/98e8f9aa-125e-4dc0-8e87-2c21dcce4ecd">


### Append MarkDown content from a special file entering a folder

This example will read content from files named "readme.md" and will add it after the list (rendered).

Add this to section "After list":

```html
<div id='inject-readme'></div>

<style>
ul.dir { flex: unset }
</style>

<script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>

<script>
window.addEventListener('load', () => {
    HFS.watchState('uri', () => 
        document.getElementById('inject-readme').innerHTML = '' )
    HFS.onEvent('entry', ({ entry }) => {
        if (entry.n.toLowerCase() === 'readme.md' && entry.uri.startsWith(location.pathname)) { // load
            fetch(entry.uri).then(x => x.text()).then(x => 
                document.getElementById('inject-readme').innerHTML = marked.parse(x))
        }
    })
})
</script>
```

### Add a "Copy link" to file menu

Add this to section "Before header"

```html
<script>
    HFS.onEvent('fileMenu', ({ entry }) => ({
      label: "Copy link",
      async onClick() { 
        await navigator.clipboard.writeText(location + entry.n)
        HFS.dialogLib.alertDialog("Link copied")
      }
    }))
</script>
```

### Consider click on the whole row as if the file/folder entry was clicked

Add this to section "Html Head"
```html
<script>
document.addEventListener('click', ({ target: t }) => {
  if (t.tagName === 'LI' && t.closest('ul.dir'))
      t.querySelector('a')?.click()
})
</script>
```