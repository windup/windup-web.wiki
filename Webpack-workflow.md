# Webpack
With webpack branch things get (hopefully) simplified quite a lot.

Webpack is integrated to maven build, so `maven install` will run webpack compilation and karma unit tests.

## Compilation
For development mode, it is possible to use `webpack --watch` command. 
It will stay running and it will recompile source codes and place them into /target/windup-web directory. With exploded deployment explained in this tutorial https://github.com/windup/windup-web/wiki/Setting-up-Windup-web  changes will be immediately visible in the application.


## Testing
For unit testing, use `karma start`. Some IDEs also provide very nice integration - for example IntelliJ Idea has karma plugin and with that it is easy to run tests - right click on `karma.conf.js` file and click Run.
It is possible to toggle auto-test option, which will run unit test on each file change (after save).  

