# PA: Product and Presentation

> NewsNet is a web-based collaborative news management platform, developed by a group of students in the context of the LBAW course. It is designed for news lovers and aspiring journalists to have a place to create, share and engage in news.

## A9: Product

> For our Collaborative News project, we developed a web-based platform that enables users to collaboratively manage and interact with news articles. The system allows users to create, vote on, and comment on news items, fostering an engaging community environment. We implemented features such as user authentication, personalized news filtering based on following, and voting on both news articles and individual comments. Our team focused on building a responsive user interface, ensuring smooth interaction across the site, and enabling a robust backend to handle user data, votes, comments, and content moderation. Additionally, we integrated features for content reporting, user blocking, and administrative management, ensuring a safe and organized platform. Throughout the development process, we worked on ensuring that the system was scalable, secure, and user-friendly, providing an enriching experience for both users and administrators.

### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository [here](../../)

- Docker commands to start the latest image
```bash
docker run -d --name lbaw2484 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw2484
```


### 2. Usage

#### 2.1. Administration Credentials

| Email | Password |
|----------|----------|
| admin@lbaw2484.com | 12345678 |   

_Table 1: NewsNet's Administration Credentials._

#### 2.2. User Credentials

| Type | Email | Password |
|------|-------|----------|
| Authenticated User | cristiano_cr7_ronaldo@goat.pt | 12345678 |    

_Table 2: NewsNet's User Credentials._

### 3. Application Help

> Help has been integrated in multiple ways throughout the application to assist users. We provide dedicated pages for assistance, such as the About Us (/about) and Contacts (/contacts) pages, where users can find general information and ways to get in touch with support.

Additionally, action icons are equipped with titles that clearly describe their functionality, helping users understand the purpose of each action. We also use alert messages and error notifications throughout the application to guide users when something goes wrong, ensuring they can quickly identify and address issues.

![Contacts page](uploads/b7b39f1f871f8fd622fd0fded7c5ed8e/Captura_de_ecrã_2024-12-23_184159.png){width=1439 height=647}

### 4. Input Validation

> We implemented both client-side and server-side validation to ensure data accuracy and security. On the client side, we used HTML attributes like **accept="image/*"** to restrict file types and the **@error** directive in Blade to display error messages next to invalid fields.

```php
<label for="image">News Cover Image:</label>
<input 
    type="file" 
    id="news-image" 
    name="image" 
    class="form-control"
    accept="image/*"
>
@error('image')
    <div class="error text-danger">{{ $message }}</div>
@enderror
```

> For server-side validation, we leveraged Laravel's **$request->validate()** method to enforce rules on inputs, such as requiring the title and body fields, validating image file types, and ensuring categories exist in the database. This dual-layer approach ensures a smooth and secure user experience.

```php
$request->validate([
    'title' => 'required|string|max:255',
    'synopsis' => 'nullable|string|max:300',
    'body' => 'required|string|max:10000',
    'categories' => 'required|array',
    'categories.*' => 'exists:categories,category_id',
    'image' => 'nullable|image|mimes:jpeg,png,jpg,gif',
]);
```

### 5. Check Accessibility and Usability

> Accessibility:  [here](../../checklists/Checklist_de_Acessibilidade-SAPO_UX.pdf)  
> Usability: [here](../../checklists/Checklist_de_Usabilidade-SAPO_UX.pdf)

### 6. HTML & CSS Validation

> HTML: [here](../../checklists/Showing_results_for_contents_of_text-input_area-Nu_Html_Checker.pdf)     
> CSS: [here](../../checklists/Resultados_da_validação_CSS_do_W3C_para_app.css_(CSS_nível_3+SVG).pdf)

### 7. Revisions to the Project

> Since the initial requirements specification, several key revisions have been made to the project. One of the main changes involved the reformulation of database tables, particularly for reports and notifications, to improve data handling and support new features. We also added new attributes, such as image fields for both users and posts, allowing for richer content and personalization. Additionally, we modified database triggers to optimize data integrity and performance, ensuring better handling of actions like report creation and notification updates. These revisions enhanced both the functionality and flexibility of the system.

> Significant updates were also made to the routing layer of the application. We addressed issues in existing routes by fixing incorrect logic, adjusting the structure of route handlers, and ensuring accurate status codes and responses for better API compliance. Redundant or excessive routes were removed to streamline the architecture and avoid unnecessary complexity. New routes were introduced to support additional features, providing more comprehensive and user-friendly functionality. These changes collectively improved the clarity, efficiency, and reliability of the system's routing structure, aligning it more closely with the project's evolving requirements.

### 8. Implementation Details

#### 8.1. Libraries Used

> No external libraries were used

#### 8.2 User Stories

> This subsection includes all high and medium priority user stories, sorted by order of implementation. Implementation should be sequential according to the order identified below.

> The owner of the user story has their name in **bold**. This table was updated every time a user story was completed and another one started.

