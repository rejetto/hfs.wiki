You can interact with HFS in a few ways:

# HTTP

You can [invoke REST APIs](https://hfs-3.apidog.io).

Authentication is not necessary by default when requests originate from *localhost* (this can be disabled). Otherwise you can replicate the login process (cookie based) or use HTTP basic authentication. Avoid using clear passwords without HTTPS.
  
Since our interfaces are web-based, there's an API for almost anything. 
At the moment only a few are documented, but you can study others by looking into browser's dev-tools:

<img width="647" alt="image" src="https://github.com/rejetto/hfs/assets/1367199/92ad4cac-c361-40ac-a261-74686b8d7ceb">

All POST requests to `/~/api` must include an extra header `x-hfs-anti-csrf: 1`, while GET requests don't need it.

# Javascript

While HTTP requests are suitable for external software, you should also consider [writing a plugin](https://github.com/rejetto/hfs/blob/main/dev-plugins.md) or writing some [server code](https://github.com/rejetto/hfs/wiki/Middlewares) to run your code directly inside the server.

# Files

Some files like `config.yaml`, `custom.html` and `plugin.js` are monitored, and reloaded at every change, without need to restart the server.
