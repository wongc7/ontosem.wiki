###Requirements
You must first install Node.js and its package manager, npm. You should install Git as well to easily keep up to date with the latest version of the code.

###Installation
1. Download the repository: `git clone https://github.com/ethanbond/ontosem`
2. Navigate to the newly-created directory: `cd ontosem`
3. Install the required Node packages: `npm install`

###Running the server
1. From the ontosem directory, run the Sass CSS preprocessor: `npm run scss`
  + If it is your first time running the Sass preprocessor, or if changes have been made to the SCSS files while it was not running, you must manually make a change to scss/main.scss. You can immediately undo these changes once the console acknowledges the change.
2. Using another console window, run the server: `npm start` or `npm run start`
3. The console will notify you want the server is running. Navigate to the address it provides (default _localhost:3000_).