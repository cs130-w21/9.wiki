## User Story
Below is the link to the user stories that are written from the perspective of an end user which depict all descriptions of features of OpenCourse
https://github.com/cs130-w21/9/labels/story

## Installing OpenCourse
Since we have not yet published OpenCourse on the internet, using the application currently requires a local installation on the end user's pc.
Before actually installing OpenCourse, we need to assure that your system has the necessary runtime and package manager required for using the application.
1. In a terminal emulator, run `node -v` to check if you have Node.js installed. If you do, you should get a version output such as v15.8.0
   * If your machine outputs something else such as command not found, then download Node.js from their official website [here ](https://nodejs.org/en/)

2. Next, clone the OpenCourse repository from Github [here ](https://github.com/cs130-w21/9) using `git clone https://github.com/cs130-w21/9` or simply just download the repository as a .zip file.

3. Now open a terminal window and change your directory into the '9' directory within the downloaded repository where running `ls` will output multiple files / folders of which two are labeled `opencourse-app` and `opencourse-backend`.


4. Within your terminal window, change directories into `opencourse-app` and run the command `npm install` to install the required dependencies that your system may not have. 

   * Note you will also have to run `npm install @material-ui/core` if `npm install` from above did not do so already for you. Material UI is the react framework that our app uses for the card motifs.
   * Additionally, within the 'opencourse-app' directory you must also run `npm install firebase` for the firebase module which is used to verify logging in. 

A summary of the above commands can be seen in the image below.
<p align="center">
  <img width="563" alt="Screen Shot 2021-03-06 at 12 05 20 AM" src="https://user-images.githubusercontent.com/36824353/110199919-b9198a00-7e0f-11eb-8471-9f3e15571f96.png">
</p>

5. Lastly, open a new terminal window to install nodemon which is needed since the user will boot up the server due to installing locally. You can either install nodemon globally on your system using `sudo npm install -g nodemon` or install as a development dependency within the 'opencourse-backend' directory using `npm install --save-dev nodemon`. It is recommended to install globally to avoid any issues.

Once the above all complete successfully, you can move on to the next steps below to begin using the application.

## Using OpenCourse