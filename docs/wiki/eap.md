---
title: EAP
---



# EAP: Architecture Specification and Prototype

> NewsNet is a web-based collaborative news management platform, developed by a group of students in the context of the LBAW course. It is designed for news lovers and aspiring journalists to have a place to create, share and engage in news.

## A7: Web Resources Specification

This document provides an overview of the web resources required for the vertical prototype, organized by module. It also outlines the permissions associated with each module to define access conditions for the resources. Web resources are specified according to the OpenAPI standard, detailing each resource's expected URL, supported HTTP methods, parameters, and possible responses.

### 1. Overview

| Module | Description |
|--------|-------------|
| **M01: Authentication** | Web resources associated with user authentication. Includes the following system features: user registration, login, logout and credential recovery. |
| **M02: Users** | Web resources associated with user profile management and interactions. Includes the following system features: view, delete and edit user profile, follow and unfollow users, follow and unfollow categories, see notifications and report users. |
| **M03: News Posts** | Web resources associated with creating, managing and interacting with news posts. Includes the following system features: create, view, edit and delete posts, vote on posts, manage favorite posts, categorize posts and report posts. |
| **M04: Comments** | Web resources associated with comments on posts. Includes the following system features: add, edit and delete comments, reply to comments, vote on comments and report comments. |
| **M05: Search** | Web resources associated with searching various content in the platform. Includes the following system features: search posts, comments, users and categories by keywords. |
| **M06: System Management** | Web resources associated with user and content management for system managers. Includes the following system features: view and manage users (block/unblock), view and resolve reports and manage categories (add/delete). |
| **M07: Notifications** | Web resources associated with user notifications. Includes the following system features: delete and edit (viewed/not viewed) follow, vote, comment and post notifications. |
| **M08: Static Pages** | Web resources associated with static pages. Includes the following system features: view about page. |     

_Table 1: NewsNet Modules._

### 2. Permissions

| Identifier | Name | Description |
|------------|------|-------------|
| **PUB** | Public | Unauthenticated Users |
| **USR** | User | Authenticated Users |
| **OWN** | Owner | Content Owner (profile, post, comment) |
| **SM** | System Manager | System Managers |

_Table 2: NewsNet Permissions._

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> The complete openAPI script can also be found in the repository at: [here](../../a7_openapi.yaml).

