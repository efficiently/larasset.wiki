Imagine you are editing an CSS/LESS/Sass/JavaScript/Image/.. file in your Laravel application. You have your app open in a few web browsers for testing: Chrome on the main display, IE11 VM on the second monitor, and your iPhone and iPad on the desk. As soon as you hit “save” in your editor, your CSS/LESS/JavaScript changes are compiled, and pushed out to all these browsers. Instantly. The browsers don’t even reload the page; the new styles simply pop in.

Prerequisites
-------------
Install [LiveReload extension](http://feedback.livereload.com/knowledgebase/articles/86242-how-do-i-install-and-use-the-browser-extensions) in your Web browser

Installation
------------

1. Install [gulp](http://gulpjs.com/) and [gulp-livereload](https://github.com/vohof/gulp-livereload) Node.js modules:
    1. Open a terminal inside the root of your Laravel application directory
    2. Run the following command:

        ```bash
        npm install --save-dev gulp gulp-livereload
        ```
2. In the root of your Laravel application directory, create a `gulpfile.js` file:

```javascript
#!/usr/bin/env node

'use strict';

// Installation:
// npm install --save-dev gulp gulp-livereload

// Usage:
// gulp livereload

var gulp = require('gulp');
var livereload = require('gulp-livereload');

var host = 'http://localhost';
var port = 3000;
var assetPrefix = '/assets';
var larassetUrl = host + (port ? ':' + port : '') + assetPrefix;

gulp.task('livereload', /*['server'],*/ function() {
  livereload.listen();//init
  var server = livereload();
  
  var livereloadPage = function () {
    // Reload the whole page
    server.changed();
  };

  gulp.watch('app/views/**/*.blade.php', livereloadPage);
  gulp.watch('app/helpers.php', livereloadPage);
  gulp.watch('app/lang/**/*.php', livereloadPage);
  
  // Static files
  gulp.watch('public/**/*.+(css|js|html|gif|ico|jpg|jpeg|png)', function(event) {
    var filePath = event.path.replace(/\\/g, '/').replace(new RegExp('^(.*/)?public(/(.+))$'), '$2');
    server.changed(filePath);
  });
  
  // Images files in assets paths
  gulp.watch('{{app,lib,provider},{vendor,workbench}/*/*/{app,lib,provider}}/assets/images/**/*.+(gif|ico|jpg|jpeg|png)', function(event) {
    var filePath = event.path.replace(/\\/g, '/').replace(new RegExp('^(.*)?' + assetPrefix + '/images(/(.+))$'), '$2');
    server.changed(larassetUrl + filePath);
  });
  
  // JavaScript files in assets paths
  gulp.watch('{{app,lib,provider},{vendor,workbench}/*/*/{app,lib,provider}}/assets/javascripts/**/*.+(js|coffee|ts|ejs)', function(event) {
    var filePath = event.path.replace(/\\/g, '/');
    var pattern = new RegExp('app/assets/(.+?)((\.js)?(\.(coffee|ts))?)(\.ejs)?$');
    var m = filePath.match(pattern);
    if (m && m[1] && m[2]) {
      server.changed(larassetUrl + '/application.js');
    }
  });

  // StyleSheets files in assets paths
  gulp.watch('{{app,lib,provider},{vendor,workbench}/*/*/{app,lib,provider}}/assets/stylesheets/**/*.+(css|less|sass|scss|styl|ejs)', function(event) {
    var filePath = event.path.replace(/\\/g, '/');
    var pattern = new RegExp('app/assets/(.+?)((\.css)?(\.(less|s[ac]ss|styl))?)(\.ejs)?$');
    var m = filePath.match(pattern);
    if (m && m[1] && m[2]) {
      server.changed(larassetUrl + '/application.css');
    }
  });
});
```

Usage
-----

In your terminal, run the following command to start gulp’s livereload monitor:

```bash
gulp livereload
```

Credits
-------
[Lightning-Fast Sass Reloading in Rails 3.2](http://blog.55minutes.com/2013/01/lightning-fast-sass-reloading-in-rails-32/)