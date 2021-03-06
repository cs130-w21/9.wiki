## User Story
Below is the link to the user stories that are written from the perspective of an end user which depict all descriptions of features of OpenCourse
https://github.com/cs130-w21/9/labels/story

## Installing OpenCourse
Since we have not yet published OpenCourse on the internet, using the application currently requires a local installation on the end user's pc.
Before actually installing OpenCourse, we need to assure that your system has the necessary runtime and package manager required for using the application.
1. In a terminal emulator, run `node -v` to check if you have Node.js installed. If you do, you should get a version output such as v15.8.0
   * If your machine outputs something else such as command not found, then download Node.js from their official website [here ](https://nodejs.org/en/)

2. Next, clone the OpenCourse repository from Github [here ](https://github.com/cs130-w21/9) using `git clone https://github.com/cs130-w21/9` or simply just download the repository as a .zip file.

3. Now open a terminal window and change your directory using `cd 9` into the '9' directory within the downloaded repository. Now running `ls` will output multiple files / folders of which two are `opencourse-app` and `opencourse-backend`. One folder is for the frontend environment and the other is for the backend one.


4. Within that terminal window, change directories once more into `opencourse-app` using `cd opencourse-app` and then run the command `npm install` to install the required dependencies that your system may not have. 

   * Note you will also have to run `npm install @material-ui/core` if `npm install` from above did not do so already for you. Material UI is the react framework that our app uses for the card motifs.
   * Additionally, within the same 'opencourse-app' directory you must also run `npm install firebase` for the firebase module which is used to verify logging in. 

An example of the above commands can be seen in the image below. Simply change the target commands as required. 
<p align="center">
  <img width="563" alt="Screen Shot 2021-03-06 at 12 05 20 AM" src="https://user-images.githubusercontent.com/36824353/110199919-b9198a00-7e0f-11eb-8471-9f3e15571f96.png">
</p>

5. Lastly, open a new terminal window and change your directory this time to `opencourse-backend` to install nodemon, which is required since the user will boot up the server due to installing locally. You can either install nodemon globally on your system using `sudo npm install -g nodemon` or install as a development dependency using `npm install --save-dev nodemon`. It is recommended to install globally to avoid any issues. See image below.

<p align="center">

<img width="556" alt="Screen Shot 2021-03-06 at 12 20 32 AM" src="https://user-images.githubusercontent.com/36824353/110200245-cf284a00-7e11-11eb-99b6-9dac939fa026.png">

</p>

Once all of the above are completed successfully, the installation of the application is complete and you can move on to the next steps below to begin using the application.

## Running OpenCourse
Now that all dependencies have been installed, you must open a new terminal window, change directory to the 'opencourse-backend' folder and run the command `nodemon server`. This will begin running the server and you should see an output like the one in the picture below.

<p align="center">
<img width="564" alt="Screen Shot 2021-03-06 at 12 44 52 AM" src="https://user-images.githubusercontent.com/36824353/110200924-3c89aa00-7e15-11eb-8844-4aa4a4350c1d.png">
</p>

Now you must open a new terminal window (while the other is still running) and navigate to the `opencourse-app` directory and run the command `npm start`. This will automatically redirect you to your web browser, and after a few seconds of waiting, guide you to the login page of OpenCourse hosted at http://localhost:3000/.
## Using OpenCourse
Once OpenCourse is running you are met with a login page. Since this is your first time, you must sign up using a new account by inputting a username and password and then clicking the sign up button. Next time you choose to use the app you can login instead using the credentials you just input.
Once you sign up, you are redirected to the main page of the app. 
From here, you can choose to add a new course of your choice, view an existing course, or even edit an existing course.
* To add a new course, simply press on the button Add Course, near the middle of the page, where you will be prompted in a new page to input a title of your course, the author of the course, and a short description. Once completed press the blue Create Course button at the top right of the screen. 
The image below displays the home page

<p align="center">
<img width="1188" alt="Screen Shot 2021-03-06 at 1 00 03 AM" src="https://user-images.githubusercontent.com/36824353/110201321-51ffd380-7e17-11eb-98db-645db6153a77.png">
</p>

* To view an already existing course, simply click on the View button for the desired course and you will then be redirected to the course page in question.
  * From here, you will see a list in card view of the various topics for the specified course. Each topic is its own card and has a name and its description as to what that section is about. You can scroll through the various topics and, if interested in any, simply press the blue 'Learn' button on the respective card. You will now be redirected in a new tab to the website and can begin to study. To go back and select a different course, simply press the browser's back button or on the OpenCourse logo at the top left to return the home page.

* To edit an already existing course, simply click on the Edit button on the desired course's card and you will then be directed to the edit page where you can enter a title, author, or description to edit. Once entered, press the blue button at the top right to save your changes.
  
* When you are finished using the application, simply press the logout button on the top left of the home page or just close the web window. In the two terminal windows, you can close them out or press ctrl -c to stop running.