```yaml
openapi: 3.0.0

info:
  version: '1.0'
  title: 'NewsNet API'
  description: 'Web Resources Specification (A7) for NewsNet'

servers:
  - url: http://lbaw.fe.up.pt
    description: Production server

tags:
  - name: 'M01: Authentication'
  - name: 'M02: Users'
  - name: 'M03: News Posts'
  - name: 'M04: Comments'
  - name: 'M05: Search'
  - name: 'M06: System Management'
  - name: 'M07: Notifications'
  - name: 'M08: Static Pages'

paths:
  ####################################################### M01: Authentication #######################################################
  /register:
    get:
     operationId: R101
     summary: 'R101: Register Form'
     description: 'Provide new user registration form. Access: PUB'
     tags:
       - 'M01: Authentication'
     responses:
       '200':
         description: 'Ok. Show Sign-Up UI'
    post:
      operationId: R102
      summary: 'R102: Register a new user'
      description: 'Creates a new user account. Access: PUB'
      tags:
        - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
                password:
                  type: string
              required:
                - username
                - email
                - password
      responses:
       '302':
         description: 'Redirect after processing the new user information.'
         headers:
           Location:
             schema:
               type: string
             examples:
               302Success:
                 description: 'Successful registration. Redirect to user profile.'
                 value: '/users/{id}'
               302Failure:
                 description: 'Failed registration. Redirect to login form.'
                 value: '/register'

  /login:
    get:
      operationId: R103
      summary: 'R103: Login Form'
      description: 'Provide login form. Access: PUB'
      tags:
        - 'M01: Authentication'
      responses:
        '200':
          description: 'Ok. Show Log-in UI'
    post:
      operationId: R104
      summary: 'R104: User login'
      description: 'Authenticates a user. Access: PUB'
      tags:
        - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
                password:
                  type: string
              required:
                - email
                - password
      responses:
        '302':
          description: 'Redirect after processing the login credentials.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful authentication. Redirect to user profile.'
                  value: '/users/{id}'
                302Error:
                  description: 'Failed authentication. Redirect to login form.'
                  value: '/login'

  /logout:
    post:
      operationId: R105
      summary: 'R105: Logout user'
      description: 'Logs out the authenticated user. Access: USR, SM'
      tags:
        - 'M01: Authentication'
      responses:
        '302':
          description: 'Redirect after processing logout.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful logout. Redirect to login form.'
                  value: '/login'

  /recover_password:
    post:
      operationId: R106
      summary: 'R106: Recover user password'
      description: 'Sends a password recovery email. Access: PUB'
      tags:
        - 'M01: Authentication'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                email:
                  type: string
              required:
                - email
      responses:
        '200': 'Password recovery email sent.'
        '404': 'Email not found.'

  ############################################################ M02: Users ############################################################
  /users/{id}:
    get:
      operationId: R201
      summary: 'R201: Get User Profile'
      description: 'Retrieve profile information for a specific user. Access: USR, SM'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to retrieve'
      responses:
        '200':
          description: 'User profile data returned successfully.'

  /api/users/{id}:
    delete:
      operationId: R202
      summary: 'R202: Delete User'
      description: 'Delete the profile of a specific user. Access: SM'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to delete'
      responses:
        '204':
          description: 'User deleted successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /users/{id}/edit:
    get:
      operationId: R203
      summary: '203: Edit Profile Form'
      description: 'Page that allows a member to update his information. Access: OWN, SM'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          description: 'ID of the user to update'
          required: true
      responses:
        '200':
          description: 'Ok. Show profile edition UI.'
  
  /api/users/{id}/edit:
    put:
      operationId: R204
      summary: 'R204: Update User Profile'
      description: 'Update the profile information for a specific user. Access: OWN, SM'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to update'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                username:
                  type: string
                email:
                  type: string
              required:
                - username
                - email
      responses:
        '302':
          description: 'Redirect after processing the new user information.'
          headers:
            Location:
              schema:
                type: string
              examples:
                302Success:
                  description: 'Successful profile edition. Redirect to user profile.'
                  value: '/users/{id}'
                302Failure:
                  description: 'Failed profile edition. Stay in edition form.'
                  value: '/users/{id}/edit'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /users/{id}/followers:
    get:
      operationId: R205
      summary: 'R205: Get Followers'
      description: 'Retrieve the list of followers for a specific user. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to fetch followers for'
      responses:
        '200':
          description: 'List of followers returned successfully.'
        '404':
          description: 'User not found.'

  /users/{id}/following:
    get:
      operationId: R206
      summary: 'R206: Get Following'
      description: 'Retrieve the list of followed users by a specific user. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to fetch followers for'
      responses:
        '200':
          description: 'List of following returned successfully.'
        '404':
          description: 'User not found.'

  /api/users/{id}/follow:
    post:
      operationId: R207
      summary: 'R207: Follow User'
      description: 'Follow a specific user. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to follow'
      responses:
        '201':
          description: 'User followed successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /api/users/{id}/unfollow:
    delete:
      operationId: R208
      summary: 'R208: Unfollow User'
      description: 'Unfollow a specific user. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to unfollow'
      responses:
        '204':
          description: 'User unfollowed successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /users/categories:
    get:
      operationId: R209
      summary: 'R209: Get Followed Categories'
      description: 'Retrieve a list of categories the user follows. Access: OWN'
      tags:
        - 'M02: Users'
      responses:
        '200':
          description: 'List of followed categories returned successfully.'
        '403':
          description: 'Permission denied.'

  /api/users/categories/{category_id}:
    post:
      operationId: R210
      summary: 'R210: Follow Category'
      description: 'Follow a specific category. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: category_id
          schema:
            type: integer
          required: true
          description: 'ID of the category to follow'
      responses:
        '201':
          description: 'Category followed successfully.'
        '404':
          description: 'Category not found.'

    delete:
      operationId: R211
      summary: 'R211: Unfollow Category'
      description: 'Unfollow a specific category. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: category_id
          schema:
            type: integer
          required: true
          description: 'ID of the category to unfollow'
      responses:
        '204':
          description: 'Category unfollowed successfully.'
        '404':
          description: 'Category not found.'

  /api/users/{id}/report:
    post:
      operationId: R212
      summary: 'R212: Report User'
      description: 'Report a specific user for inappropriate behavior. Access: USR'
      tags:
        - 'M02: Users'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to report'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
              required:
                - reason
      responses:
        '201':
          description: 'Report created successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /users/notifications:
    get:
      operationId: R213
      summary: 'R213: Get Notifications'
      description: 'Retrieve the list of notifications for the user. Access: OWN'
      tags:
        - 'M02: Users'
      responses:
        '200':
          description: 'List of notifications returned successfully.'
        '403':
          description: 'Permission denied.'

  /users:
      get:
        operationId: R214
        summary: 'R214: Get List of Users'
        description: 'Retrieve all users. Access: USR, SM'
        tags:
          - 'M02: Users'
        responses:
          '200':
            description: 'Users returned successfully.'

  /users/{id}/report:
      get:
        operationId: R215
        summary: '215: User Report Form'
        description: 'Page that allows a member to report a user. Access: USR'
        tags:
          - 'M02: Users'
        parameters:
          - in: path
            name: id
            schema:
              type: integer
            description: 'ID of the user to report'
            required: true
        responses:
          '200':
            description: 'Ok. Show Report UI.'
  
  ########################################################## M03: News Posts ##########################################################
  /api/posts:
    post:
      operationId: R301
      summary: 'R301: Create a New Post'
      description: 'Create a new news post. Access: USR'
      tags:
        - 'M03: News Posts'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                body:
                  type: string
              required:
                - title
                - body
      responses:
        '302':
          description: 'Redirect after creating new post.'
          headers:
            Location:
              schema:
                type: string
              example:
                302Success:
                  description: 'Successful. Post created. Redirect to post.'
                  value: '/posts/{post_id}'
                302Failure:
                  description: 'Failed. Redirect back.'
                  value: '/posts'

  /posts:
    get:
      operationId: R302
      summary: 'R302: List All Posts'
      description: 'Retrieve a list of all posts. Access: SM, USR, PUB'
      tags:
        - 'M03: News Posts'
      responses:
        '200':
          description: 'List of posts returned successfully.'

  /posts/{post_id}:
    get:
      operationId: R303
      summary: 'R303: Get Post Details'
      description: 'Retrieve details of a specific post. Access: SM, USR, PUB'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to retrieve'
      responses:
        '200':
          description: 'Post details returned successfully.'
        '404':
          description: 'Post not found.'

  /api/posts/{post_id}:
    put:
      operationId: R304
      summary: 'R304: Edit a Post'
      description: 'Edit the content of a specific post. Access: OWN, SM'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to edit'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                title:
                  type: string
                body:
                  type: string
              required:
                - title
                - body
      responses:
        '200':
          description: 'Post updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

    delete:
      operationId: R305
      summary: 'R305: Delete a Post'
      description: 'Delete a specific post. Access: OWN, SM'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to delete'
      responses:
        '204':
          description: 'Post deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'
        '409':
          description: 'The post cannot be deleted because it has associated votes or comments.'

  /posts/category/{category_id}:
    get:
      operationId: R306
      summary: 'R306: List Posts by Category'
      description: 'Retrieve a list of posts by a specific category. Access: USR, PUB'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: category_id
          schema:
            type: integer
          required: true
          description: 'ID of the category to filter posts by'
      responses:
        '200':
          description: 'List of posts for the category returned successfully.'
        '404':
          description: 'Category not found.'

  /api/posts/{post_id}/vote:
    post:
      operationId: R307
      summary: 'R307: Vote on a Post'
      description: 'Vote (like/dislike) on a specific post. Access: USR'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to vote on'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                is_like:
                  type: boolean
              required:
                - is_like
      responses:
        '201':
          description: 'Vote added successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

    put:
      operationId: R308
      summary: 'R308: Edit Vote on a Post'
      description: 'Edit an existing vote (like/dislike) on a specific post. Access: OWN'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to update vote for'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                is_like:
                  type: boolean
              required:
                - is_like
      responses:
        '200':
          description: 'Vote updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

    delete:
      operationId: R309
      summary: 'R309: Remove Vote on a Post'
      description: 'Remove an existing vote (like/dislike) from a specific post. Access: OWN'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to remove vote from'
      responses:
        '204':
          description: 'Vote removed successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'
  
  /posts/favorites:
    get:
      operationId: R310
      summary: 'R310: Get Favorite Posts'
      description: 'Retrieve a user list of favorite posts. Access: OWN'
      tags:
        - 'M03: News Posts'
      responses:
        '200':
          description: 'List of favorite posts returned successfully.'

  /api/posts/{post_id}/favorites:
    post:
      operationId: R311
      summary: 'R311: Add to Favorites'
      description: 'Add a post to the user’s favorites. Access: USR'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to add'
      responses:
        '201':
          description: 'Post added to favorites.'
        '404':
          description: 'Post not found.'

    delete:
      operationId: R312
      summary: 'R312: Remove from Favorites'
      description: 'Remove a post from the user’s favorites. Access: OWN'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to remove'
      responses:
        '204':
          description: 'Post removed from favorites.'
        '404':
          description: 'Post not found.'

  /api/posts/{post_id}/report:
    post:
      operationId: R313
      summary: 'R313: Report a Post'
      description: 'Report a specific post for inappropriate content. Access: USR'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to report'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
              required:
                - reason
      responses:
        '201':
          description: 'Post reported successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

  /posts/create:
    get:
      operationId: R314
      summary: 'R314: Create Post Form'
      description: 'Page that allows a user to create a post. Access: USR'
      tags:
        - 'M03: News Posts'
      responses:
        '200':
          description: 'Ok. Show post creation UI.'
        '403':
          description: 'Permission denied.'

  /posts/{post_id}/edit:
    get:
      operationId: R315
      summary: 'R315: Edit Post Form'
      description: 'Page that allows a user to update his post. Access: OWN, SM'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          description: 'ID of the post to update'
          required: true
      responses:
        '200':
          description: 'Ok. Show post edition UI.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

  /posts/{post_id}/report:
    get:
      operationId: R316
      summary: 'R316: Report Post Form'
      description: 'Page that allows a user to report a post. Access: USR'
      tags:
        - 'M03: News Posts'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          description: 'ID of the post to report'
          required: true
      responses:
        '200':
          description: 'Ok. Show post report UI.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'
      
  ########################################################## M04: Comments ##########################################################
  /api/posts/{post_id}/comments:
    post:
      operationId: R401
      summary: 'R201: Add a Comment to a Post'
      description: 'Add a new comment to a specific post. Access: USR'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to comment on'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                body:
                  type: string
              required:
                - body
      responses:
        '201':
          description: 'Comment added successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

  /posts/{post_id}/comment:
    get:
      operationId: R402
      summary: 'R402: List Comments for a Post'
      description: 'Retrieve a list of comments for a specific post. Access: USR, SM'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to retrieve comments for'
      responses:
        '200':
          description: 'List of comments returned successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

  /api/comments/{comment_id}:
    put:
      operationId: R403
      summary: 'R403: Edit a Comment'
      description: 'Edit the content of a specific comment. Access: OWN'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to edit'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                body:
                  type: string
              required:
                - body
      responses:
        '200':
          description: 'Comment updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

    delete:
      operationId: R404
      summary: 'R404: Delete a Comment'
      description: 'Delete a specific comment. Access: OWN, SM'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to delete'
      responses:
        '204':
          description: 'Comment deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'
        '409':
          description: 'The comment cannot be deleted because it has associated votes or replies.'

  /api/comments/{comment_id}/reply:
    post:
      operationId: R405
      summary: 'R405: Reply to a Comment'
      description: 'Add a reply to a specific comment. Access: USR'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to reply to'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                body:
                  type: string
              required:
                - body
      responses:
        '201':
          description: 'Reply added successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

  /api/comments/{comment_id}/vote:
    post:
      operationId: R406
      summary: 'R406: Vote on a Comment'
      description: 'Vote (like/dislike) on a specific comment. Access: USR'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to vote on'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                is_like:
                  type: boolean
              required:
                - is_like
      responses:
        '201':
          description: 'Vote added successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

    put:
      operationId: R407
      summary: 'R407: Edit a Vote on a Comment'
      description: 'Edit an existing vote (like/dislike) on a specific comment. Access: OWN'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to update vote for'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                is_like:
                  type: boolean
              required:
                - is_like
      responses:
        '200':
          description: 'Vote updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

    delete:
      operationId: R408
      summary: 'R408: Remove Vote on a Comment'
      description: 'Remove an existing vote (like/dislike) from a specific comment. Access: OWN'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to remove vote from'
      responses:
        '204':
          description: 'Vote removed successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

  /api/comments/{comment_id}/report:
    post:
      operationId: R409
      summary: 'R409: Report a Comment'
      description: 'Report a specific comment for inappropriate content. Access: USR'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          required: true
          description: 'ID of the comment to report'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                reason:
                  type: string
              required:
                - reason
      responses:
        '201':
          description: 'Comment reported successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

  /comments/{comment_id}/edit:
    get:
      operationId: R410
      summary: 'R410: Edit Comment Form'
      description: 'Page that allows a user to update his comment. Access: OWN, SM'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          description: 'ID of the comment to update'
          required: true
      responses:
        '200':
          description: 'Ok. Show comment edition UI.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

  /comments/{comment_id}/report:
    get:
      operationId: R411
      summary: 'R411: Report Comment Form'
      description: 'Page that allows a user to report a comment. Access: USR'
      tags:
        - 'M04: Comments'
      parameters:
        - in: path
          name: comment_id
          schema:
            type: integer
          description: 'ID of the comment to report'
          required: true
      responses:
        '200':
          description: 'Ok. Show comment report UI.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Comment not found.'

  ########################################################### M05: Search ###########################################################
  /search/posts:
    get:
      operationId: R501
      summary: 'R501: Search Posts by Keywords'
      description: 'Retrieve a list of posts matching the given keywords. Access: USR, SM'
      tags:
        - 'M05: Search'
      parameters:
        - in: query
          name: keywords
          schema:
            type: string
          required: true
          description: 'Keywords to search for in post titles or content'
      responses:
        '200':
          description: 'List of posts matching the search criteria.'

  /search/comments:
    get:
      operationId: R502
      summary: 'R502: Search Comments by Keywords'
      description: 'Retrieve a list of comments matching the given keywords. Access: USR, SM'
      tags:
        - 'M05: Search'
      parameters:
        - in: query
          name: keywords
          schema:
            type: string
          required: true
          description: 'Keywords to search for in comment content'
      responses:
        '200':
          description: 'List of comments matching the search criteria.'
          content:

  /search/users:
    get:
      operationId: R503
      summary: 'R503: Search Users by Username or Email'
      description: 'Retrieve a list of users matching the given username or email. Access: USR, SM'
      tags:
        - 'M05: Search'
      parameters:
        - in: query
          name: query
          schema:
            type: string
          required: true
          description: 'Username or email to search for'
      responses:
        '200':
          description: 'List of users matching the search criteria.'

  /search/categories:
    get:
      operationId: R504
      summary: 'R504: Search Categories by Name'
      description: 'Retrieve a list of categories matching the given name. Access: USR, SM'
      tags:
        - 'M05: Search'
      parameters:
        - in: query
          name: name
          schema:
            type: string
          required: true
          description: 'Category name to search for'
      responses:
        '200':
          description: 'List of categories matching the search criteria.'

  ##################################################### M06: System Management #####################################################

  /sys/users/{id}/block:
    put:
      operationId: R601
      summary: 'R601: Block a User'
      description: 'Block a user from accessing the system. Access: SM'
      tags:
        - 'M06: System Management'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to block'
      responses:
        '204':
          description: 'User successfully blocked.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /sys/users/{id}/unblock:
    put:
      operationId: R602
      summary: 'R602: Unblock a User'
      description: 'Unblock a previously blocked user. Access: SM'
      tags:
        - 'M06: System Management'
      parameters:
        - in: path
          name: id
          schema:
            type: integer
          required: true
          description: 'ID of the user to unblock'
      responses:
        '204':
          description: 'User successfully unblocked.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'User not found.'

  /sys/reports:
    get:
      operationId: R603
      summary: 'R603: View All Reports'
      description: 'Retrieve a list of all reports submitted by users. Access: SM'
      tags:
        - 'M06: System Management'
      responses:
        '200':
          description: 'List of all reports.'
        '403':
          description: 'Permission denied.'

  /sys/reports/{report_id}/resolve:
    put:
      operationId: R604
      summary: 'R604: Resolve a Report'
      description: 'Mark a report as resolved. Access: SM'
      tags:
        - 'M06: System Management'
      parameters:
        - in: path
          name: report_id
          schema:
            type: integer
          required: true
          description: 'ID of the report to resolve'
      responses:
        '204':
          description: 'Report successfully resolved.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Report not found.'

  /sys/categories:
    post:
      operationId: R605
      summary: 'R605: Add a New Category'
      description: 'Create a new category in the system. Access: SM'
      tags:
        - 'M06: System Management'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
                  description: 'Name of the new category'
              required:
                - name
      responses:
        '201':
          description: 'Category successfully created.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'

  /sys/categories/{category_id}:
    put:
      operationId: R606
      summary: 'R606: Delete a Category'
      description: 'Update a category. Access: SM'
      tags:
        - 'M06: System Management'
      parameters:
        - in: path
          name: category_id
          schema:
            type: integer
          required: true
          description: 'ID of the category to delete'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                name:
                  type: string
              required:
                - name
      responses:
        '204':
          description: 'Category successfully deleted.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Category not found.'
    delete:
      operationId: R607
      summary: 'R607: Delete a Category'
      description: 'Remove a category from the system. Access: SM'
      tags:
        - 'M06: System Management'
      parameters:
        - in: path
          name: category_id
          schema:
            type: integer
          required: true
          description: 'ID of the category to delete'
      responses:
        '204':
          description: 'Category successfully deleted.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Category not found.'

  /sys/posts/{post_id}:
    delete:
      operationId: R608
      summary: 'R608: Force delete a Post'
      description: 'Force delete a specific post. Access: SM'
      tags:
        - 'M06: System Management'
      parameters:
        - in: path
          name: post_id
          schema:
            type: integer
          required: true
          description: 'ID of the post to delete'
      responses:
        '204':
          description: 'Post deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Post not found.'

  ####################################################### M07: Notifications ########################################################

  /api/notifications/follow/{notification_id}:
    delete:
      operationId: R701
      summary: 'R701: Delete Follow Notification'
      description: 'Delete a specific follow notification. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to delete'
      responses:
        '204':
          description: 'Notification deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

    put:
      operationId: R702
      summary: 'R702: Update Follow Notification Status'
      description: 'Mark a follow notification as viewed or not viewed. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to update'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                viewed:
                  type: boolean
              required:
                - viewed
      responses:
        '200':
          description: 'Notification status updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

  /api/notifications/vote/{notification_id}:
    delete:
      operationId: R703
      summary: 'R703: Delete Vote Notification'
      description: 'Delete a specific vote notification. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to delete'
      responses:
        '204':
          description: 'Notification deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

    put:
      operationId: R704
      summary: 'R704: Update Vote Notification Status'
      description: 'Mark a vote notification as viewed or not viewed. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to update'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                viewed:
                  type: boolean
              required:
                - viewed
      responses:
        '200':
          description: 'Notification status updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

  /api/notifications/comment/{notification_id}:
    delete:
      operationId: R705
      summary: 'R705: Delete Comment Notification'
      description: 'Delete a specific comment notification. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to delete'
      responses:
        '204':
          description: 'Notification deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

    put:
      operationId: R706
      summary: 'R706: Update Comment Notification Status'
      description: 'Mark a comment notification as viewed or not viewed. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to update'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                viewed:
                  type: boolean
              required:
                - viewed
      responses:
        '200':
          description: 'Notification status updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

  /api/notifications/post/{notification_id}:
    delete:
      operationId: R707
      summary: 'R707: Delete Post Notification'
      description: 'Delete a specific post notification. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to delete'
      responses:
        '204':
          description: 'Notification deleted successfully.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

    put:
      operationId: R708
      summary: 'R708: Update Post Notification Status'
      description: 'Mark a post notification as viewed or not viewed. Access: OWN'
      tags:
        - 'M07: Notifications'
      parameters:
        - in: path
          name: notification_id
          schema:
            type: integer
          required: true
          description: 'ID of the notification to update'
      requestBody:
        required: true
        content:
          application/x-www-form-urlencoded:
            schema:
              type: object
              properties:
                viewed:
                  type: boolean
              required:
                - viewed
      responses:
        '200':
          description: 'Notification status updated successfully.'
        '400':
          description: 'Request is invalid or malformed.'
        '403':
          description: 'Permission denied.'
        '404':
          description: 'Notification not found.'

######################################################### M08: Static Pages #########################################################

  /about:
    get:
      operationId: R802
      summary: 'R802: About Page'
      description: 'Show About page. Access: SM, USR, PUB'
      tags:
        - 'M08: Static Pages'
      responses:
        '200':
          description: 'About page returned successfully.'


```

