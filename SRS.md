Software Requirements Specification
for
Social Networking System
Prepared by
Touheed Rahman(1621365042),
Md.Riazul Alam(1722107042),
Fazhnul Islam Chowdhury(1631641042),
Md.Omar Januk Chowdhury(1631729042)
North South University
CSE327
17. February 2020
i
Contents
Revision History 1
1 Introduction 2
1.1 Purpose . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.2 Intended Audience . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.3 Intended Use . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.4 Product Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
1.5 Risk Definition . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 3
2 Overall Description 4
2.1 User Classes and Characteristics . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.2 User Needs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.3 Operating Environment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.4 Constraints . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
2.5 Assumptions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 5
3 Requirements 6
3.1 Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3.1.1 Login/Logout . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3.1.2 Registration . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3.1.3 Chatbox . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 6
3.1.4 Update name/password . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.1.5 Add /Delete Post . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.1.6 Send Friend Request . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.1.7 Home page . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 7
3.1.8 Profilepage . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
3.1.9 SearchBox . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
3.1.10 Others . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
3.2 Non Functional Requirements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 8
Chapter 0: Contents ii
Appendices
9
A Glossary 10
1
Revision History
Revision Date Author(s) Description
1.0 16.02.2020 Fazhnul Islam
Chowdhury
- 1631641042,
Md.omar Januk
Chowdhury -
1631729042
Chapter 1 - Introduction
2.0 16.02.2020 Md.Riazul Alam -
1722107042
Overall Description
3.0 16.02.2020 Touheed Rahman -
1621365042,Helped
by All
Requirements
2
Chapter 1
Introduction
1.1 Purpose
This software Requirement Specification (SRS) documents key specification, functional and nonfunctional
requirements of social network service. Social networking sites tend to share some conventional features. Most
often, individual users are encouraged to create profiles containing various information about themselves. Users
can often upload pictures of themselves to their profiles, post blog entries for others to read, search for other
users with similar interests, and compile and share lists of contacts. In addition, user profiles often have a
section dedicated to comments from friends and other users. To protect user privacy, social networks usually
have controls that allow users to choose who can view their profile, contact them, add them to their list of
contacts, and so on.
1.2 Intended Audience
The project is intended to all kind of people those who are egar to use social network.As a result people can
easily communicate with others.In every sort of society like office , classroom , friends group even meeting
can be held there. The goal of this project is to make a well developed communication system which is social
networking.
1.3 Intended Use
The primary focus of this social networking site to communicate with others. The social networking website is
an online community designed to make social life of students more active and stimulating. The social network
can help one maintain existing relationships with people and share pictures and messages and establish new
ones by reaching out to people one ha never met before.
1.4 Product Scope
• Purpose The objective of this software is to completely automate the following processes. •The main
objective of the project is to establish a network among the people residing in a specific community all the
information can be easily accessed and shared among the people. • This system provides users to send scrap
messages, images, and music files to their friends. User can maintain the scrap book whatever scrap he has
send to users. •The system provides users to upload the photos so that user can maintain own album. • This
system provides user to join the communities according to their scenario. • This system provides the user to
Chapter 1: Introduction 3
maintain their friend list and user can update their friend list. • This system provides user to send invitation
to another friend to join the community or group and can add to their friend list for future. • Benefits • One
of the many advantages is that you can connect with lost classmates, lost family members on social networking
websites. Simply type in a name and you might see a picture of someone that you haven’t seen in years. •
Another advantage of social networking sites that’s not to be overlooked is the career advantage. By posting
information about yourself and your work history, you may just get some job offers. Not only that, but you can
even make sales, if you have a business. Some networking websites even allow you to buy advertising space on
other people’s site pages, showing your work to many people at once. • As if all of that weren’t enough, social
sites are just a fun way to kick back and relax. You can write on your web page or post pictures on your wall.
You can even compete against friends in various games that are a lot of fun. • Stay in touch with contacts,
reach out to new people, and show the community you care about company-to-client communication!
1.5 Risk Definition
There is no financial risk at a tall for the user of this website though Some security measures are provided to
the application account holders such as account holder must give his/her account id and password to login.
Other than that security to user’s personnel details and photos and video galleries.
4
Chapter 2
Overall Description
2.1 User Classes and Characteristics
The main user of this system will be all the people who have basic knowledge of English and using internet.
2.2 User Needs
In this age communication between student is very much needed.The social networking website is an online
community designed to make social life of students more active and stimulating. The social network can help
one maintain existing relationships with people and share pictures and messages and establish new ones by
reaching out to people one ha never met before.
2.3 Operating Environment
This will be a web based application.We will use
• PHP
• javascript
• HTML
2.4 Constraints
• We must solve the problem in 3 months.
• Budget and time restrictions.
• Resource limitations.
• We have to made a web application so that it can be used in all environment.
Chapter 2: Overall Description 5
2.5 Assumptions
• User knows English
• User have internet services
• User’s device support internet service
• User can use internet browser
• User at least has one device (Computer or Smart Phone)
6
Chapter 3
Requirements
3.1 Functional Requirements
3.1.1 Login/Logout
• As a user I want a login /logout system.So that I can have particular Profile.
• Do you want to use mail to login ?
• Yes.It will be better
Requirement
• Email
• Password
3.1.2 Registration
• As a user I want a page to register .So that Everyone can not access without giving information
• What do you need to register?
• First name,Last name, email,Password
Requirement
• First name
• last name
• Email
• Password
3.1.3 Chatbox
• As a user want a chatbox so that I can communicate people.
• Is the chatbox should be particular or group?
Chapter 3: Requirements 7
• Particular
Requirement
• Particular Chatbox
3.1.4 Update name/password
• As a user I want a settings for update my name and password
• Do you need old password to renew password?
• Yes
Requirement
• Settings for update password/name
3.1.5 Add /Delete Post
• As A user I want a system So that I can post anything and later can delete it.
• Do you need shareable option for that?
• Yes.
Requirement
• Add post
• Delete post
• Shareable button.
3.1.6 Send Friend Request
• As a user I want Send friend Request System .So that everyone can not be my friend.
• Do you want a notification box to see it?
• Yes
Requirement
• Send friend request option
• Notification box
3.1.7 Home page
• As a user I want a Homepage So that I can see every post of my friends
• Is it the main page or Side page of the site?
• Main Page
Requirement
• Homepage
Chapter 3: Requirements 8
3.1.8 Profilepage
• As a user I want a profile page to do post ,see my post.
• Do want to like ,comment Section?
• Yes and Del post option too.
Requirement
• Profile page
• like option
• Comment option
• Delete option
3.1.9 SearchBox
• As a user a want a search box to find my friends.
• Do you need name or something to search?
• Name
Requirement
• Searchbox.
3.1.10 Others
• We can add option to improve our project
3.2 Non Functional Requirements
1. Like post
2. Comment post
3. Share post
4. Notification
5. Add profile picture
6. Post title
7. People who can see it option
8. Others
Appendices
9
10
Appendix A
Glossary
Its a Social Network Base web application.We will use php ,javascript,Html to complete it.It will hold in
localhost.We will not use any online storage to do this project. We already define How the application would
be make.Again There is always second option to change data Which is the database itself.Because we can
control it again.We will try to add some feature to in case of making our application better.Again it will be big
project.So may be we need online help to do this.Again it will in considerable mode.Again this application can
also help to do future project.Thats why we selected it.We will try ore level best to complete all the features
of the application.

