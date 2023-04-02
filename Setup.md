This page goes through how to setup the activity at multiple difficulty levels. You should read them in succession until you hit a difficulty that is no longer applicable to your purpose. For most users, you only need to read the **Quick setup** and **Simple setup** section.

1. **Quick setup:** goes through how to run the Shiny app as-is without any changes. This is a good introduction to the activity to get it started but unlikely to be suitable for your team. One of the default activities also requires an API that you may not be able to deploy so is provided simply to show the minimum instruction to successfully deploy the Shiny app.
2. **Simple setup:** outlines the simplest set-up. It goes through how to load your own custom puzzles and settings, provided those puzzles are a straightforward question => response (so the user receives a prompt and can input a string in the terminal representing the answer without any further logic/processing). 
3. **Advanced setup:** this goes through more advanced options for those that are comfortable programming in R and developing Shiny apps. This includes implementing your own custom commands that the terminal will action and how to set-up more complicated puzzles that requires some logic on Shiny's backend.


## Quick setup
Ensure you have [R](https://www.r-project.org/) installed (any operating system) and install the following packages:

```
install.packages(c("tidyverse", "shiny", "shinyjs"))
```

Once the packages have been successfully installed, run the entire `app.r` file. The console will output a message saying:

>Listening on http://127.0.0.1:1234

Paste the http link into your browser, open in fullscreen mode (Windows: F11 on Google Chrome/Firefox/Edge) and the activity will be ready to go! It should appear like the screenshot below and you should be able to type and submit where the command line is flashing:

![Screenshot of default escapeRoom terminal on launch](docs/wiki/DefaultLandingPage.png)

To interact with the terminal, simply type and press Enter to submit commands to the terminal. As the experience host, after you finish your monologue to introduce the activity (more details in **TODO**), you must type `deploy` into the terminal which will 'activate' the device (i.e. start the countdown timer). Through trial and error, the participants will eventually discover the `help` and `schematics` commands which will give further guidance and insight on the terminal and various clues you have hidden in the room. These clues will each spell out the modules (i.e. puzzles) the participants must solve. Each time they complete a module, they submit the answer to the terminal and receive a portion of the abort code. When all modules are finished, the participants submit `abort ABORT_CODE` to diffuse the device and win the activity.

At the moment, `escapeRoom` is using the six default puzzles that come with the activity which may not be suitable for your team. 


## Simple setup
Now that you have a handle on how to launch the app and insight into how the activity will run, you may begin customising it to your situation. You are already familiar with the `app.R` file, so now you can learn what's in the sub-directories.

* **/docs/** This contains the documents you may use, including the puzzle pages, puzzle files, and images used for this wiki. 
* **/R/** This directory contains all the functions sourced by the app for it to work.
* **/www/** This contains the .css and .js files that are exposed by the app. 

For simple setup, the only things you need to change are (mostly) in the `R/fGetSettings.R` and `R/fGetSettings/` directory (app code) and `/docs/` directory.

### Changing settings
Various settings are kept within the `R/fGetSettings.R` function to centralise anything you may wish to change. `Settings$TotalTimer` signifies the time the participants have to defuse the device from the `deploy` activation command.

`Dr Malum` is the BBEG name (taken from Latin for evil) but feel free to change it and Dr Malum's pronouns to whatever you want. This will flow into the rest of the app, except for the initial banner that appears on app start-up. To match this banner to the new name, simply go to the `/www/TVscript.js` file and change the `onInit` function to reflect the new name. I used ASCII art derived from [Patrick's neat ASCII art generator](https://patorjk.com/software/taag/#p=display&f=3D-ASCII&t=Dr%20Malum). You will need to escape all backslashes with another backslash (e.g. `\` becomes `\\`). You will also need to update any references to Dr Malum in the `/docs/` puzzle files but if you are using your own puzzles this isn't an issue. If you are happy with Dr Malum, then leave as-is!

`Settings$HintPenalty` is the penalty applied to the timer whenever a hint is requested. You can increase/reduce the default penalty if you want to be meaner/kinder (-30s for a simple first hint and -120s for the additional hint). I implemented this so the participants wouldn't immediately request all hints before attempting, but also not unduly punish those that are stuck. Even with a three hour timer and a maximum of 2.5minutes taken from the clock for all hints for a single puzzle, my experience has been people being reluctant to request a hint!

`Settings$MessageConstants` is a simple list of command inputs mapped to the output response. It's been pre-filled with common terms the participants may input as they experiment with the terminal. For example, on an input of "hello", the terminal will respond with "Hello. How may I help you?" If you think of a term not included, feel free to submit a pull request with an update! 

### Adding puzzles
Adding puzzles is simple, provided that the puzzle has an answer that can be verified from a string. Some examples include: find the first prime number above 10000, what is the 1000th fibonacci number, which country has the highest alcohol consumption per capita. If you want to use your own puzzles to suit your team or objective, you will need to modify two things: `R/fGetSettings/fModuleData.R` and create a summary document (Quarto templates available from `docs/ActivityTemplate.qmd`). `fModuleData` contains the meta-data on the puzzle (e.g. answer, hint information, abort code clue) and the document is to be provided to players that contains information on the puzzles (instructions, optional difficulty information, skills tested). This is provided by a document (rather than displayed on the terminal) because the participants will likely split into smaller groups or as individuals to work on different puzzles so will need to refer to different puzzles at the same time. 

Within `escapeRoom`, each puzzle corresponds to a 'module', representing a component of the device that must be deactivated with a string input that is the answer to the puzzle. In the `escapeRoom` context, the explanation for this complexity is because the BBEG has hidden the deactivation code within a puzzle that only they are supposedly smart enough to solve.

Each puzzle has a 'reference code' which is a small string representing the module that the participants will use to interact with the module via the terminal. For example, the provided activity I have called 'Triangle Maze' is referenced by the code "3MZ". So when the participant wants to interact with this module, they type `module 3MZ <command>` into the terminal. Some options they can do with the module:

* `module 3MZ print`: print the corresponding document that provides the instructions on the activity.
* `module 3MZ submit`: submit the answer for the module.
* `module 3MZ hint` or `module 3MZ extrahint`: request a hint for the activity. **Note:** I am terrible at giving hints so some of the hints provided for the default activity are either unhelpful or give it away!

Let's go through building the document first.

#### Puzzle documents
A simple Quarto activity template is provided in `docs/ActivityTemplate.qmd`. This allows you to quickly create the documents you will need to provide to the participants. All you need to do is create a puzzle (or borrow from the myriad online) and fill in on the page:

* Title and module code
* Skills required (optional)
* Relative difficulty rating (optional)
* Activity instructions

The Quarto document outputs as a html file that you may save as PDF from your browser or print directly. While Quarto can directly output to PDF, this requires an installation of LaTeX and doesn't enable the custom styling that can be done with CSS. 

There are two components of this document that I wanted to highlight: skills required and relative difficulty. Both of these are useful features that enables the team to delegate tasks to individuals based on their strengths and their weaknesses. In my version of the `escapeRoom`, one of the tasks required the participant to deploy a Plumber API - some of them had never attempted this before so it was a great learning activity. By listing "API deployment" in the skills section, the Plumber-naive team members could take on this task to expand their skillset. Similarly, the relative difficulty (relative to all the other puzzles included) allows the more difficult puzzles to be assigned to the more experienced team members or identify which ones might require more than one participant. These are optional so you may remove them from the document if you wish.

Refer to some of the included default puzzles for some insight into the purpose of this document. Alternatively, you may wish to create these documents yourself with your own theme.

#### fModuleData
After you have built the document outlining the puzzle, you must now populate the puzzle meta-data in the `fModuleData` function. This outputs a named list, where the name is the module reference code and the element is another named list. It is probably easier to look at the list structure yourself and then refer back to these instructions. The components of each module requires:

* **Print**: the response that is returned to the user in the terminal when `module ABC print` is entered.
* **Hint**: the hint returned to the user in the terminal when `module ABC hint` is entered.
* **Extrahint**: the additional hint returned to the user in the terminal when `module ABC extrahint` is entered.
* **Submit**: the correct answer to the puzzle. Due to the way the app is setup, a space cannot be part of the solution (for now).
* **Success**: the response that is returned to the user in the terminal when the **correct** answer is entered.
* **Failure**: the response that is returned to the user in the terminal when the **incorrect** answer is entered.

If you require something more complex to happen than a simple query => response relationship, please refer to the advanced setup section.

#### Storing puzzle data/files
Some puzzles require data or a file for the participant to use, including most of the default puzzles provided with `escapeRoom`. There are many options to solve this. Some examples include hosting an API to serve these documents (e.g. I used our organisation's Posit Connect server), a share drive location, or worst case scenario just a plain email. Then include this location on the schematics document. The files required for the default puzzles are provided in `/docs/inst/`.

### Abort code and schematics
When the participants solve each module, they will be rewarded with a character of the abort code. In the default `escapeRoom` activity, there are 6 modules that when listed alphabetically spell "WINNER". By submitting `abort WINNER` to the terminal, the device is disarmed and they win! This may not be obvious to the participants and the relationship between the modules revealing the abort code may not be either. The `schematics` command has been included as a terminal command to provide the participants with a document that details the relationship between the terminal, modules and device. This document is in `/docs/TODO` which you should update to reflect your final activity.


## Advanced setup
TODO!