---

## A8: Vertical prototype

The Vertical Prototype focuses on implementing the high-priority features marked as essential (indicated by an asterisk) in the common and theme requirements documents. Its purpose is to validate the proposed architecture while providing an opportunity to become familiar with the technologies used in the project.

Built using the LBAW Framework, the implementation spans all layers of the solution’s architecture, including the user interface, business logic, and data access. The prototype features pages for viewing, adding, editing, and deleting information, along with permission controls for accessing these pages. It also includes mechanisms for displaying error and success messages.

### 1. Implemented Features

#### 1.1. Implemented User Stories

| Identifier | Name | Priority | Description |
|:----------:|-----:|---------:|-------------|
|US101 | View Top News Feed | High | As a User, I want to view a feed of top news, so I can quickly access the most relevant or popular articles. |
|US102 | View Recent News Feed | High | As a User, I want to view a feed with the latest news, so that I can keep up with the latest updates and news. |
|US103 | View News Item | High | As a User, I want to view the full content of a news item, so that I can read the story in detail. |
|US104 | View News Item Comments | High | As a User, I want to view other users comments on a news story, so that I can see their opinions and interact with the content more fully. |
|US105 | Search for News Items and Comments | High | As a User, I want to search for news and reviews, so I can find specific information or topics of interest. |  
|US202 | View News Item Details | High | As an Authenticated User, I want to view the full details of a news item, so that I can get more information about the author, publication date, votes, and other metadata. |
|US203 | View Comment Details | High | As an Authenticated User, I want to view the full details of a comment on a news item, so that I can know who made the comment, when it was posted, and how many votes it has received. |
|US204 | Create News Item | High | As an Authenticated User, I want to create and publish a news item, so that I can share relevant information or content with other users. |
|US205 | Vote on News Item | High | As an Authenticated User, I want to be able to vote on news items so that I can express my opinion about the content and influence its visibility. |
|US207 | Comment on News Item | High | As an Authenticated User, I want to comment on a news item, so that I can participate in discussions and share my opinions. |
|US208 | View Other Users' Profiles | High | As an Authenticated User, I want to view other users' profiles, so that I can see their activities, reputation, and published content. |
|US209 | View Reputation of Other Users | High | As an Authenticated User, I want to view the reputation of other users, so that I can assess their credibility and influence within the community. |
|US210 | View News Items Tags | High | As an Authenticated User, I want to view the tags associated with a news item, so that I can better understand the context and related topics of the content. |
|US214 | View My Profile | High | As an Authenticated User, I want to view my own profile, so that I can see my activity, reputation, and published content. |
|US215 | Edit My Profile | High | As an Authenticated User, I want to edit my own profile, so that I can change my information and profile picture. |
|US217 | Logout | High | As an Authenticated User, I want to logout of my account, so that I can become un unauthenticated user. |  
|US301 | Edit News Item | High | As a News Author, I want to be able to edit an existing news item so that I can correct information or update content according to new data or events. |
|US401 | Edit Comment | High | As a Comment Author, I want to edit a comment I posted, so that I can correct errors or adjust the content according to new information or points of view. |
|US501 | Sign-in | High | As a Unauthenticated User, I want to authenticate into the system, so that I can access privileged information. |
|US502 | Sign-up | High | As a Unauthenticated User, I want to register myself into the system, so that I can access privileged information. |     

