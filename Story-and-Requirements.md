## Story
I went to Antalya at the start of my first work for a Technology & Innovation Conference. The conference was held in a 5-star hotel, and we spent three to four days there with the entire Turkish office and some other Denmak and UK employees. The first two days were dedicated to talks on best practices in software development, new technologies, and software development techniques such as scrum.  Following the talks, each team established a booth to discuss their team, what they do, and their roles. I and one of my colleagues were chosen for our team. Because we weren't prepared for the presentation, we drew diagrams in paint to show our software structure and team. I was in charge of explaining EDI to foreigners.It was a pleasant experience to meet new people and exchange expertise. Following the talks, I was the EDI guy for others to contact if they needed anything from my team. After all of the lectures and knowledge exchange, the conference concluded with a fantastic party. 


## Functional Requirements
### 1. Technical requirements
1.1 The software shall be accessible via browser. 
1.2 The software shall be accessible from the public internet.
1.3 The application should be served as a docker container.
- The application shall be locally deployed using docker configurations provided.
- The application shall have an admin panel.
- The Django Data Base objects should be visible from admin panel. 
- The admin panel in the application should provide Data Base control (**add**, **delete**, **edit**).

### Profile Management Requirements
- Users shall be able to sign up to the application using their "**First Name**", "**Last Name**", "**username**", "**email**" and "**password**".
- Users shall login the webpage using Username and Password they created. 
- Users shall be able to add Biography to their profile
- Users shall be able to Edit their First Name, Last Name, email and Biography.
- Users shall be able to logout from a profile and login via another profile as they wish.
- Users shall be logged in for a period of time unless they log out from the app or they stay inactive for too long.
- Users shall be able to view their own profiles.
- Users shall be able to view others profiles.

### Post and Review Requirements
- Users shall be able to enter "**Title**", "**Story**", "**Time**" and "**Place**" information for a story.
- Users shall be able to post stories. 
- Users shall be able to view stories.
- Users shall be able to see all of the stories posted in their home page.
- Stories should be listed in the home page and profile page.
- Each user shall be able to post as many stories as they wish.
- When a user is deleted all of the related stories shall be deleted too.
- Users shall be able to use google map on the story review page to see the place from the perspectives "**Google Maps View**", "**Satellite View**" and "**Street View**"

### Story Interaction Requirements
- Users shall be able to comment on stories.
- Users shall be able to like others stories.
- Users should not be able to like their own stories. 
- Users shall be able to view comments for a specific story along with the author of the comment.
- Users shall be able to see the number of likes and comments from home page and profile page where stories are listed.

### Follow Managment Requirements
- Users shall be able to follow other users.
- Users shall be able to unfollow other users.
- Users shall be able to see the list of users following a specific profile.
- Users shall be able to see the list of users followed by a specific profile.
- Users shall be able to follow/unfollow others from their profile page.
- Users shall be able to follow/unfollow others from the follower/following pages from a specific profile.
- Users shall be able to see the number of followers/following of a user from their profile page.

## Non-Functional Requirements
### Security
- The personal information of the users should be kept secret. 
- The access to the hosting server shall be kept limited.

### Accessibility
- The software shall be accessible for more than 100+ users at the same time.

## Adaptability
- The system shall be scalable for future integrations and development. 
- The system shall have ease of integritibility for add-ons and plug ins. 

## Ease of use
- The application shall be easy to use for users to navigate between pages.
- The application shall provide easy to understand labels for users to interact with when using system functionalities.