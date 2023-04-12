`escapeRoom` is a fully customisable, open-source escape room experience built on an R Shiny app. <img src="https://raw.githubusercontent.com/PeterM74/escapeRoom/main/docs/wiki/escapeRoomHexsticker.gif" align="right" height="150" width="150"/>

## Origins
I was tasked with organising the first team building activity for our team of data analysts which comprised a broad collection of individuals of different skill levels with no common programming language. As it was our first activity, I wanted to build a positive team environment where everyone worked together towards a common goal, there was no competition (to benefit our early-career members), and most of all have fun. To this end, an escape room seemed to fit the brief perfectly, however I wanted to avoid buying dozens of lockboxes and there was no open source options ready to go online that fit my vision. So I built this project to serve as the central repository of puzzles and answers that the participants would interact with.

## Overview: how does it work?
This activity is extremely versatile so every run will be different! In general, the participants will (ideally) enter a room and be confronted by the Big Bad Evil Genius (BBEG) who has designed some sort of device that will cause problems for the team/city/world, and the only way to interact with the device is using what appears to be a terminal (but is actually a Shiny app in a full-screen browser). A carefully constructed monologue from the BBEG will be the only clue for the participants to know where to start and following the monologue, the terminal is activated and the countdown timer begins. 

Through trial and error, the participants will eventually figure out that the device has various modules that must be deactivated in order to reveal the abort code. The code to deactivate each module is hidden behind a challenge (e.g. puzzle/coding/maths problem) that they must solve in order to deactivate each module, which provides a portion of the abort code that once combined finally deactivates the device. You should aim to run this activity over a few hours so the participants aren't too stressed and can focus on completing the puzzles (dependent of course on the number of participants, puzzles and their difficulty).

## Thank yous
This activity was built using a number of frameworks, software and pre-existing puzzles, including:

* [R Project for Statistical Computing](https://www.r-project.org/)
* [Shiny](https://shiny.rstudio.com/)
* [JQuery Terminal](https://terminal.jcubic.pl/)
* [Jakub T. Jankiewicz's CodePen example](https://codepen.io/jcubic/pen/BwBYOZ)
* [LoadingBar.js](https://loading.io/progress/)
* [Project Euler](https://projecteuler.net/)

This project wouldn't exist without the contributions of these open source developers/projects. Thank you!