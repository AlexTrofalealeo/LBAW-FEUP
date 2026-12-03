# ER: Requirements Specification

> **NewsNet** is a web-based collaborative news management platform, developed by a group of students in the context of the LBAW course. It is designed for news lovers and aspiring journalists to have a place to create, share and engage in news.

## A1: NewsNet

This platform is designed to allow authenticated users to submit, vote, and comment on articles. Users can build social connections between them by following, and this can be used as a filter for news content based on personal networks. This system will provide robust news curation through a voting mechanism on news articles, as well as comments, with functionalities for system management and user interaction.

As an alternative route, if the user prefers to not create an account or log in, the system will be read-only, meaning that a selection of popular news articles (with bigger vote counts) will be visible, but the user cannot vote, comment or upload an article themselves.

This platform targets:

- news enthusiasts looking to stay on top of current events via community-curated content;
- writers and journalists who want to share their articles and have feedback;
- readers who want an active voice in news sharing, by voting, commenting, and sharing news;
- individuals who prefer a curated selection of news based on the contributions of their personal network.

**User profiles**

System managers:

- Oversee user activities, moderate content, and manage platform settings
- Insights on voting patterns, most active users, popular news articles and engagement trends

Common users:

- Submit news articles along with relevant media (text, images, videos)
- Vote on news articles and comments, enabling community-driven news ranking
- Comment on news articles and individual comments, enhancing discussion
- Establish connections with others to personalize their news feed based on their friends’ votes and contributions
- Filter news based on their friends’ activities, providing a more tailored news experience

---

## A2: Actors and User stories

This artifact serves as documentation of the specifications of the actors and their user stories in the project.

### 1. Actors

![actors](uploads/actors.png)

_Figure 1: NewsNet actors._

| Identifier | Description |
|:----------:|-------------|
| User | Generic user that has access to public information, such as trending news. |
| Authenticated User | Authenticated user who can write articles, comment and vote on news, and follow other users and topics. |
| Unauthenticated User | Unauthenticated user that can register itself (sign-up) or sign-in in the system. |
| System Manager | Authenticated user that is responsible for the management of users and news topics. |
| News Author | Authenticated user who creates a news article and can then edit or delete it. |
| Comment Author | Authenticated user who comments on a news article and can then change or remove his action. |
| OAuth API | External OAuth API that can be used to register or authenticate into the system. |

_Table 1: NewsNet actors description._

### 2. User Stories

#### 2.1. User
| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
|US101 | View Top News Feed | High | As a User, I want to view a feed of top news, so I can quickly access the most relevant or popular articles. |
|US102 | View Recent News Feed | High | As a User, I want to view a feed with the latest news, so that I can keep up with the latest updates and news. |
|US103 | View News Item | High | As a User, I want to view the full content of a news item, so that I can read the story in detail. |
|US104 | View News Item Comments | High | As a User, I want to view other users comments on a news story, so that I can see their opinions and interact with the content more fully. |
|US105 | Search for News Items and Comments | High | As a User, I want to search for news and reviews, so I can find specific information or topics of interest. |
|US106 | Help | Medium | As a User, I want to have access to help messages, so I can clarify my doubts. |
|US107 | About Us | Medium | As a User, I want to have access to an About Us page, so I can learn more about the website. |
|US108 | Contacts | Medium | As a User, I want to be able to contact the administrators, so I can report a bug or make suggestions. |   

_Table 2: User's User Stories._

