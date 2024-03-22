# Functional Requirements #
This list is functional requirements for a web application called Studyhole. Studyhole is a content management software for anyone who is interested in studying, researching or simply discussing regarding to their studies. It allows people to create or join communities which their interests belong to.

Requirements for Studyhole project has been set in a hierarchical order. Requirements are ordered from general to specific. System as the main group, sub-groups are rather sub-systems. All definitions are listed in glossary

Partially [EARS format](https://alistairmavin.com/ears/) is applied on these requirements

### Table of content
1. [System -Functional- Requirements](https://github.com/Oguzoz1/swe573-ozuer/wiki/Functional-Requirements#system--functional--requirements)
2. [User Requirements](https://github.com/Oguzoz1/swe573-ozuer/wiki/Functional-Requirements#user-requirements)
3. [Community/Post Requirements](https://github.com/Oguzoz1/swe573-ozuer/wiki/Functional-Requirements#communitypost-requirements)
4. [Glossary](https://github.com/Oguzoz1/swe573-ozuer/wiki/Functional-Requirements#glossary)

## System -Functional- Requirements ##
Generalised requirements for the system. Fundamentally capturing what the system is overall and describing general functions for sub-systems.
1. The system shall have users, representing individuals who interact with the platform.
2. The system shall have a registering and login system for individuals who want to be a user.
3. The system shall have communities, where users interact through creating a post, commenting on posts, giving positive and negative votes through up and down arrows.
4. The system shall allow users to create communities by providing a name, description, and privacy setting (e.g., public or private).
5. If an individual wants to view the content of the website, then they shall register as a user.
6. The system shall provide forms, templates and interfaces when users intend to create posts, communities, and comments, with fields for contents, titles, and primitive data types.
7. The system shall allow community creators and moderators to create custom post templates with predefined formats and fields.
8. The system shall not support communities within communities.
9. The system shall have a reporting system that is intended for users to report any other user to the system.
10. The system shall have a search function to be used for searching users and communities.
11. When any type of user searches another user, a new page shall list display names or used the display names.
12. When any type of user searches a tag, a page shall list communities that have the tag.
13. When any type of user searches a community by name, a new page shall list communities with that name or used the name within their name.

## User Requirements ##
1. Identity for a user shall be established through a unique username or email address along with optional profile information.
2. When users open registration page, registration system shall have fields for email, display name and password.
3. When an individual logins as a user, login system shall ask for email and password.
4. The system shall support different types of users, that includes, regular users, community owners and moderator.
5. Any type of user shall have ability to join any community and leave the communities they joined.
6. Any type of user shall have ability to create a community.
7. Any type of user shall have ability to create a post and send comments to posts within the community they joined.
8. Any type of user shall have ability to follow other users within the system. 
9. Any type of user shall see activities of other users within the system.
10. Any type of user shall have a profile page containing personal/profile information and activity history.
11. Personal/profile information in any user's profile page shall include profile picture, display name, stats (StuPoint, Number of posts and number of comments), field of study and a list of joined communities. 
12. Any type of user shall have permission to change field of study and profile picture in their profile settings.
13. Profile settings for any type of user shall be available in their profile page, bottom right of their personal information.
14. When any type of user forgets their password, the system shall provide a button in login-page to send provided email to change password.
15. The system shall have moderator permissions to allow moderator-type users(they become moderator-type after they are given moderator permissions) to regulate user-generated content through allowing moderator-type users to delete community posts, comments on posts and ban users from their respective communities.
16. Moderator permissions shall allow permission owners to create templates for community posts.
17. Community owners shall possess moderator permissions, choose users to give or remove moderator permissions, transfer ownership of the community and archive the community.
18. When a community owner wants to archive the community, the system shall provide a button within community settings which exists in community home page as a button.
19. When a community owners wants to grant moderator permissions to a user, community owner shall find the designated user from the member list within the community settings page.
20. Moderator-type users shall possess moderator permissions to regulate user-generated content within their respective communities. 

## Community/Post Requirements
1. All communities shall have a unique name.
2. A post shall be a piece of content created by any type of user within a community, containing text, media or links, which the post shaped by the community post template.
3. A community post template shall be a created template other than default one, by users with moderator permissions, which shall have custom fields that can be added by the moderator permission owners. 
4. The system shall allow communities with same purpose to exist.
5. When a user wants to create a community with an existing community name, the system shall give a pop-up that warns the user that the name is already taken.
6. When a user wants to create a post within their community, the system shall allow the user to choose from available post templates within a new page that appears after clicking create post button.
7. When a community owner type of user deletes the community, the system shall archive the community, making the data readable by the author user but not writable. 
8. When a user creates a community, the system shall have community privacy settings to have an option to set the community private or public in community creation section. 
9. When a community is private, the system shall prevent non-member users to see the community on the website unless invited by the owner or moderator.
10. When a community is public, the system shall allow any type of user to see the community.
11. A community shall have ability to have multiple owners.
12. While community owner type user is leaving their own community through leave community button in community home page, the system shall give an error pop-up that warns the owner to transfer the community ownership before leaving the community.
13. When a user wants to vote a post or comment, user shall press up and down (respectively: like, dislike) arrow button attached to the post or comment. 
14. When a user intends to edit their post or comment, user shall press "edit" button that is attached to their post or comment. 
15. When a post or comment is edited, post or comment shall have a timestamp and edit mark.
16. When a user creates a community, the system shall open community creation page.
17. Community creation page shall include must be filled fields for name, tags, community type (public vs private), community description, and a button to create the community.
18. If community creation page has a missing field, then the system shall give a warning above the missing field stating that, it must be filled.
19. When a user presses create post button in community home page, post creation page shall be presented with a default post template. 
20. While a user creating a post, community post templates shall be presented through a dropdown menu right above the post GUI.
21. When a user chooses a template from the dropdown menu while creating a community post, the system shall refresh the default template with the chosen one.
22. While a moderation permission owned user creating a new community post template, must be filled fields of template name and description shall be filled by the user.
23. While a moderation permission owned user creating a new community post, the system shall provide ability to add a custom field with a name and type.
24. Community shall have a community setting page. 
25. Community setting page shall provide a section for moderator-permission owners to delete and add post templates.
26. Community setting page shall provide a section for community owners to transfer community ownership to another user.
27. Community setting page shall provide a section for community owners to change name and description of their communities.
28. Community serring page shall provide a section for moderator-permission owners to ban or unban users in the community.

# GLOSSARY


| Term         | Definition                                                                                                                                                                                |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| User         | An individual who interacts with the Studyhole platform. Users can register, log in, create communities, create posts, comment on posts, vote on posts and comments, and perform other actions within the system.                               |
| Post         | A piece of content created by a user within a community on the Studyhole platform. Posts can contain text, media, or links and are typically related to the topic of the community they are posted in.                                                   |
| Comment      | A response or reply to a post made by a user within a community on the Studyhole platform. Comments allow users to engage in discussions and provide additional context or feedback on posts.                                                          |
| Upvote       | A positive vote given by a user to a post or comment on the Studyhole platform. Upvoting indicates that the user likes or agrees with the content and can help increase the visibility of the post or comment within the community.          |
| Downvote     | A negative vote given by a user to a post or comment on the Studyhole platform. Downvoting indicates that the user dislikes or disagrees with the content and can affect the visibility of the post or comment within the community. |
| The System   | The Studyhole web application itself, encompassing all the functionality, features, and components that make up the Studyhole platform, including user registration, community creation, post creation, commenting, voting, and moderation tools. |
| Moderator    | A type of user with special permissions on the Studyhole platform. Moderators have the authority to regulate user-generated content within their respective communities. This includes tasks such as deleting posts and comments, banning users, and creating post templates. Moderators help maintain community guidelines and ensure that discussions remain productive and respectful. |
| Banning      | The action of preventing a user from accessing or participating in certain features or functionalities of the Studyhole platform. Banning is typically carried out by moderators or administrators in response to violations of community guidelines or terms of service. |