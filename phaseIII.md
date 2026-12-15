# [QuickCop](https://github.com/ChicoState/quickcop/wiki)

# Phase III: Usability Evaluation

## Introduction

QuickCop is an application used for setting alerts on products and browsing for them. The notifications are based on the user's settings, like if they want to be notified of a good sale or when the item is back in stock at a specific store. 

During our previous phase, Phase II, we focused on evaluating our wireframes and seeing what could be improved. We also did cognitive walkthroughs with three evaluators from outside our team to see how users would use our app and see if any problems may occur. Furthermore, we gathered informal feedback from fellow software engineering students during a demo of the app.

For Phase III. We used the feedback and knowledge from the previous phase to further develop our wireframes and turn them into a prototype. This included adding more frames for missing pages and creating interactions for the frames. Using this developed prototype, we conducted a user test with students from the CSCI 431w course to see how user would interact and finish tasks on our prototype. We gathered data through the user test to identify faults and strengths of our design. We also gathered opinions like what features could be added to the app. 

## Methods

### Usability Evaluation

For this phase, we conducted a usability evaluation or user tests to determine what areas of our prototype could be improved. Our goal was to see and understand how users interacted with our prototype, what they found confusing, and what part of the prototype was good. We used a formative usability evaluation approach since we wanted to find issues and get feedback that could help us improve our prototype rather than evaluate a complete product. To run these evaluations, we first generated a Prototype, filled out an IRB form, created an informal consent form, and made a protocol for the study surveying. That protocol gives a structure and script for the evaluation, including the tasks, questions, and the data we measure. We also had user think out loud as they were evaluated so we know what is going through their mind. This was to see if there were any confusions. 

A total of 6 participants participated in our evaluation; they were from our CSCI 431w course. The first thing we did was have them read and sign the consent form. Before beginning the tasks, we collected some background information about the participants. We gathered their spending habits, if they collected anything, if they had FOMO(Fear Of Missing Out) and their age. We also asked if they had any experience with a similar tracking site/app. These Background questions were for giving us context on what types of people like our app and use it best. Participants were then asked to complete 10 total tasks that showed different ways someone might use QuickCop. 

Task 1 was to get users to make sure their watched items would save; we intended for them to create an account and sign in. The task was used to make sure users would know that signing in saves their items. Task 2 had them search up and find a pair of shoes to then click watch on. This is to make sure users understand the basics of the app and can figure out how to watch a product. Tasks 3 and 4 both had to do with changing an item's watched alert settings, specifically making sure it alerts when back in stock and it only alerts when back in stock at a specific store. These tasks were to make sure users understood some of the more specific uses of the app and would be able to use them. Task 6 also had to do with alert settings having the user make the alert only send when the product goes on a big sale, it reveals the same as 3 and 4. Task 5 was for them to find Legos which they could find from both the categories and stores section. This task revealed users could understand the hamburger and dropdown menus, and that they would understand where to go. Task 7 had the user click to unwatch one of the watched products. We had this task so we would know that where we stored our watched products made sense to users and that they understood how to unwatch one. Task 8 had them find the Popular products page which let us know if the see more and hamburger menu access to popular items was a good practice. Task 9 had them change their phone number. It showed us if the settings were in a good location and was where they would go to do that. Lastly task 10 had them sign out so someone else could sign in. This one was mainly for making sure our sign out method followed other practices users had experienced before. 

For each task we took notes on how each participant navigated through the prototype, their comments about the task and the process of getting to or completing the task, and their ratings for ease of use and satisfaction. 

After completing all 10 tasks, we asked them debrief questions about their overall experience with the QuickCop prototype. We asked what could be improved, features that they liked, and additional features they would like to see. Users were also asked if there were any ui opinions they had like if there was a screen they wished they could reach from elsewhere. 

Below is the protocol we followed during our usability evaluation.
 - [Usability Test Protocol](https://docs.google.com/document/d/1Ry_NWfOs0p3vBM9DJhuN0SZT_-hgHo0Q2TEuuEooS74/edit?usp=sharing)

## Findings

The results of our usability evaluation were all positive. All 6 participants completed all 10 tasks. We had an average rating of 4.73/5 on how easy it was to do. The average satisfaction was 4.72/5. Task 1 and 7 received the highest rating with 5's for both. Task 3 received the lowest average difficulty rating with 3.83 and the lowest average satisfaction of 4.17 as well. All participants completed task 3 but had trouble finding the notification settings and understanding how to configure the alerts.

### Qualitative Findings

A common issue we noticed is that participants were sometimes confused on where to go to configure the notification settings. Some participants assumed that watching an item would automatically set up a restock notification, while others had trouble finding the settings icon. Another issue was that participants had trouble searching and filtering products. Some participants tried to use different methods to find a product and said they wanted more filtering options.

The issues aside, the participants generally liked the layout and navigation of QuickCop. Many mentioned that the hamburger menu made it easy to navigate. They also liked that many actions could be done with a few clicks. The design of the product was also very familiar to most if not all participants. They were able to use their previous experience with other applications to navigate. Another similarity between users was that multiple talked about adding a friends tab or some way to share their watched items, when we asked if there were any features they wanted.

The complete data collected can be found in our [spreadsheet](https://docs.google.com/spreadsheets/d/1dPD6ph2UQGoe5qBaVywuJ9CW4uJbHmmLTFNGqrhpBfw/edit?usp=sharing).

## Conclusions

Overall, our evaluation showed that QuickCop was pretty easy to use and that participants were able to successfully complete all the tasks. However, we were able to spot areas that needed improvements through this evaluation. 

One main change we would do is making the notification settings more noticeable. Some participants weren't sure what the difference between watching and item and configuring its notification was. If we provide clearer labels or make the notification settings more visible, it could help with this issue.  We would also recommend improving the search and filtering options. While unsure if the search was hard to see or if participants assumed search wasn't working due to it being a prototype, improving it will help regardless.

Having clear feedback when the users change their notification settings would help a lot as it would tell the user that something did happen and what they changed was successful. We showed this with our watch buttons as they changed from green to red. Implementing something similar to our notification settings would be a nice improvement. The only other recommended improvement at this time is to add that friends tab that users wanted to see. 

Although there are areas that could be improved, there are also parts of our design that we would keep. Participants liked the hamburger menu because it allowed them to easily navigate between different pages. We would also keep the simple layout and the ability to do stuff with only a few clicks. The watch and unwatch feature were another part of the design that we would keep as participants had good and positive feedback on it. 

To sum it up, we believe that the current design is a good foundation for QuickCop. The feedback and suggestions given to us during our usability evaluation will help us improve the areas that the participants found most confusing. 

## Caveats

There were some limitations to our usability evaluation. One limitation was the amount of people participating. We only had 6 people participate so the results may not accurately represent all potential users of QuickCop. Another limitation was the age range of our participants. All participants were between the ages of 21-27, meaning that we weren't able to gather feedback from a wider range of age groups.

Our evaluation was also done using a prototype instead of a completed application. Some features such as searching, filtering, and images/information for products were limited. These limitations may have affected how the participants used the product. We also noticed that some participants were able to complete later tasks faster and easily due to becoming familiar with the prototype through the previous tasks. That might have changed the ratings for some tasks. 

Although all tasks were completed, this doesn't mean that the design was perfect or had no issues. Some participants still experienced confusion or difficulty before completing the task.