_I have started using canvas apps since 2018. I've made my deal of canvas apps but since developing canvas apps is usually time consuming and tedious, I haven't had much opportunity to develop them in the last year or so and I was mainly supervising their development so I am a bit behind on recent updates and newest features and a bit rusty on the rest._

Very simple Canvas app consisting of 4 Pages. In this canvas app I've tried to show how I approach development of canvas apps. However, this app is still simple and not too polished due to time constraints (developing good-looking, responsive and thought-out canvas apps is quite time-consuming) so please excuse the design. I've tried to be consistent in good practices such as naming conventions, referencing to theme colors etc.

### Settings
Page containing components whose properties are referenced throughout the app. This is a way in which I am usually handling themes in canvas apps.

### Buildings_Screen
Screen containing a simple select buildings gallery.

### Non-Conformities Screen
Screen containing a simple select Non-Conformities gallery.

### CorrectiveActions_Screen
Screen which allows to create new and edit existing corrective actions. The form overlay is handled with updateContext local variables. The create and update are handled with a patch function because form is very non-flexible and not good at working with lookups.