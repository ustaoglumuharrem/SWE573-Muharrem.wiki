# Use Cases
* **Use Case 1:** User Registration and Profile Creation
* **Actor:** User
* **Description:** This use case describes the process of registering an account and creating a profile on the community platform.
* **Preconditions:** None
* **Basic Flow:**
1. User navigates to the community platform and clicks on the "Sign Up" button.
1. The user enters a unique username and a unique password in the registration form.
1. After submitting the form, the user is redirected to the profile creation page.
1. The user create profile by providing nickname,about:description,title/profession and photo of self.
1. The user saves the profile, and his/her account is successfully registered.


* **Use Case 2:** User Accessing Public Communities
* **Actor:** User
* **Description:** This use case details the process of accessing and exploring public communities on the platform.
* **Preconditions:** User must be logged in.
* **Basic Flow:**
1. After logging in, the user selects to the " Communities" section of the platform.
1. They scroll through the list of public communities or use the search feature to find communities related to their interests.
1. The user clicks on a community to view its content and discussions.
1. They can read posts, comments, and engage with the community without joining.


* **Use Case 3:** User Creating a Community
* **Actor:** User
* **Description:** This use case outlines the process of creating a new community on the platform.
* **Preconditions:** User must be logged in.
* **Basic Flow:**
1. The user logs into their account and selects to the "Create Community" page.
1. The user enters a unique name description and privacy policy of community.
1. The user selects the community type as "Public" or "Private" to determine accessibility.
1. After reviewing the details, the user confirms and create the community.

* **Use Case 4:** User Creating Post Template
* **Actor:** User
* **Description:** This use case outlines the process of creating post template within a community.
* **Preconditions:** User must be a owner or moderator of the community.
* **Basic Flow:**
1. The user opens the community and clicks on the "Create Post Template" button.
1. The user selects  type of fields and providing fields' name.
1. The user create post template.
1. The user publishes the post template, and it appears in the community's feed.

* **Use Case 5:** User Creating and Managing Posts
* **Actor:** User
* **Description:** This use case outlines the process of creating and managing posts within a community.
* **Preconditions:** User must be a member of the community.
* **Basic Flow:**
1. The user opens the community and clicks on the "Create Post" button.
1. The user selects the community's post template and clicks on the "Create Post" button.
1. The user fills post template.
1. The user publishes the post, and it appears in the community's feed.
1. Later, the user editds or deletes the post to include additional information or correct any mistakes.


* **Use Case 6:** User Evaluating Posts
* **Actor:** User
* **Description:** This use case describes the process of evaluating with posts and comments within a community.
* **Preconditions:** User must be a member of the community.
* **Basic Flow:**
1. The user comes across post in a community.
1. They read the post and find it helpful, so they upvote it.
1. They read the post doesn't like, so they downvote it


* **Use Case 7:** User Following Other Users
* **Actor:** User
* **Description:** This use case outlines the process of following other users on the platform.
* **Preconditions:** User must be logged in.
* **Basic Flow:**
1. The user is impressed by the user's contributions, they visit their profile.
1. On the user's profile, they click on the "Follow" button to start following them.


* **Use Case 8:** Kick Member
* **Actor:** Community Moderator or Community Owner
* **Description:** This use case describes the process of removing a member from a community due to violating community guidelines or other reasons.
* **Preconditions:**
1. The actor must be a moderator or owner of the community.
1. The community must have at least one member.
* **Basic Flow:**
1. The actor select to the community's settings or moderation panel.
1. They access the list of community members.
1. The actor selects the member they want to kick.
1. They confirm the action, usually through a confirmation dialog or button.
1. The system removes the selected member from the community.

* **Use Case 9:** Role Assignment for Members
* **Actor:** Community Owner or Community Moderator
* **Description:** This use case outlines the process of assigning specific roles or privileges to community members, such as moderators
* **Preconditions:**
1. The actor must be an owner or moderator of the community.
1. The community must have at least one member.
* **Basic Flow:**
1. The actor accesses the community's settings or moderation panel.
1. They navigate to the section for managing member roles.
1. The actor selects the member they want to assign a role to.
1. They choose the appropriate role from a predefined list.
1. The system updates the member's role accordingly, granting them corresponding privileges.


* **Use Case 10:** Inviting Users to Private Community
* **Actor:** Community Moderator or Community Owner
* **Description:** This use case details the process of inviting users to join a private community.
* **Preconditions:** Community must be set to private, and the actor must be a moderator or owner.
* **Basic Flow:**
1. The moderator/owner navigates to the community's settings or membership management section.
1. They locate the option to invite users and provide the usernames of the users they wish to invite.
1. The system sends invitation link to the specified users.
1. The invited users receive the invitations and can choose to accept or decline them.
1. If accepted, the invited users are granted access to the private community.


* **Use Case 11:** Viewing User Timeline
* **Actor:** User
* **Description:** This use case outlines the process of viewing a user's timeline, which includes posts, comments, and activities from followed users and communities.
* **Preconditions:** User must be logged in.
* **Basic Flow:**
1. The user selects their homepage.
1. The system fetches and displays a chronological feed of posts, comments, and activities from followed users and communities.
1. The user scrolls through the timeline to view the content and interactions.


* **Use Case 12:** Search Content
* **Actor:** User
* **Description:** This use case outlines the process of search content within the system based on specific criteria.
* **Preconditions:** User must be logged in.
* **Basic Flow:**
1. The user selects to the section of the platform where searching options are available.
1. They select the desired filters from the provided options, such as category, date range, community, or content type.
1. The system applies the searched context and updates the content display accordingly, showing only the items that match the specified criteria.
1. The user can further adjust or remove searched context as needed to refine their content view.
