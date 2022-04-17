## Project Area of Interest 

I think that for my project, I want to work on something like an app that can be a convenient service to people through AI. One problem that the project can relate to is conversion of file formats. Perhaps the loading times of the encoding and downloading can improve over repeated uses of the software through machine learning.<br>

A previous RCOS project that utilized machine learning is [AVA](https://docs.google.com/document/d/1NcnH-d1LEOJCKOWf0wcQzgwXNKCXDQXa8eBvAYidD2E/edit) (Analytics Voice Assistant). It's a chatbot that utilizes AI to communicate with its users after receiving input. I think that AVA's use of a database can be applicable to my project idea. </br>

There are a variety of libraries and open source tools for machine learning, such as TensorFlow and the Scikit-learn kit from Python. The end goal is either an app or web application that can convert file formats to other formats by the user's choice, and improve its performance through either repeated use or training. 

## Open Source Blog

### Week of 2/21 -  2/25
I learned of a popular open source project that is recommended for newcomers to work on for 2022 called Zulip. It's a real-time group chat app that utilizes an email threading model. The app is available on mobile as well. Its Github page has 66 contributors and 60 repositories, with a variety of programming languages such as JavaScript, Python, CoffeeScript, and more. You can host and run a Zulip server on platforms such as Ubuntu 18.04 Bionic and Debian 9 Stretch. 

### Week of 2/28 -  3/4
Skolplattform is a school app that was commissioned in 2013 that is meant to assist parents, teachers, and students in Stockholm, Sweden. Functionalities of the app include taking attendance and recording grades. It's used by over 600 preschools and 177 schools. However, parents and teachers have complained that the service provided by the app is horrible, with a 1.2 star rating. According to their comments, the app barely works and its way too complicated to use. One parent, Christian Landgren, decided to make a better, open source version of the app. As the CEO of Iteam, he began working on his own open source app around the end of November 2020 by first requesting for Skolplattform's API documents. Along with a team of other small developers, the final result was an app called Öppna Skolplattformen, meaning "Open School Platform". The app was released on February 12, 2021 on Github. 

To read more about this: please use this link: https://www.wired.com/story/sweden-stockholm-school-app-open-source/

### Week of 3/7 -  3/11
On December 15th, 2021, TikTok launched a test of their new live-streaming service, TikTok Live Studio. They wanted it to compete with the biggest live streaming platform, Twitch. Although it was only available to a few thousand users, members of the open source community found a problem with its licensing. They discovered that TikTok Live Studio was based on OBS Studio, which uses a GPL v2 license. However, the service itself was not GPL-v2 compliant. Notice of the issue became viral when a Twitter user named Naaackers tweeted that TikTok Live Studio was essentially a fork of OBS Studio on December 16th. 

Source: https://fossa.com/blog/does-tiktok-live-studio-violate-the-gpl-v2/

### Week of 3/14 -  3/18
Ingenuity is a helicopter built by NASA that is the first powered aircraft to fly to Mars. The CEO of Github, Nat Friedman, stated that over 12,000 contributors worked on Ingenuity's code. In celebration, he worked with JPL to place a newly made "Mars 2020 Helicopter Mission Badge" on the Github profiles of every contributor to Ingenuity. 

https://opensource.com/article/21/5/open-source-news

### Week of 3/21 - 3/25 (Lab 9: Module 10)

Marak Squires purposefully corrupted the open source libraries ````faker.js```` and ````colors.js````. These libraries are downloaded millions of times weekly, and many apps and websites rely on open source components like these. The commits Squires made isn't justified, as it essentially renders millions of projects that rely on these libraries useless, spewing gibberish letters and symbols relating to Aaron Swartz. This incident could cause other open source developers that have developed commonly used libraries to realize how much power they have in their fingertips. If the commits were less destructive, other open source contributors could have paid attention to Squires's message. His statement of no longer wanting to do free work will call into question the monetary benefits of making these open source components when they are relied upon by so many. Github could use this incident as an incentive to create stricter policies about changing your code. 

https://www.theverge.com/2022/1/9/22874949/developer-corrupts-open-source-libraries-projects-affected

### Week of 3/28 - 4/1
I created the `GETTING_STARTED.md`, which lays out the steps you need to do before you can start making contributions to the project. This includes setting up a Fitbit account and registering our Fitbit Dashboard as a web app. I finalized the GETTING_STARTED.md after the initialization of the project was changed to be set up with Docker Desktop. 

### Week of 4/4 - 4/8
I added a line to the `requirements.txt` that downloads the proper werkzeug package needed for the project to be run properly in Docker Desktop. I learned from our project lead, Liam, and implemented a line chart widget into the widget modal. I also added more components to the widget modal that allowed the user to choose which type of chart they want and the specific data type they want to see displayed in the charts. I added a date range chooser that allowed the user to choose a specific time range from their Fitbit data. Finally, I added a scatter plot widget to the widget modal. 

### Week of 4/11 - 4/15
I added a radar chart widget to the widget modal. I also added an input field for the user to name their widget, as well as a Plotly card that displays the widget name after the widget has been formed. Furthermore, I implemented a gauge chart widget that is linked to the gauge chart, where the user can choose a goal number for their datatype, and that goal will be shown as a red line on the gauge chart. I added chart padding to fix the labels, since they were a little cutoff, of the gauge chart and radar chart. I also created the contributions guideline and added templates for pull requests and issues. 

### Week of 4/18 - 4/22
This week I'm mainly working on our final group presentation. Below is something I learned about open source: 

Github Copilot is a "machine learning-based programming assistant". Its main purpose is to assist developers by auto-recommending lines of code or functions. Controversy has arisen with how Github Copilot's machine learning process works, as it uses public code on Github to train. The primary concern is that many projects that Github Copilot use is covered by copyleft licenses. An argument can be made that the program is derivative of these copyleft-licensed code. The main argument is that Github is not committing copyright infringement if the code that Github Copilot is using is hosted on Github. 

https://fossa.com/blog/analyzing-legal-implications-github-copilot/