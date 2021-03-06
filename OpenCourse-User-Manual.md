## User Story
Below is the link to the user stories that are written from the perspective of an end user which depict all descriptions of features of OpenCourse
https://github.com/cs130-w21/9/labels/story
## Installing OpenCourse
Since we have not yet published OpenCourse on the internet, using the application currently requires a local installation.
Before actually installing OpenCourse, we need to assure that your system has the necessary runtime and package manager required for using the application.
1. run 'node -v' to check if you have nodejs installed
   * If not, then download it from [here ](https://nodejs.org/en/)
2. Next, using git or downloading as a zip, you must clone the OpenCourse repository from Github [here ](https://github.com/cs130-w21/9).
3. Now using a terminal emulator, change your directory into the '9' directory using the downloaded file and you will see multiple folders where two are labeled 'opencourse-app' and 'opencourse-backend'.
4. First change directories into 'opencourse-app' and run 'npm install' to install any required dependencies that your system may not have. 
   * You may also have to run 'npm install @material-ui/core' if 'npm install' from above didn't already for you.
5. Lastly, you must install nodemon (either globally or locally within the 'opencourse-backend' directory) using 'npm install -g nodemon'
Now you can begin to run the application.
## Using OpenCourse