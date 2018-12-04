# Post Mortem

## SSIS Book Club
Mattias Wickberg
2018-05-19

## Abstract
As an opportunity to consolidate knowledge and developing new skills in the form of a ten week, 200 hour project, a website for storing, rating, recommending and discussing books was developed. The target audience consists of teachers and students at a high school in Kista, Stockholm, who have also been a part of testing the product during development. The work flow followed a Scrum method. The main lessons from the project is: Plan properly, prototype properly, and make use of your prospective users in testing. 

## Introduction
For a large part of my life, my raison d'etre has been literature, whether it be reading it myself, writing to get my inner demons an outlet, or to teach students to read and write. My profession is teaching Swedish and English, both language itself and literature. A lot of my friends didn't come into reading until a few years after school, and they all say the same thing - how much easier thigs would have been if they had discovered the joy of reading earlier. But as a teacher it can sometimes be hard to help students find the joy in their own reading development, and make sure they complete their assignment and get passing grades. The website in this project will not in any way solve this project, but its main purpose is to provide some scaffolding for the teachers and students at the school I'm working at. 

## Background
Stockholm Science & Innovation School is a technology focused upper secondary school. One of othe school's main struggles is the fact that most of the students don't read. They have a hard time getting through long text, understanding subtext, their vocabulary is limited and their grammar is hindered by a lack of exposure to complex syntax. Getting students to read is pretty much the one thing every teacher can agree on is needed, wether it's math teachers, programming teachers, or language teachers. As a way of promoting reading as something that we can do not just because the Swedish teacher forces you the school has recently started a Book Club, with the focus of finding thought-provoking, fun, interesting books to work with. As a part of this work, this project was aimed at building the first version of a website for the Book Club, where teachers and students can discuss, promote and gather around the books that they read.

### Goal
The goals of this project were primarily threefold: To learn a framework, to get to try out the knowledge aquired through the last year of web programming studies, and to develop a first version of a website that we may want for the school. A fully functioning website that would meet the demands of both teachers and students seemed like a too ambitious goal for 200 hours, but a version that is enough to start working in, and to then continuously keep developing seemed like it could be done. Learning a framework felt like an imperative in the current climate of web development, but I chose Vue instead of one of the really big giants of frameworks, because it seemed to suit my purposes well - I'm not looking to work as a web developer, butrather to build small projects and tools for myself and my colleagues, and for that purpose Angular and React feel bloated. 

### Workflow
The project follows the basic tenets of the Unified Process, where the project has been first structured with a product backlog, and then divided into a series of smaller interations, each consisting of roughly 20 hours' work. The first two iterations (the inception phase) were focused on planning, learning vue, and setting up the basics for the development and production environments. 

These were then followed by two iterations (Elaboration) where I, while continuing to learn vue, set up the basic functionality such as accound creation, login, api calls to the swedish royal library,  google book search, and basic page structure. These sprints covered most of what I thought I would get stuck on and have trouble figuring out. 

After this, three iterations (construction) went to the high priority functionality that was needed for the web page to be of any practical use to anyone, which then left me with another three iterations (construction, transition) to work on lower priority functionality, bug fixing, user testing and wrapping up the project.

### Technologies
The site was build with Vue.js as framework for the client side, with vue-cli and webpack in order to learn the tools a bit more in-depth. All code was written in Visual Studio Code, with extensions for Standard JS and Vetur. On the client side, bootstrap vue was used, mainly because I wanted to try bootstrap out never having worked with it previously. Axios was used for making calls to the server, and vue-router to navigate the components client side. Vue-session was used to keep the session alive on the client side. 

The server was written in Node with Express. Passport.js was used for authentication, and bcrypt for password hashing. Pm2 was used both in development and production to maintain the server. The databased used was MongoDB, with mongoose for communication and Mlab for hosting. 

