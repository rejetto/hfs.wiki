This page explains where each Custom HTML section is injected in the HFS frontend.
Content is stored in `custom.html` (in your CWD) with the format:

```ini
[sectionName]
...your HTML/CSS/JS here...
```

Notes:
- Sections apply to the frontend UI (file list, login dialog, user panel), not the Admin panel.
- `style` and `script` are injected into existing `<style>`/`<script>` tags. Do not wrap them in tags.

| Section | What to write | Where it ends up |
| --- | --- | --- |
| `style` | CSS only | Inside a `<style>` tag near the top of `<body>`, before plugin styles. |
| `script` | JavaScript only | Added as an inline `<script>` in the document head once the frontend is running. |
| `htmlHead` | Full HTML tags | Appended inside `<head>` (after title and favicon). |
| `top` | HTML | Immediately after the opening `<body>` tag. |
| `bottom` | HTML | Just before the closing `</body>` tag. |
| `beforeHeader` | HTML | Before the main header on the file list page. |
| `afterHeader` | HTML | After the header and before the file list. |
| `afterMenuBar` | HTML | Inside the header, right after the menu bar and before breadcrumbs. |
| `afterList` | HTML | After the file list and before the footer area. |
| `footer` | HTML | At the bottom of the file list page, after the clip bar. |
| `afterEntryName` | HTML | In each entry row, right after the file/folder name and before comments/details. |
| `beforeLogin` | HTML | At the top of the login dialog, before the username/password fields. |
| `unauthorized` | HTML | Shown instead of the file list when the user is not authorized; also used for HTTP 401 pages. Use `$MESSAGE` to include the default message. |
| `userPanelAfterInfo` | HTML | In the user panel dialog, after account info and before action buttons. |

## Screenshots

These sections are not visible in the page: `style, script, htmlHead`

### top
![top section](images/custom-html-top.png)

### bottom
![bottom section](images/custom-html-bottom.png)

### beforeHeader
![beforeHeader section](images/custom-html-beforeHeader.png)

### afterHeader
![afterHeader section](images/custom-html-afterHeader.png)

### afterMenuBar
![afterMenuBar section](images/custom-html-afterMenuBar.png)

### afterList
![afterList section](images/custom-html-afterList.png)

### footer
![footer section](images/custom-html-footer.png)

### afterEntryName
![afterEntryName section](images/custom-html-afterEntryName.png)

### beforeLogin
![beforeLogin section](images/custom-html-beforeLogin.png)

### unauthorized
![unauthorized section](images/custom-html-unauthorized.png)

### userPanelAfterInfo
![userPanelAfterInfo section](images/custom-html-userPanelAfterInfo.png)
