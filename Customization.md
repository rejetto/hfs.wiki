HFS 3 customization is very different and not compatible with things made for HFS 2.
You can do less things, but it's because old system was very easy to break at each update.
Too much power = too much responsibilities.

Customization capabilities are work-in-progress. Feel free to suggest things.

Current capabilities are mostly based on style rules.
You can freely add style by going to `Admin-panel > Custom HTML`, select an adequate section like `top`, and adding a <style> tag, with anything in it.
Example:
```html
<style>
#root { background: red }
</style>
```

We have currently no documentation on classes and IDs, so please inspect the DOM with your browser to figure out the rules you need (right click > inspect).

Please note we are using some css variables like `--bg` `--text` `--button-bg` that can make your work much easier. Have a look at [blue background example](#blue-background).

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

### Adding text to login dialog

To get a result like this

<img width="263" alt="image" src="https://user-images.githubusercontent.com/1367199/223429370-d08e9ada-cf7c-472b-b5fe-93c62e46a024.png">

You can add this custom html in "top"
```html
    <style>
    .dialog-login form::before {
      content: "My test"
    }
    </style>
```

### Blue background

in "top" add this
```html
<style>
:root { --bg: #258; --text: #fff; }
a { color: #fff; text-decoration: underline; }
</style>
```

We are using underline to distinguish links that are in this example same color as normal text.
The result will look like this

<img width="571" alt="image" src="https://user-images.githubusercontent.com/1367199/224294076-758d7e9f-e52d-4c1b-a6a3-db4aa7c1d722.png">
