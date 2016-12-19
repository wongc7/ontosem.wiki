##Directory Structure
###Root
The root directory holds all of the server-side JavaScript files. These files are not directly accessed by the client and only the device running the server should ever access these files. Most of the annotation occurs in these files, mainly in `tmr.js` and `intermediate.js`. At this level the `package.json` and `README.md` files are also contained.

###/public
Contains the `css` and `js` directories which hold the client-facing CSS and JavaScript files. CSS is automatically compiled by the Sass Node.js package using the SCSS files.

###/scss
Holds the SCSS files used to generate the client-facing CSS. While the server is running the Sass precompiler, the CSS in `/public/css` will be automatically updated whenever a modification to the SCSS files is detected. Also contains the [Juiced](http://juicedcss.com/) directory which has predefined SCSS to improve Flexbox formatting.

###/tests
Contains various files that have input data which can be tested with the visualizer. Not very well maintained so some inputs may be out-of-date. If no input is provided on the index page, the text inside the `results` file is used.

###/views
Contains the Pug.js template files used to render the HTML on the server to deliver to the client's browser.

##Flow
Once the server starts, it will handle all requests made to the host address on the port number (default 3000). When a request is received, the server will consult `viewer.js` for a match. If a valid request is received, the corresponding function is called in `routes.js`. In most cases, `routes.js` will format a response using a Pug.js template. Some pages, like the index, are effectively static but Pug.js is able to dynamically render a page based on a given input.

When a POST request is submitted to the server using the form on the index, the data is always processed first by `intermediate.js`. This file parses the input and extracts the TMRs. If the submission type is _Intermediate Results_ then the input is processed as a results log. If the submission type is _TMR_, then the extracted TMR data is further processed by `tmr.js`. The formatted data from either submission type is then dynamically rendered by Pug.js to create a new view based on the input.

The view created by Pug.js is incomplete on its own. Proper visualization and interactivity relies on both the CSS (generated using SCSS) and clientside JavaScript. Both can be accessed from the `/public` folder, in `/css` and `/js` respectively. The CSS files style the plain HTML view from Pug.js into a clear, readable format. The JavaScript files bind functions to specific elements on the page to be triggered by certain events, such as hovering over certain elements or clicking them.

Special JavaScript functions exist on the listener pages, provided by `/public/js/waiting.js`. These pages will contact the server on fixed intervals. When the server receives a special POST request to `/tmrData` or `/intermediateData`, it will process that data then queue a rendered page to be retrieved by the page at `/listenTMR` or `/listenIntermediate`. This way multiple inputs can be rendered asynchronously to the same listener page.

All forms within the pages (excluding the experimental/debugging page at `/post`) send POST requests using native HTML forms. However, the Gold TMR Submission is a two-step process. First the Gold TMR Submission uses an HTML form to send a POST request to the host server. The data received is then formatted using the Node.js request package to be sent externally to the specified database address. The database response is received by the host server then passed back to the client window that made the original POST request via the HTML form.