#### 2.2 Authenticated User
| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
|US201 | View User News Feed | High | As an Authenticated User, I want to view a personalized news feed, so that I can see relevant news based on my interests, preferences, and past activities. |
|US202 | View News Item Details | High | As an Authenticated User, I want to view the full details of a news item, so that I can get more information about the author, publication date, votes, and other metadata. |
|US203 | View Comment Details | High | As an Authenticated User, I want to view the full details of a comment on a news item, so that I can know who made the comment, when it was posted, and how many votes it has received. |
|US204 | Create News Item | High | As an Authenticated User, I want to create and publish a news item, so that I can share relevant information or content with other users. |
|US205 | Vote on News Item | High | As an Authenticated User, I want to be able to vote on news items so that I can express my opinion about the content and influence its visibility. |
|US206 | Vote on Comment | High | As an Authenticated User, I want to be able to vote on comments on news items, so that I can express my opinion about the comment and influence its relevance. |
|US207 | Comment on News Item | High | As an Authenticated User, I want to comment on a news item, so that I can participate in discussions and share my opinions. |
|US208 | View Other Users' Profiles | High | As an Authenticated User, I want to view other users' profiles, so that I can see their activities, reputation, and published content. |
|US209 | View Reputation of Other Users | High | As an Authenticated User, I want to view the reputation of other users, so that I can assess their credibility and influence within the community. |
|US210 | View News Items Tags | High | As an Authenticated User, I want to view the tags associated with a news item, so that I can better understand the context and related topics of the content. |
|US211 | Follow/Unfollow Users | High | As an Authenticated User, I want to follow or unfollow other users, so that I can personalize my news feed and keep up with content from people I find interesting. |
|US212 | Follow/Unfollow Tags | High | As an Authenticated User, I want to follow or unfollow tags, so that I can personalize my news feed with topics of interest. |
|US213 | Follow Notification | High | As a Authenticated User, I want to be notified when someone follows me, so that I know if someone is interested in my content. |
|US214 | View My Profile | High | As an Authenticated User, I want to view my own profile, so that I can see my activity, reputation, and published content. |
|US215 | Edit My Profile | High | As an Authenticated User, I want to edit my own profile, so that I can change my information and profile picture. |
| US216 | Delete Account | High | As a Authenticated User, I want to be able delete my account, so that I can permanently remove my account from the system. |
|US217 | Logout | High | As an Authenticated User, I want to logout of my account, so that I can become un unauthenticated user. |
|US218 | Add/Remove News Item from Favorites | Medium | As an Authenticated User, I want to add or remove a News Item from my Favorites, so that I can save my favorite articles. |
|US219 | Report Users or Content | Medium | As an Authenticated User, I want to report users or content, so that I can help the System Managers maintain a disciplined environment. |
|US220 | Propose new Topic | Low | As an Authenticated User, I want to propose new news topics, so that I can better categorize a news article. |
|US221 | Appeal for Unblock | Low | As an Authenticated User, I want to appeal for unblock, so that I can be reconsidered if I'm unfairly blocked. |    

_Table 3: Authenticated User's User Stories._

#### 2.3. News Author
| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
|US301 | Edit News Item | High | As a News Author, I want to be able to edit an existing news item so that I can correct information or update content according to new data or events. |
|US302 | Delete News Item | High | As a News Author, I want to delete a news item, so that I can remove information that is no longer relevant or has been published incorrectly. |
|US303 | Vote Notification | High | As a News Author, I want to be notified when someone votes on my article, so that I know that my content is being well received and engaged by others. |
|US304 | Comment Notification | High | As a News Author, I want to be notified when someone comments on my article, so I can follow the discussions and respond if necessary. |   

_Table 4: News Author's User Stories._

#### 2.4. Comment Author
| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
|US401 | Edit Comment | High | As a Comment Author, I want to edit a comment I posted, so that I can correct errors or adjust the content according to new information or points of view. |
|US402 | Delete Comment | High | As a Comment Author, I want to delete a comment I posted, so that I can remove content that I no longer consider relevant or appropriate. |
|US403 | Vote Notification | High | As a Comment Author, I want to be notified when someone votes on my comment, so that I know that my comment is being well received and engaged by others. |
|US404 | Comment Notification | High | As a Comment Author, I want to be notified when someone responds to my comment, so I can follow the discussions and respond if necessary. |   

_Table 5: Comment Author's User Stories._

#### 2.5. Unauthenticated User
| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
|US501 | Sign-in | High | As a Unauthenticated User, I want to authenticate into the system, so that I can access privileged information. |
|US502 | Sign-up | High | As a Unauthenticated User, I want to register myself into the system, so that I can access privileged information. |
|US503 | Recover Password | High | As a Unauthenticated User, I want to be able to recover my account's password, so that I sign-in even if I have forgotten my password. |   
|US504 | OAuth API Sign-in | Low | As a Unauthenticated User, I want to authenticate into the system using my Google account, so that I can easily access privileged information. |
|US505 | OAuth API Sign-up | Low | As a Unauthenticated User, I want to register a new account linked to my Google account, so that I do not need to create a whole new account to use the platform. |

_Table 6: Unauthenticated User's User Stories._

#### 2.6. System Manager
| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
| US601 | Manage Administrator Accounts | High | As a System Manager, I want to manage administrator accounts, so that I can control access to the system and ensure only authorized personnel can perform administrative tasks. |
| US602 | Administer User Accounts | High | As a System Manager, I want to search, view, edit, and create user accounts, so that I can efficiently manage user information and permissions. |
| US603 | Block and Unblock User Accounts | High | As a System Manager, I want to block and unblock user accounts, so that I can temporarily restrict or restore access for users violating or adhering to platform policies. |
| US604 | Delete User Accounts | High | As a System Manager, I want to delete user accounts, so that I can permanently remove users from the platform if needed. |
| US605 | Manage Topic Proposals | High | As a System Manager, I want to manage topic proposals, so that I can analyze whether a topic should be added. |
| US606 | Delete Comments | Medium | As a System Manager, I want to delete comments, so that I can permanently remove comments deemed inappropriate. |
| US607 | Statistics | Medium | As a System Manager, I want to have access to the website statistics, so that I can get insights on voting patterns, most active users, popular news articles and engagement trends. |   
| US608 | Manage Users or Content Reports | Low | As a System Manager, I want to manage users or content reports, so that I can analyze a report and take the appropriate repercussions. |
| US609 | Manage Unblock Appeals | Low | As a System Manager, I want to manage Unblock Appeals, so that I can analyze whether a user has been unfairly blocked. |   

