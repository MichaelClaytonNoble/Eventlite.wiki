# [Eventlite](http://eventlite-mako.herokuapp.com/)
[<img src="https://raw.githubusercontent.com/MichaelClaytonNoble/Eventlite/main/app/assets/images/favicon.png" width="120" height="120">](http://eventlite-mako.herokuapp.com/)

## Introduction

Eventlite is a clone of the self service ticketing and event promotion website. Anyone can create or find events to attend that they have a passion for or to enrich their lives. Events range from fundraisers to gaming competitions to live music events and guitar lessions. Events can be virtual or in person. 


## Technologies
### Frontend 
 * React.js
 * Redux.js
 * SCSS
 * HTML5
 * Javascript

### Backend
 * Ruby on Rails -v: 2.5.1
 * JBuilder
 * Postgresql

### Hosting
 * Heroku
 * AWS
 
## Landing Page
The landing page welcomes users and shows the most relevant events based on recent events and the date. The featured events section presents users with ideas for events that they may want to explore. 

![Landing Page](https://user-images.githubusercontent.com/31423958/116609735-96749080-a8e9-11eb-95f8-81bddf073296.gif)

## User Authentication
** Users can sign up, sign in, and sign out.
 * A demo account is available to try login and test all the Eventlite features
 * Error messages will be displayed if there is an error signing up or in. 

## Browse
Users and visitors can browse through events. The browse page provides the following filters: multiple date options, categories, event title, event location, and price.

## Create Events
Logged in users can create events that will appear on the website. The event creator can also create multiple tickets to sell for other users to register for the event. 

## Managing Events
Logged in users can edit event details or delete their events on my Manage my events page. Events in this menu can be sorted and displays relevant information like the total amount of remaining tickets and the amount of revenue generated through ticket sales. The events are marked as incomplete if there are no tickets created yet for the event or past if the event is in the past. 

# View events
The full event details are displayed on the event show page. Here users can register for the event by purchasing tickets. Other similar events are provided to the user at the bottom of the page. 


## Future Provisions
- [ ] Google Maps integration
  * Event location will be more specific. Events in the same location as the visitor or user will be recommended first.
- [ ] Search Bar
  * Users can search the events by address or location.