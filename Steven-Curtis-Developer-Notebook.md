# Technologies chosen with reasoning
## PhoneGap
This technology was chosen to allow the flexibility of deploying a client implemented in HTML5 as either a web page or as a native phone application.
## JavaScript
Client side scripting language used for application development.
## Backbone.js
Backbone is a JavaScript application framework that is intended to allow MVC development using HTML and CSS as a user interface library.  JavaScript is a flexible programming environment but lacks a significant amount of built in structure.  It is only a language.  Backbone provides a base from which to define data models, their views, and controllers that coordinate their interaction.
## Brackets
Client application IDE chosen for client application development.  The reason for this choice was to enable rapid prototyping in realtime deployment environment.  Brackets has a feature that deploys HTML, JavaScript, and CSS files directly to a browser for rendering, with updates to the files sent live to the browser.  In this way, the hope was to shorten the learning curve for Backbone.js.
# Significant efforts
* Learning JavaScript as quickly as possible.
* Getting the PhoneGap deployment environment installed and working.
* Getting the barcode reader PhoneGap sample application working.
* Working through the Backbone.js ToDo sample application.  http://todomvc.com/examples/backbone/
* Getting the Backbone.js cascading select box example working.  http://blog.shinetech.com/2011/07/25/cascading-select-boxes-with-backbone-js/
* Integrating cascading select box example with Parse.com API.
* Integrating Parse.com application with barcode reader.
* Peer programming exercise with Team 3 getting their Backbone.js inventory display application working.

# Timeline
Presented in syllabus week order
## Week 9
### Thursday, March 5th: Technology investigation (3 hours)
Started the investigation into getting Backbone.js applications deployed to an Android phone using PhoneGap deployment platform.
### Monday, March 9th: Environment setup (3 hours)
Email conversation with Zach getting the development environment up and running.  The exercise was productive in that it flushed out some material that needed to be added to the Github documentation.  Being new to the technologies in use helped add some details that other classmates would need in order to get their environments up and running.
### Tuesday, March 10th: Team meeting (2 hours)
Met with team
## Week 10 (8 hours)
Worked on getting the sample PhoneGap barcode reader sample application operational.  The documentation for using PhoneGap plugins directly is hard to find.
## Week 11 (16 hours)
In an effort to understand Javascript and Backbone.js better, modified the cascading list box example to use Parse.com data objects and integrated the HTML5 application with the sample PhoneGap bar code reading application.  Deployed the whole thing to an Android device, but application was not working properly.
### Tuesday, March 24: Team meeting (2 hours)
Met with Paul
### Wednesday, March 25: In class team presentations (1 hour)
Worked with UI teams to finalize UI direction with tools and technologies for building the UI.  This is very late in coming, but happened after I had done enough research to start in a definite direction.  Decided to work with Backbone.js library instead of Angular to avoid as much learning curve as possible.  After researching both libraries, one of the drawbacks to using Angular was the learning curve required to become productive, so it was eliminated from the choices.  Unfortunately, Anglar.js was the only library that Zach was familiar with, which lead to the disadvantage of having no experience in the classroom with the technology chosen to implement the user interface.  In hindsight, this might not have been the best choice.
## Week 12
### Thursday, April 2nd: Team meeting (2 hours)
Met with team to perform code reviews on github submissions.  Review was difficult due to unfamiliarity with PHP/Larevel, but made some useful contributions that Zach added, and learned a lot.
## Week 13
### Wednesday, April 8th: POC in class demo (10 minutes)
Got up in front of class and demoed POC end to end concept application that used PhoneGap deployment platform to deploy a Backbone.js application using Parse.com objects to persist data read from the PhoneGap sample barcode scanner.
## Week 14
### Tuesday, April 14th: Pair programming session (4 hours)
Met with team to look at more code.  Ended up in a pair programming session with Team 3 working on their inventory display screen.  Were having problems understanding and implementing Backbone.js event handling system due to JavaScript's asynchronous runtime model.  Finally got the data retrieval aspect working wiring up the Backbone models to their respective API endpoint, but was couldn't get the Backbone view to display the data once it was brought back from the server.
### Wednesday, April 15th: After class debugging session (2 hours)
Stayed after class with Anirban Chakraborty working on issues with the sample Backbone.js cascading list box example.  Tried several different methods of logging information to the console, but never found a resolution to the problem.
### Thursday, April 16th: Cascading list box problem resolution (3 hours)
After researching the problem and continuing with the debugging, discovered that the Backbone.js library had changed between the time the tutorial was written and the version we were using to implement it.  The API had changed in a way that didn't allow the first version of the sample to work.  After adding an input parameter to trigger a specific event in the Backbone event system, the sample worked.  Wrote up the findings and emailed them out to Team 3.
## Week 15
### Monday, April 20th: Team meeting (3 hrs)
Met with team to finalize Phase II project content and presentation content.
## Week 16
