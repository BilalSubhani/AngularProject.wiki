# My First AngularJS Project

This repository contains my first AngularJS project, where I utilized only HTML and LESS, without incorporating TypeScript. Below is a brief explanation of the steps I followed to set up the project and the changes I made.

## Steps to Create the Project

In this section, I will describe the steps I followed to create the project from scratch.

### 1. Install Angular CLI
First, I installed the Angular CLI globally on my system using the following command:

`npm install -g @angular/cli`

Angular CLI is a command-line interface that helps in creating and managing Angular projects easily.

### 2. Create a New Angular Project
After installing Angular CLI, I created a new Angular project named `my-app` using the following command:

`ng new my-app`

This command initializes a new Angular project with the necessary folder structure and configuration files.

### 3. Install Dependencies
Once the project was created, I navigated into the project folder and installed the required npm dependencies:

`npm i`

This command installs all the required dependencies specified in the `package.json` file.

### 4. Make Changes to `app.component.html` and `app.component.less`
I edited the `app.component.html` to add some basic content and made changes to `app.component.less` to apply custom styles to the page. Both files are located in the `src/app` folder of the project.
- **app.component.html**: Contains the structure of the page.
- **app.component.less**: Used for styling the page with LESS (a CSS pre-processor).

### 5. Added Images in the Assets Folder
I added images in the `src/assets` folder to be used in the project, such as logos or icons that I wanted to display on the page.

### 6. Used `ng serve --open` to Run the Code
Finally, I used the following command to run the project locally and open it in the browser:

`ng serve --open`

This command compiles the project, starts the development server, and automatically opens the app in the default browser.

## Output

Here is the screenshot of the final output of the project:

![image](https://github.com/user-attachments/assets/aabd3222-751a-45ee-a20f-1c7f185450c3)


This was a simple project, aimed at familiarizing myself with AngularJS basics. No further complex features were implemented in this version.
