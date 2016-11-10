##Directory Structure
###Root
The root directory holds all of the server-side JavaScript files. These files are not directly accessed by the client and only the device running the server should ever access these files. Most of the annotation occurs in these files, mainly in `tmr.js` and `intermediate.js`. At this level the `package.json` and `README.md` files are also contained.

###/public
Contains the `css` and `js` directories which hold the client-facing CSS and JavaScript files. CSS is automatically compiled by the Sass Node.js package using the SCSS files.

###/scss
Holds the SCSS files used to generate the client-facing CSS. While the server is running the Sass precompiler, the CSS in `public/css` will be automatically updated whenever a modification to the SCSS files is detected. Also contains the [Juiced](http://juicedcss.com/) directory which has predefined SCSS to improve Flexbox formatting.

###/tests
Contains various files that have input data which can be tested with the visualizer. Not very well maintained so some inputs may be out-of-date. If no input is provided on the index page, the text inside the `results` file is used.

###/views
Contains the Pug.js template files used to render the HTML on the server to deliver to the client's browser.

##Flow
TO-DO