| US Identifier | Name | Module | Priority | Team Members | State |
|---------------|------|--------|----------|--------------|-------|
| US501 | Sign-in | M01 | High | **Carlota Leite**  | 100% |
| US502 | Sign-up | M01 | High | **Carlota Leite**  | 100% |
| US217 | Logout | M01 | High | **Carlota Leite** | 100% |
| US102 | View Recent News Feed | M03 | High | **Alexandre Santos** | 100% |
| US103 | View News Item | M03 | High | **Alexandre Santos**, Carlota Leite | 100% |
| US202 | View News Item Details | M03 | High | **Alexandre Santos** | 100% |
| US214 | View My Profile | M02 | High | **Alexandre Santos**, Eduarda Araújo | 100% |
| US208 | View Other Users' Profiles | M02 | High | **Alexandre Santos** | 100% |
| US210 | View News Items Tags | M03 | High | **Alexandre Santos** | 100% |
| US204 | Create News Item | M03 | High | **Alexandre Santos** | 100% |
| US104 | View News Item Comments | M03 | High | **Alexandre Santos** | 100% |
| US203 | View Comment Details | M03 | High | **Alexandre Santos** | 100% |
| US207 | Comment on News Item | M04 | High | **Alexandre Santos** | 100% |
| US301 | Edit News Item | M03 | High | **Carlota Leite**, Alexandre Santos | 100% |
| US401 | Edit Comment | M04 | High | **Alexandre Santos** | 100% |
| US215 | Edit My Profile | M02 | High | **Alexandre Santos**, Eduarda Araújo | 100% |
| US101 | View Top News Feed | M03 | High | **Alexandre Santos**, Carlota Leite | 100% |
| US205 | Vote on News Item | M03 | High | **Alexandre Santos** | 100% |
| US105 | Search for News Items and Comments | M05 | High | **Alexandre Santos**, Carlota Leite | 100% |
| US209 | View Reputation of Other Users | M02 | High | **Alexandre Santos** | 100% |
| US107 | About Us | M08 | Medium | **Carlota Leite** | 100% |
| US108 | Contacts | M08 | Medium | **Carlota Leite** | 100% |
| US206 | Vote on Comment | M04 | High | **Alexandre Santos** | 100% |
| US218 | Add/Remove News Item from Favorites | M03 | Medium | **Alexandre Santos** | 100% |
| US219 | Report Users or Content | M02 | Medium | **Alexandre Santos**, Carlota Leite, João Couto | 100% |
| US213 | Follow Notification | M07 | High | **Alexandre Santos**, João Couto | 100% |
| US303 | Vote Notification | M07 | High | **Alexandre Santos**, João Couto | 100% |
| US304 | Comment Notification | M07 | High | **Alexandre Santos**, João Couto | 100% |
| US403 | Vote Notification | M07 | High | **Alexandre Santos**, João Couto | 100% |
| US404 | Comment Notification | M07 | High | **Alexandre Santos**, João Couto | 100% |
| US211 | Follow/Unfollow Users | M02 | High | **Alexandre Santos** | 100% |
| US212 | Follow/Unfollow Tags | M02 | High | **Alexandre Santos** | 100% |
| US603 | Block and Unblock User Accounts | M06 | High | **Carlota Leite**, Alexandre Santos | 100% |
| US608 | Manage Users or Content Reports | M06 | Low | **Alexandre Santos**, Carlota Leite | 100% |
| US201 | View User News Feed | M03 | High | **Alexandre Santos** | 100% |
| US602 | Administer User Accounts | M06 | High | **Alexandre Santos** | 100% |
| US606 | Delete Comments | M06 | Medium | **Carlota Leite**, Alexandre Santos, Eduarda Araújo | 90% |
| US216 | Delete Account | M02 | High | **Eduarda Araújo**, Alexandre Santos | 99% |
| US604 | Delete User Accounts | M06 | High | **Eduarda Araújo**, Alexandre Santos | 99% |
| US302 | Delete News Item | M03 | High | **Alexandre Santos**, Eduarda Araújo | 50% |
| US402 | Delete Comment | M04 | High | **Alexandre Santos**, Eduarda Araújo | 50% |
| US503 | Recover Password | M01 | Low | \- | 0% |
| US504 | OAuth API Sign-in | M01 | Low | \- | 0% |
| US505 | OAuth API Sign-up | M01 | Low | \- | 0% |
| US106 | Help | M08 | Low | \- | 0% |
| US601 | Manage Administrator Accounts | M06 | Low | \- | 0% |
| US607 | Statistics | M06 | Low | \- | 0% | 
| US220 | Propose new Topic | M02 | Low | \- | 0% |
| US605 | Manage Topic Proposals | M06 | Low | \- | 0% |
| US221 | Appeal for Unblock | M02 | Low | \- | 0% |
| US609 | Manage Unblock Appeals | M06 | Low | \- | 0% |

_Table 3: NewsNet's User Stories._

---

## A10: Presentation

> This artifact corresponds to the presentation of the product.

### 1. Product presentation

> NewsNet is an innovative web-based collaborative news platform designed for news enthusiasts, aspiring journalists, and community-driven individuals to create, share, and engage with news content. The platform supports essential features such as personalized news feeds, user authentication, profile management, and content creation, offering a seamless experience for exploring and contributing to the latest news.    

> The platform's functionality extends beyond basic content sharing, incorporating features like voting on news items and comments, assigning categories to news items, adding posts to the favorites, commenting on posts and replying to them and personalized filtering based on followed users and categories. Users can report content or users, that can then be removed or blocked by system mangers, ensuring a safe and organized environment. By blending interactivity, scalability, and security, the system fosters a vibrant, collaborative space for news lovers while prioritizing user engagement and community building.

### 2. Video presentation

![image](uploads/a87d209961783a41c62c74ab76aebbb1/image.png){width=1440 height=759}

> The video can be found [here](../lbaw2484.mp4).

---

## Revision history

Changes made to the first submission:
1. Added A10

---

GROUP2484, 23/12/2024

* Carlota Leite
* Alexandre Santos (Editor)
* Eduarda Araújo
* João Couto