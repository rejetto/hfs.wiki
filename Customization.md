HFS 3 customization is very different and not compatible with things made for HFS 2.
You can do less things, but it's because old system was very easy to break at each update.
Too much power = too much responsibilities.

Customization capabilities are work-in-progress. Feel free to suggest things.

Current capabilities are mostly based on style rules.
You can freely add style by going to `Admin-panel > Custom HTML`, select an adequate section like `top`, and adding a <style> tag, with anything in it.
Example:
```
<style>
#root { background: red }
</style>
```

We have currently no documentation on classes and IDs, so please inspect the DOM with your browser to figure out the rules you need (right click > inspect).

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

    <style>
    .dialog-login form::before {
      content: "My test"
    }
    </style>