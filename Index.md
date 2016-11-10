##Overview
The index (rendered by `views/index.pug`) gives users access to the main features of the OntoSem Visualizer through the use of a single textarea element.

The standard procedure to visualize data is to:

1. Paste your data (as a TMR or Intermediate Results Log) into the textarea.
2. Click the button corresponding to the type of data you provided.

You can also press the buttons "Listen for TMRs" or "Listen for Intermediate Results" to be directed to the corresponding [[Listener]] pages.

##Accepted Formats
###TMRs
The TMR Viewer _should_ support:

* a single TMR, as a Python Dictionary or JSONObject
* an array of TMRs, as Python Dictionaries or JSONObjects
* Intermediate Results Logs containing one or more final TMRs (data should also fulfill the requirements for Intermediate Results)

The Intermediate Results parser (`intermediate.js`) is used to extract the TMRs regardless of what kind of input is used, and will attempt to convert all tuples into arrays and ensure all keys are strings. Therefore, Python Dictionaries will get converted into JSONObjects and JSONObjects will go unchanged.

###Intermediate Results
The Intermediate Results Viewer supports only the following:

* Full logs from the OntoSem Analyzer's Level 2 Logging

If any of the above fails to work, please report it by commenting on the issue [Failing Input Data #6](../issues/6) and include the problem data along with the error it produces.