_Table 7: System Manager's User Stories._

### 3. Supplementary Requirements

#### 3.1. Business rules

| Identifier | Name | Description |
|:----------:|-----:|-------------|
| BR01 | Account Deletion | Upon account deletion, shared user data (e.g. comments, reviews, likes) is kept but is made anonymous. |
| BR02 | User Reputation | User reputation is dependent on the votes received on his posts or comments. |
| BR03 | Content Deletion | A post or comment cannot be deleted by its author if it has votes or comments. |
| BR04 | Content Edition | An edited post or comment is marked with a tag. |
| BR05 | Vote Own Content | A user is unable to vote on their own article or comment. |
| BR06 | News Topic | Every News Item must have an associated Topic. |
| BR07 | Date | Every comment date must be after the article date. |    

_Table 8: NewsNet Business Rules._

#### 3.2. Technical requirements

| Identifier | Name | Description |
|:----------:|-----:|-------------|
| TR01 | Performance | The system should have response times shorter than 2s to ensure the user's attention. |
| TR02 | Robustness | The system must be prepared to handle and continue operating when runtime errors occur. |
| TR03 | Scalability | The system must be prepared to deal with the growth in the number of users and their actions. |
| TR04 | Accessibility | The system must ensure that everyone can access the pages, regardless of whether they have any handicap or not, or the Web browser they use. |
| TR05 | Availability | The system must be available 99 percent of the time in each 24-hour period. |
| **TR06** | **Usability** | **The system should be simple and easy to use. The NewsNet system is designed to be used by media consumers from all ages, with or without technical experience, so a very good usability is a critical requirement.** |
| **TR07** | **Web Application** | **The system should be implemented as a web application with dynamic pages (HTML5, JavaScript, CSS3 and PHP). It is critical that the NewsNet system is easily accessible from anywhere without the need to install specific applications or software, adopting standard web technologies.** |
| **TR08** | **Portability** | **The server-side system should work across multiple platforms (Linux, Mac OS, etc.). The NewsNet system is destined for personal use. To make it easily available to a large user base, it should be platform-independent.** |
| TR09 | Database | The PostgreSQL database management system must be used, with a version of 11 or higher. |
| TR10 | Security | The system shall protect information from unauthorized access through the use of an authentication and verification system. |
| TR11 | Ethics | The system must respect the ethical principles in software development (for example, personal user details, or usage data, should not be collected nor shared without full acknowledgement and authorization from its owner). |
    
_Table 9: NewsNet Technical Requirements._

#### 3.3. Restrictions

| Identifier | Name | Description |
|:----------:|-----:|-------------|
| C01 | Deadline | The system should be ready to be used at the final delivery date. |

_Table 10: NewsNet Restrictions._
---

## A3: Information Architecture

This artefact provides a concise overview of the information architecture for the forthcoming system. It objectives are as follow:

1. Help to identify and describe the user requirements, and raise new ones;
2. Preview and empirically test the user interface of the product to be developed;
3. Enable quick and multiple iterations on the design of the user interface.

This artefact includes two elements:

1. A sitemap, defining how the information is organised in pages.
2. A set of wireframe, defining the functionality and the content for each page. Wireframes are designed for at least two of the most important pages.

### 1. Sitemap

A sitemap is a visual representation of the structure of a website or a system. It outlines all the pages, content, and sections within a website or application, showing how they’re interconnected.

The sitemap helps planning and designing the user experience effectively.

![sitemap](uploads/sitemap_lbaw24.drawio.png)

_Figure 2: NewsNet Sitemap._

### 2. Wireframes

Wireframes are used to illustrate layout concepts, content structure, and the overall design of a page. A page wireframe outlines the allocation of space, the prioritization of content, and the features that are included.

#### UI01: Homepage

![homepage](uploads/homepage.jpg)
![caption](uploads/wireframe_captions.jpg)

_Figure 3: Homepage (UI01) wireframe._

#### UI10: Authors

![authors](uploads/authors.jpg)
![caption](uploads/wireframe_captions.jpg)

_Figure 4: Authors (UI10) wireframe._

#### UI11: Categories

![categories](uploads/categories.jpg)
![caption](uploads/wireframe_captions.jpg)

_Figure 5: Categories (UI11) wireframe._

#### UI12: News details

![news](uploads/news.jpg)
![caption](uploads/wireframe_captions.jpg)

_Figure 6: News details (UI12) wireframe._

---

## Revision history

Changes made to the first submission: N/A

---

GROUP2484, 05/10/2024

* Carlota Leite
* Alexandre Santos (Editor)
* Eduarda Araújo
* João Couto