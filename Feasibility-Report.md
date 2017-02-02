## Languages

The language we will be implementing is Ruby. We chose Ruby due to its simplicity and object oriented nature. Ruby will be used to create the model and controller, and will be responsible for the core functionality of the application. We will also use the markup language of HTML along with the stylesheet language CSS to create the view.

## Frameworks/Libraries

The frameworks we will be using is Ruby on Rails and Bootstrap. Ruby on Rails will be the primary framework for building our web application. Rails is equipped with a large library known as Gems that will aid us in developing the application. Bootstrap is a front end framework that will primarily be used to design the user interface. Javascript and Ajax will allow us to reduce the amount of time needed to refresh a page, thus increasing the speed of the application.

## Code Repository Organization
    
Our code repository will be organized with multiple branches. Our master branch will contain only deployable code. We will use this branch only for finalized releases starting with sprint 1. We also have a developer branch which will contain our project after we combine each member’s portion of their work. This branch will be mainly used to debug the program and solve any merge conflicts that arise. Finally, we also have three separate branches, one for each member of the group. For these branches, we will be able to push what we have done with the project up to the developer branch so that it does not conflict with the other members’ code. This also prevents any conflicts with pulling and pushing the code as each member can safely do so without damaging the master version or the developer version of the project.

## Database Information
    
We are using PostgreSQL for our database system. This decision was based on an attempt to homogenize our database system with Heroku as it already uses the same database. Therefore for ease of use we decided to use the same system.

## System Organization
    
The basic organization of the system will be client and server. Our web application will be deployed on Heroku where the service will store a local copy of our project. The client connects through Heroku to reach our application and utilize it.

## Protocols

HTTP is a standard protocol that will be used to connect our application to the internet. 

## Development Environment
    
We will be using our personal computers to do the majority of the development with both Windows and Mac operating systems. RubyMine is our IDE of choice along with text editors such as Sublime and Atom.


## Solutions for Non-trivial Requirements
    
One non-trivial requirement is the deployment of our application to mobile devices. One possible solution is to use Bootstrap. We can optimize Bootstrap to modify the web application to be mobile friendly.
    
## Division of Labor

Due to our inexperience with creating web applications, we do not plan to assign different roles in the beginning. Instead we plan on developing the application together and once we establish a deeper understanding, we will specify individual roles and assign them accordingly. 


## Schema

https://drive.google.com/open?id=0B6NXrmylxf5RclZadzZPQlRmY2c

This is our schema as of now and it is subject to change as development of the application continues. We intend to have a User entity that uses both an Email Address and User ID (Username) as the key. The Activity will be a weak entity and will have Name as its weak key as well User ID and Email Address as its foreign keys. 

## Team Work Policy

The source code repository will have various uses. One use will be version control, this will prevent any accidental damage to the main project. The source code repository will also be used to merge each team member’s code. Team meetings will be scheduled two times a week, and code integration will occur once a week. We will also meet with the customer once a week on Fridays to update them on our progress.

## Sprint Planning

_Sprint 1:_
* Be able to create and delete activities
* Create “bubbles” that keep track of time
* Create a basic user login account


_Sprint 2:_
* Create activity hierarchy
* Display total time of an activity
* Organize user interface layout

_Sprint 3:_
* Generate report 
* Complete user login accounts and authentication
* Clean up web application and optimize for mobile devices