The production environment was Digital Ocean, with a ubuntu server with the server running behind an nginx reverse proxy server. Binero is where I have my personal web page, which I used as the adress to the live server (I'm not currently using it).

Libris was used to get book information via xsearch, and was intended to be used also to find out which books were versions of the same - however the second API seems to be dead at the time of this project, and I couldn't get any connection to it at all. Google books API was used to get images for the books, though their limits means I couldn't solve getting covers for searches but only when a book was added into the database. For further development of the site, this should be solvable thought it may require payment. 

#### Development tools
- Webpack
- Vue-cli
- Github
- Visual Studio Code
- Vetur (Vue extension for VS Code)

#### Client side
- Javascript, HTML, CSS
- Vue
- Bootstrap-vue
- Vue-router
- Axios
- Vue-session

#### Server side
- Express.js
- Node.js
- bcrypt
- passport.js
- pm2

#### Database
- Mongoose
- MongoDB
- Mlab

#### Testing
- Jest
- Standard JS

#### Production
- DigitalOcean
- Nginx
- Binero

#### External APIs
- Libris xsearch API
- Google Oath2
- Google Books

#### Sources for knowledge
- Stack Overflow
- Medium.com
- Macrae, Collum (2018), Vue.js Up & Running, O'Reilly

## Positive experiences
The project has mainly been a very good opportunity to consolidate and develop the knowledge I have aquired during previous courses, and as an opportunity to learn to work with a framework. Working with vue has been a pleasant experience (although at times extremely frustrating). It's definitely a framework that suits my own purposes, having no desire to become a professional developer and thus not needing the behemoth frameworks of Angular and React. Vue is probably something I will continue working with in the future!

It was also very refreshing to get help with the framework for a project, but the freedom of choosing what to delve into. The structure of working in sprints, based on a product backlog and a risk analysis was a way of working that suited me very well. It gave much needed structure and an opportunity to plan ahead, which is imperative for me to balance my studies with a full-time job. This is the course I have spent the most time on of all in this programme, and yet I have never felt stressed out during it since I had control and the chance of seeing the pitfalls ahead. 

It was also nice to work with a project that has a real target audience, which gave me the opportunities to talk to my own students and ask them what they wanted before planning the project, and to get real feedback from proper user tests, which is a completely different experience than trying to test yourself, or with fellow students in the same course. 

I am in a sense very proud of what I have accomplished! It's not quite the polished product that I would like it to be, but it's more than I had thought I would have time for in these few weeks. I'm very grateful that I took time planning and replanning during the project, because I really needed that structure for this work. 

## Negativa erfarenheter
As always, finding time has been a challenge for me, especially time when I wasn't exhausted. There are mistakes that I have made during this project that are largely due to doing too much of the work late at night after a full work day. However, I chose to study while working full time, and to some degree the exhaustion is probably mitigated by me being a bit older, more experienced and structured than most university students. 

One thing that I had planned and that I didn't really follow as much as I wanted is TDD. My original plan was to really try to write tests first, but in the end, I did that for less than half of the functions for the site. When I was a bit pressed for time, or too tired, I simply didn't have the patience to write the test code. 

Something that did cost me time was finding the balance between what to to with vues functionality, and what to do server-side, and how the flow of information between vue components and server should be. I decided not to try to figure out vuex when I started this project - it was a bit overwhelming at first anyway, but I partly regret that decision. 

A final regret is that I didn't prototype properly. I made some sketches, had some ideas, but I didn't really make proper prototypes and user tests with these prototypes during this project, and I really should have. I'm fairly sure I would have saved at least some time, and especially would have meant a bit more peace of mind during development, since the goal would have ben clearer. 

## Conclusion
In conclusion, this has been a very good experience for me in many ways! I'm very happy with what I have done, and I feel much more confident in my abilities to do this kind of work now, and assured that I can use these skills to help build the tools for my profession. I have learnt a framework that I want to keep learning in depth, since I have yet only swam the surface waters of it. Next vue project I will take a look at vuex as well, which I chose not to this time, but in the end I probably should have. 

If I do decide to keep developing this site, which largely depends on whether my students and colleagues want me to, then the way forward is to move the whole project to the school's server, including the database, implementing the two functions that I had planned but didn't prioritise, rewriting some of the code that I wrote early on, fixing problems with mobile versions, and then developing based on continous feedback from users. 