#### 1.2. Implemented Web Resources

> Module M01: Authentication

| Web Resource Reference | URL |
|------------------------|-----|
| R101: Register Form | GET /register |
| R102: Register a new user | POST /register |
| R103: Login Form | GET /login |
| R104: User login | POST /login |
| R105: Logout user | GET /logout |

> Module M02: Users

| Web Resource Reference | URL |
|------------------------|-----|
| R201: Get User Profile | GET /users/{id} |
| R203: Edit Profile Form | GET /users/{id}/edit |
| R204: Update User Profile | PUT /api/users/{id}/edit |

> Module M03: News Posts

| Web Resource Reference | URL |
|------------------------|-----|
| R301: Create a New Post | GET /posts |
| R301: Create a New Post (API) | POST /api/posts |
| R304: Edit a Post | GET /posts/{post_id} |
| R304: Edit a Post (API) | PUT /api/posts/{post_id} |
| R306: List Posts by Category | GET /posts/category/{category_id} |
| R307: Vote on a Post (API) | POST /api/posts/{post_id}/vote |
| R308: Edit Vote on a Post (API) | PUT /api/posts/{post_id}/vote |
| R309: Remove Vote on a Post (API) | DELETE /api/posts/{post_id}/vote |
| R314: Create Post Form | GET /posts/create |
| R315: Edit Post Form | GET /posts/{post_id}/edit |

> Module M04: Comments

| Web Resource Reference | URL |
|------------------------|-----|
| R401: Add a Comment to a Post | POST /api/posts/{post_id}/comments |
| R403: Edit a Comment | PUT /api/comments/{comment_id} |
| R406: Vote on a Comment | POST /api/comments/{comment_id}/vote |
| R407: Edit a Vote on a Comment | PUT /api/comments/{comment_id}/vote |
| R408: Remove Vote on a Comment | DELETE /api/comments/{comment_id}/vote |
| R410: Edit Comment Form | GET /comments/{comment_id}/edit |

> Module M05: Search

| Web Resource Reference | URL |
|------------------------|-----|
| R501: Search Posts by Keywords | GET /search/posts |
| R503: Search Users by Username or Email | GET /search/users |

### 2. Prototype

Our objective was to establish the core features of the project, ensuring functional robustness and user-focused utility. While the visual design has not been our main focus and thus remains in a basic state, it effectively demonstrates the overall layout and facilitates straightforward navigation throughout the website.

---

## Revision history

Changes made to the first submission: N/A

---

GROUP2484, 07/10/2024

* Carlota Leite
* Alexandre Santos (Editor)
* Eduarda Araújo
* João Couto