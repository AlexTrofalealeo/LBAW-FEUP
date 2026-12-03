---
title: EBD
---












# EBD: Database Specification Component

> **NewsNet** is a web-based collaborative news management platform, developed by a group of students in the context of the LBAW course. It is designed for news lovers and aspiring journalists to have a place to create, share and engage in news.

## A4: Conceptual Data Model

The Conceptual Data Model focuses on defining the entities and relationships within the domain that will be stored in the database. At this stage, we simplify the model to include only the core concepts relevant to the database design, detailing the system’s data requirements. The project scope should lead to identifying around 10 key organizational entities.

The model is represented using a UML class diagram, which includes classes, associations, roles, and multiplicities. Each class will specify attributes, associations, and constraints. Any business rules or additional constraints not captured in the diagram are explained through notes or OCL (Object Constraint Language).

### 1. Class diagram

Figure 1 shows a UML diagram of the primary organizational entities for the **NewsNet** platform, detailing their relationships, attributes and their domains, as well as the multiplicity of these relationships.

![database](uploads/a4cac76f09515ae5ef52b4562fc8b045/database.png)

_Figure 1: NewsNet Class Diagram._

### 2. Additional Business Rules

Business rules or limitations that are unable to be depicted in the UML class diagram are included as UML notes in the diagram itself or as separate notes in this section.

| Identifier | Name | Description |
|:----------:|-----:|-------------|
| BR01 | Account Deletion | Upon account deletion, shared user data (e.g. comments, reviews, likes) is kept but is made anonymous. |
| BR02 | User Reputation | User reputation is dependent on the votes received on his posts or comments. |
| BR03 | Content Deletion | A post or comment cannot be deleted by its author if it has votes or comments. |
| BR04 | Vote Own Content | A user is unable to vote on their own article or comment. |
| BR05 | Comment Date | Every comment date must be after the article date. |
| BR06 | Self Report | A user is unable to report himself or his own content. |
| BR07 | Self Follow | A user is unable to follow himself. |
| BR08 | Notification Date | Every notification date must be the same as the date of the action being notified. |
| BR09 | Block and Unblock | Only System Managers can block or unblock users. |
| BR10 | Forced Deletion | System Managers can delete any user account or content. |
| BR11 | New Categories | Only System Managers can add new categories. |
| BR12 | Edition Date | If it exists, every edition date must be after the creation date. |
| BR13 | Content Edition | Only the owner of a content can edit it or, apart from System Managers, delete it. |
| BR14 | Single Vote | A user can only vote once on a post or comment. |
| BR15 | Automatic Notifications | Notifications should be added automatically when the action to be notified is processed. |
| BR16 | Reply Date | Every reply date must be after the parent comment date. |

_Table 1: NewsNet Business Rules._

---

## A5: Relational Schema, validation and schema refinement

This artifact presents the Relational Schema derived from the Conceptual Data Model.

The Relational Schema outlines the table structures, including attributes, data types, primary and foreign keys, and integrity constraints such as UNIQUE, DEFAULT, NOT NULL, and CHECK. Relations are described in a compact format, specifying the keys and references between tables.

For clarity, the domains of attributes and constraints, such as CHECK and DEFAULT values, are also represented in SQL as an annex.

To ensure the schema's validity, all functional dependencies are identified, and the tables are normalized. If the schema does not meet Boyce-Codd Normal Form (BCNF) requirements, it is refined through normalization.

### 1. Relational Schema

> The Relational Schema includes the relation schemas, attributes, domains, primary keys, foreign keys and other integrity rules: UNIQUE, DEFAULT, NOT NULL, CHECK.\
> Relation schemas are specified in the compact notation:

| Relation reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | users(<ins>user_id</ins>, username **UK NN**, email **UK NN**, password **NN**, reputation **DF** 0, created_time **DF** today) |
| R02 | system_managers(<ins>sm_id</ins> → users) |
| R03 | follows(<ins>follower_id</ins> → users, <ins>followed_id</ins> → users, **CK** follower_id <> followed_id) |
| R04 | categories(<ins>category_id</ins>, name **UK NN**) |
| R05 | user_category(<ins>user_id</ins> → users, <ins>category_id</ins> → categories) |
| R06 | posts(<ins>post_id</ins>, user_id → users, title **NN**, body **NN**, created_time **DF** today, updated_time, **CK** (updated_time IS NULL OR updated_time > created_time)) |
| R07 | post_categories(<ins>post_id</ins> → posts, <ins>category_id</ins> → categories) |
| R08 | comments(<ins>comment_id</ins>, post_id → posts, user_id → users, body **NN**, created_time **DF** today, updated_time, **CK** (updated_time IS NULL OR updated_time > created_time)) |
| R09 | replies(<ins>parent_comment_id</ins> → comments, <ins>comment_id</ins> → comments, **CK** parent_comment_id <> comment_id) |
| R10 | post_votes(<ins>vote_id</ins>, user_id → users, post_id → posts, is_like **NN**, time **DF** today) |
| R11 | comment_votes(<ins>vote_id</ins>, user_id → users, comment_id → comments, is_like **NN**, time **DF** today) |
| R12 | user_favorites(<ins>user_id</ins> → users, <ins>post_id</ins> → posts) |
| R13 | follow_notification(<ins>notification_id</ins>, user_id → users, follower_id → users, viewed **DF** FALSE, time **DF** today) |
| R14 | vote_notification(<ins>notification_id</ins>, user_id → users, post_id → posts, comment_id → comments, viewed **DF** FALSE, time **DF** today) |
| R15 | comment_notification(<ins>notification_id</ins>, user_id → users, post_id → posts, parent_comment_id → comments, viewed **DF** FALSE, time **DF** today) |
| R16 | post_notification(<ins>notification_id</ins>, user_id → users, author_id → users, post_id → posts, viewed **DF** FALSE, time **DF** today) |
| R17 | user_report(<ins>report_id</ins>, reporter_id → users, reported_id → users, reason **NN**, time **DF** today, **CK** reporter_id <> reported_id) |
| R18 | post_report(<ins>report_id</ins>, reporter_id → users, reported_id → users, post_id → posts, reason **NN**, time **DF** today) |
| R19 | comment_report(<ins>report_id</ins>, reporter_id → users, reported_id → users, comment_id → comments, reason **NN**, time **DF** today) |
| R20 | blocked_user(<ins>blocked_id</ins> → users, blocked_at **DF** today, reason, report_id → user_report) |

_Table 2: NewsNet Relational Schema._

### 2. Domains

> The specification of additional domains can also be made in a compact form, using the notation:

| Domain Name | Domain Specification |
|-------------|----------------------|
| Today | DATE DEFAULT CURRENT_DATE |

_Table 3: NewsNet Domains._

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.

| **TABLE R01** | users |
|---------------|------|
| **Keys** | { user_id }, { username }, { email } |
| **Functional Dependencies:** |  |
| FD0101 | {user_id} → {username, email, password, reputation, created_time} |
| FD0102 | {username} → {user_id, email, password, reputation, created_time} |
| FD0103 | {email} → {user_id, username, password, reputation, created_time} |
| **NORMAL FORM** | BCNF |

_Table 4: NewsNet User Schema Validation._

| **TABLE R02** | system_managers |
|---------------|------|
| **Keys** | { sm_id } |
| **Functional Dependencies:** | None |
| **NORMAL FORM** | BCNF |

_Table 5: NewsNet System Manager Schema Validation._

| **TABLE R03** | follows |
|---------------|------|
| **Keys** | { follower_id }, { followed_id } |
| **Functional Dependencies:** | None |
| **NORMAL FORM** | BCNF |

_Table 6: NewsNet Follow Schema Validation._

| **TABLE R04** | categories |
|---------------|------|
| **Keys** | { category_id } |
| **Functional Dependencies:** |  |
| FD0401 | {category_id} → {name} |
| **NORMAL FORM** | BCNF |

_Table 7: NewsNet Category Schema Validation._

| **TABLE R05** | user_category |
|---------------|------|
| **Keys** | { user_id }, { category_id } |
| **Functional Dependencies:** | None |
| **NORMAL FORM** | BCNF |

_Table 8: NewsNet User Category Schema Validation._

| **TABLE R06** | posts |
|---------------|------|
| **Keys** | { post_id } |
| **Functional Dependencies:** |  |
| FD0601 | {post_id} → {user_id, title, body, created_time, updated_time} |
| **NORMAL FORM** | BCNF |

_Table 9: NewsNet Post Schema Validation._

| **TABLE R07** | post_categories |
|---------------|------|
| **Keys** | { post_id }, { category_id } |
| **Functional Dependencies:** | None |
| **NORMAL FORM** | BCNF |

_Table 10: NewsNet Post Category Schema Validation._

| **TABLE R08** | comments |
|---------------|------|
| **Keys** | { comment_id } |
| **Functional Dependencies:** |  |
| FD0801 | {comment_id} → {post_id, user_id, body, created_time, updated_time} |
| **NORMAL FORM** | BCNF |

_Table 11: NewsNet Comment Schema Validation._

| **TABLE R09** | replies |
|---------------|------|
| **Keys** | { parent_comment_id }, { comment_id } |
| **Functional Dependencies:** | None |
| **NORMAL FORM** | BCNF |

_Table 12: NewsNet Reply Schema Validation._

| **TABLE R10** | post_votes |
|---------------|------|
| **Keys** | { vote_id } |
| **Functional Dependencies:** |  |
| FD1001 | {vote_id} → {user_id, post_id, is_like, time} |
| **NORMAL FORM** | BCNF |

_Table 13: NewsNet Post Vote Schema Validation._

| **TABLE R11** | comment_votes |
|---------------|------|
| **Keys** | { vote_id } |
| **Functional Dependencies:** |  |
| FD1001 | {vote_id} → {user_id, comment_id, is_like, time} |
| **NORMAL FORM** | BCNF |

_Table 14: NewsNet Comment Vote Schema Validation._~

| **TABLE R12** | user_favorites |
|---------------|------|
| **Keys** | { user_id }, { post_id } |
| **Functional Dependencies:** | None |
| **NORMAL FORM** | BCNF |

_Table 15: NewsNet User Favorite Schema Validation._

| **TABLE R13** | follow_notification |
|---------------|------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD1001 | {notification_id} → {user_id, follower_id, viewed, time} |
| **NORMAL FORM** | BCNF |

_Table 16: NewsNet Follow Notification Schema Validation._

| **TABLE R14** | vote_notification |
|---------------|------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD1001 | {notification_id} → {user_id, post_id, comment_id, viewed, time} |
| **NORMAL FORM** | BCNF |

_Table 17: NewsNet Vote Notification Schema Validation._

| **TABLE R15** | comment_notification |
|---------------|------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD1001 | {notification_id} → {user_id, post_id, parent_comment_id, viewed, time} |
| **NORMAL FORM** | BCNF |

_Table 18: NewsNet Comment Notification Schema Validation._

| **TABLE R16** | post_notification |
|---------------|------|
| **Keys** | { notification_id } |
| **Functional Dependencies:** |  |
| FD1001 | {notification_id} → {user_id, author_id, post_id, viewed, time} |
| **NORMAL FORM** | BCNF |

_Table 19: NewsNet Post Notification Schema Validation._

| **TABLE R17** | user_report |
|---------------|------|
| **Keys** | { report_id } |
| **Functional Dependencies:** |  |
| FD1001 | {report_id} → {reporter_id, reported_id, reason, time} |
| **NORMAL FORM** | BCNF |

_Table 20: NewsNet User Report Schema Validation._

| **TABLE R18** | post_report |
|---------------|------|
| **Keys** | { report_id } |
| **Functional Dependencies:** |  |
| FD1001 | {report_id} → {reporter_id, reported_id, post_id, reason, time} |
| **NORMAL FORM** | BCNF |

_Table 21: NewsNet Post Report Schema Validation._

| **TABLE R19** | comment_report |
|---------------|------|
| **Keys** | { report_id } |
| **Functional Dependencies:** |  |
| FD1001 | {report_id} → {reporter_id, reported_id, comment_id, reason, time} |
| **NORMAL FORM** | BCNF |

_Table 22: NewsNet Comment Report Schema Validation._

| **TABLE R20** | blocked_user |
|---------------|------|
| **Keys** | { blocked_id } |
| **Functional Dependencies:** |  |
| FD1001 | {blocked_id} → {blocked_at, reason, report_id} |
| **NORMAL FORM** | BCNF |

_Table 23: NewsNet Blocked User Schema Validation._

> Since all relations are in the Boyce–Codd Normal Form (BCNF), the relational schema is also in the BCNF and, therefore, the schema does not need to be further normalized.

---

## A6: Indexes, triggers, transactions and database population

> The primary goal of this artifact is to optimize the performance, maintain data consistency, and ensure efficient transaction management within the NewsNet database. This involves designing indexes for rapid data retrieval, implementing triggers to enforce business rules and maintain data integrity, defining transactions to handle multiple operations reliably, and creating a plan for initial data population.

### 1. Database Workload

> The following tables provide estimates of the predicted database load for each main table, including order of magnitude and anticipated growth.

| **Relation reference** | **Relation Name** | **Order of magnitude** | **Estimated growth** |
|------------------------|-------------------|------------------------|----------------------|
| R01 | users | 10k | 10 / day |
| R02 | system_managers | 100 | 1 / month |
| R03 | follows | 100k | 1k / day |
| R04 | categories | 100 | 1 / month |
| R05 | user_category | 10k | 100 / day |
| R06 | posts | 100k | 10k / day |
| R07 | post_categories | 10k | 1k / day |
| R08 | comments | 100k | 10k / day |
| R09 | replies | 10k | 1k / day |
| R10 | post_votes | 100k | 1k / day |
| R11 | comment_votes | 100k | 1k / day |
| R12 | user_favorites | 10k | 100 / day |
| R13 | follow_notification | 100k | 1k / day |
| R14 | vote_notification | 100k | 1k / day |
| R15 | comment_notification | 100k | 1k / day |
| R16 | post_notification | 10k | 100 / day |
| R17 | user_report | 1k | 1 / day |
| R18 | post_report | 10k | 1 / day |
| R19 | comment_report | 10k | 10 / day |
| R20 | blocked_users | 100  | 1 / day |

_Table 24: NewsNet Workload._

### 2. Proposed Indices

#### 2.1. Performance Indices

<!-- | **Index** | IDX01 |
|-----------|-------|
| **Relation** | posts |
| **Attribute** | user_id |
| **Type** | Hash|
| **Cardinality** | medium |
| **Clustering** | No|
| **Justification** | On a Collaborative News platform, personalized feeds and news search by author should be important, which is why this index enhances the performance of queries that fetch all posts created by a specific user. |
| `SQL code` | ```CREATE INDEX index_posts_user_id ON posts USING hash(user_id);``` |      -->
<table>
<tr>
<th> <b>Index</b> </th> <th> IDX01 </th>
</tr>
<tr>
<td> <b>Relation</b> </td> <td> posts </td>
</tr>
<tr>
<td> <b>Attribute</b> </td> <td> user_id </td>
</tr>
<tr>
<td> <b>Type</b> </td> <td> Hash </td>
</tr>
<tr>
<td> <b>Cardinality</b> </td> <td> medium </td>
</tr>
<tr>
<td> <b>Clustering</b> </td> <td> No </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> On a Collaborative News platform, personalized feeds and news search by author should be important, which is why this index enhances the performance of queries that fetch all posts created by a specific user. </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE INDEX index_posts_user_id ON posts USING hash(user_id);
```

</td>
</tr>
</table>

_Table 25: NewsNet Posts User Index._


<!-- | **Index** | IDX02 |
|-----------|-------|
| **Relation** | comments |
| **Attribute** | post_id |
| **Type** | Hash |
| **Cardinality** | high |
| **Clustering** | No |
| **Justification** | As a high number of comments on the platform is expected, this index optimizes the retrieval of comments for a specific post. |
| `SQL code` | ```CREATE INDEX index_comments_post_id ON comments USING hash(post_id);``` |    --> 
<table>
<tr>
<th> <b>Index</b> </th> <th> IDX02 </th>
</tr>
<tr>
<td> <b>Relation</b> </td> <td> comments </td>
</tr>
<tr>
<td> <b>Attribute</b> </td> <td> post_id </td>
</tr>
<tr>
<td> <b>Type</b> </td> <td> Hash </td>
</tr>
<tr>
<td> <b>Cardinality</b> </td> <td> high </td>
</tr>
<tr>
<td> <b>Clustering</b> </td> <td> No </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> As a high number of comments on the platform is expected, this index optimizes the retrieval of comments for a specific post. </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE INDEX index_comments_post_id ON comments USING hash(post_id);
```

</td>
</tr>
</table>

_Table 26: NewsNet Post Comments Index._


<!-- | **Index** | IDX03 |
|-----------|-------|
| **Relation** | posts |
| **Attribute** | created_time |
| **Type** | B-tree |
| **Cardinality** | high |
| **Clustering** | Yes |
| **Justification** | In order to retrieve recent posts efficiently, this index proves to be crucial for speeding up queries that order posts by creation time. Clustering ensures that similar timestamps are kept together, optimizing access time for recent content. |
| `SQL code` | ```CREATE INDEX index_posts_created_time ON posts USING btree(created_time);``` <br> ```CLUSTER posts USING index_posts_created_time;``` |      -->
<table>
<tr>
<th> <b>Index</b> </th> <th> IDX03 </th>
</tr>
<tr>
<td> <b>Relation</b> </td> <td> posts </td>
</tr>
<tr>
<td> <b>Attribute</b> </td> <td> created_time </td>
</tr>
<tr>
<td> <b>Type</b> </td> <td> B-tree </td>
</tr>
<tr>
<td> <b>Cardinality</b> </td> <td> high </td>
</tr>
<tr>
<td> <b>Clustering</b> </td> <td> Yes </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> In order to retrieve recent posts efficiently, this index proves to be crucial for speeding up queries that order posts by creation time. Clustering ensures that similar timestamps are kept together, optimizing access time for recent content. </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE INDEX index_posts_created_time ON posts USING btree(created_time);
CLUSTER posts USING index_posts_created_time;
```

</td>
</tr>
</table>

_Table 27: NewsNet Post Created Time Index._


#### 2.2. Full-text Search Indices

<table>
<tr>
<th> <b>Index</b> </th> <th> IDX04 </th>
</tr>
<tr>
<td> <b>Relation</b> </td> <td> posts </td>
</tr>
<tr>
<td> <b>Attribute</b> </td> <td> title, body </td>
</tr>
<tr>
<td> <b>Type</b> </td> <td> GIN </td>
</tr>
<tr>
<td> <b>Clustering</b> </td> <td> No </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> To provide full-text search features to look for posts based on matching titles or body content. The index type is GIN because the indexed fields are not expected to change often. </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
ALTER TABLE posts
ADD COLUMN tsvectors TSVECTOR;

CREATE FUNCTION posts_search_update()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
    IF TG_OP = 'INSERT' THEN
            NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.title), 'A') ||
            setweight(to_tsvector('english', NEW.body), 'B')
            );
    END IF;
    IF TG_OP = 'UPDATE' THEN
            IF (NEW.title <> OLD.title OR NEW.body <> OLD.body) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.title), 'A') ||
                setweight(to_tsvector('english', NEW.body), 'B')
            );
            END IF;
    END IF;
    RETURN NEW;
    END 
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER posts_search_update
BEFORE INSERT OR UPDATE ON posts
FOR EACH ROW
EXECUTE PROCEDURE posts_search_update();

CREATE INDEX search_idx ON posts USING GIN (tsvectors);
```

</td>
</tr>
</table>

_Table 28: NewsNet Full-text Search Index._


### 3. Triggers

<!-- | **Trigger** | TRIGGER01 |
|-------------|-----------|
| **Description** | Trigger description, including reference to the business rules involved |
| `SQL code` |  | -->
<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER01 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A post cannot be deleted by its author if it has votes or comments (BR03). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION prevent_post_deletion()
RETURNS TRIGGER AS
$BODY$
    BEGIN
        IF (SELECT COUNT(*) FROM comments WHERE post_id = OLD.post_id) > 0 OR
        (SELECT COUNT(*) FROM post_votes WHERE post_id = OLD.post_id) > 0 
        THEN
        RAISE EXCEPTION 'Cannot delete content with existing votes or comments.';
        END IF;
        RETURN OLD;
    END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_post_deletion
BEFORE DELETE ON posts
FOR EACH ROW 
EXECUTE PROCEDURE prevent_post_deletion();
```

</td>
</tr>
</table>

_Table 29: NewsNet Prevent Post Deletion Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER02 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A comment cannot be deleted by its author if it has votes or replies (BR03). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION prevent_comment_deletion()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF (SELECT COUNT(*) FROM replies WHERE parent_comment_id = OLD.comment_id) > 0 OR
        (SELECT COUNT(*) FROM comment_votes WHERE comment_id = OLD.comment_id) > 0 
        THEN
        RAISE EXCEPTION 'Cannot delete content with existing votes or comments.';
        END IF;
        RETURN OLD;
    END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_comment_deletion
BEFORE DELETE ON comments
FOR EACH ROW 
EXECUTE PROCEDURE prevent_comment_deletion();
```

</td>
</tr>
</table>

_Table 30: NewsNet Prevent Comment Deletion Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER03 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A Notification should be added automatically when a user is followed (BR15). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION create_follow_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO follow_notification (user_id, follower_id, time)
        VALUES (NEW.followed_id, NEW.follower_id, NOW());
        RETURN NEW;
    END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_follow_notification
AFTER INSERT ON follows
FOR EACH ROW
EXECUTE PROCEDURE create_follow_notification();
```

</td>
</tr>
</table>

_Table 31: NewsNet Follow Notification Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER04 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A Notification should be added automatically when a user's post is voted up (BR15). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION create_vote_notification_post()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO vote_notification (user_id, post_id, time)
        VALUES ((SELECT user_id FROM posts WHERE post_id = NEW.post_id), NEW.post_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_vote_notification_post
AFTER INSERT ON post_votes
FOR EACH ROW
EXECUTE PROCEDURE create_vote_notification_post();
```

</td>
</tr>
</table>

_Table 32: NewsNet Post Vote Notification Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER05 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A Notification should be added automatically when a user's comment is voted up (BR15). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION create_vote_notification_comment()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO vote_notification (user_id, comment_id, time)
        VALUES ((SELECT user_id FROM comments WHERE comment_id = NEW.comment_id), NEW.comment_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_vote_notification_comment
AFTER INSERT ON comment_votes
FOR EACH ROW
EXECUTE PROCEDURE create_vote_notification_comment();
```

</td>
</tr>
</table>

_Table 33: NewsNet  Comment Vote Notification Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER06 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A Notification should be added automatically when a user's post is commented on (BR15). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION create_comment_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO comment_notification (user_id, post_id, comment_id, time)
        VALUES ((SELECT user_id FROM posts WHERE post_id = NEW.post_id), NEW.post_id, NEW.comment_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_comment_notification
AFTER INSERT ON comments
FOR EACH ROW
EXECUTE PROCEDURE create_comment_notification();
```

</td>
</tr>
</table>

_Table 34: NewsNet Comment Notification Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER07 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A Notification should be added automatically when a user's comment is replied (BR15). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION create_reply_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO comment_notification (user_id, post_id, parent_comment_id, comment_id, time)
        VALUES ((SELECT user_id FROM comments WHERE comment_id = NEW.parent_comment_id), (SELECT post_id FROM comments WHERE comment_id = NEW.comment_id), NEW.parent_comment_id, NEW.comment_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_reply_notification
AFTER INSERT ON replies
FOR EACH ROW
EXECUTE PROCEDURE create_reply_notification();
```

</td>
</tr>
</table>

_Table 35: NewsNet Reply Notification Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER08 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A Notification should be added automatically when a followed user posts (BR15). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION create_post_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO post_notification (user_id, author_id, post_id, time)
        SELECT follower_id, NEW.user_id, NEW.post_id, NOW()
        FROM follows
        WHERE followed_id = NEW.user_id;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_post_notification
AFTER INSERT ON posts
FOR EACH ROW
EXECUTE PROCEDURE create_post_notification();
```

</td>
</tr>
</table>

_Table 36: NewsNet Post Notification Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER09 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> User reputation is dependent on the votes received on his posts (BR02). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION update_user_reputation() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF TG_TABLE_NAME = 'post_votes' THEN
            IF NEW.is_like THEN
                UPDATE users
                SET reputation = reputation + 1
                WHERE user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id);
            ELSE
                UPDATE users
                SET reputation = reputation - 1
                WHERE user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id);
            END IF;
        ELSIF TG_TABLE_NAME = 'comment_votes' THEN
            IF NEW.is_like THEN
                UPDATE users
                SET reputation = reputation + 1
                WHERE user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id);
            ELSE
                UPDATE users
                SET reputation = reputation - 1
                WHERE user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id);
            END IF;
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

-- Trigger for post votes
CREATE TRIGGER update_reputation_post_vote
AFTER INSERT ON post_votes
FOR EACH ROW
EXECUTE PROCEDURE update_user_reputation();
```

</td>
</tr>
</table>

_Table 37: NewsNet User Reputation (posts) Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER10 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> User reputation is dependent on the votes received on his comments (BR02). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION update_user_reputation() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF TG_TABLE_NAME = 'post_votes' THEN
            IF NEW.is_like THEN
                UPDATE users
                SET reputation = reputation + 1
                WHERE user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id);
            ELSE
                UPDATE users
                SET reputation = reputation - 1
                WHERE user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id);
            END IF;
        ELSIF TG_TABLE_NAME = 'comment_votes' THEN
            IF NEW.is_like THEN
                UPDATE users
                SET reputation = reputation + 1
                WHERE user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id);
            ELSE
                UPDATE users
                SET reputation = reputation - 1
                WHERE user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id);
            END IF;
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

-- Trigger for comment votes
CREATE TRIGGER update_reputation_comment_vote
AFTER INSERT ON comment_votes
FOR EACH ROW
EXECUTE PROCEDURE update_user_reputation();
```

</td>
</tr>
</table>

_Table 38: NewsNet User Reputation (comments) Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER11 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Every comment date must be after the article date (BR05). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION check_comment_date() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.created_time < (SELECT created_time FROM posts WHERE post_id = NEW.post_id) THEN
            RAISE EXCEPTION 'Comment date must be after the article date';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_comment_date_trigger
BEFORE INSERT OR UPDATE ON comments
FOR EACH ROW EXECUTE PROCEDURE check_comment_date();
```

</td>
</tr>
</table>

_Table 39: NewsNet Comment Date Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER12 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Every reply date must be after the parent comment date (BR16). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION check_reply_date() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF (SELECT created_time FROM comments WHERE comment_id = NEW.comment_id) < (SELECT created_time FROM comments WHERE comment_id = NEW.parent_comment_id) THEN
            RAISE EXCEPTION 'Reply date must be after the parent comment date';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_reply_date_trigger
BEFORE INSERT OR UPDATE ON replies
FOR EACH ROW EXECUTE PROCEDURE check_reply_date();
```

</td>
</tr>
</table>

_Table 40: NewsNet Reply Date Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER13 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A user is unable to vote on their own article (BR04). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION no_self_vote_post() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id) THEN
            RAISE EXCEPTION 'User cannot vote on their own post';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_vote_post_trigger
BEFORE INSERT OR UPDATE ON post_votes
FOR EACH ROW EXECUTE PROCEDURE no_self_vote_post();
```

</td>
</tr>
</table>

_Table 41: NewsNet No Post Self Vote Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER14 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A user is unable to vote on their own comment (BR04). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION no_self_vote_comment() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id) THEN
            RAISE EXCEPTION 'User cannot vote on their own comment';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_vote_comment_trigger
BEFORE INSERT OR UPDATE ON comment_votes
FOR EACH ROW EXECUTE PROCEDURE no_self_vote_comment();
```

</td>
</tr>
</table>

_Table 42: NewsNet No Comment Self Vote Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER15 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A user is unable to report his own post (BR06). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION no_self_report_post() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.reporter_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id) THEN
            RAISE EXCEPTION 'User cannot report their own post';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_report_post_trigger
BEFORE INSERT OR UPDATE ON post_report
FOR EACH ROW EXECUTE PROCEDURE no_self_report_post();
```

</td>
</tr>
</table>

_Table 43: NewsNet No Post Self Report Trigger._


<table>
<tr>
<th> <b>Trigger</b> </th> <th> TRIGGER16 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> A user is unable to report his own comment (BR06). </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
CREATE FUNCTION no_self_report_comment() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.reporter_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id) THEN
            RAISE EXCEPTION 'User cannot report their own comment';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_report_comment_trigger
BEFORE INSERT OR UPDATE ON comment_report
FOR EACH ROW EXECUTE PROCEDURE no_self_report_comment();
```

</td>
</tr>
</table>

_Table 44: NewsNet No Comment Self Report Trigger._


### 4. Transactions

> Transactions needed to assure the integrity of the data.

<!-- | SQL Reference | Transaction Name |
|---------------|------------------|
| Justification | Justification for the transaction. |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code` |  | -->
<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN01 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Insert a new post by a user. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> Ensures that all steps in creating a post, including inserting the post and associating categories, are committed as a unit. REPEATABLE READ is chosen to prevent inconsistent reads if other posts are being created concurrently. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO posts (user_id, title, body, created_time)
VALUES ($user_id, $title, $body, NOW());

INSERT INTO post_categories (post_id, category_id)
VALUES (currval('posts_post_id_seq'), $category_id);

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 45: NewsNet Create Post Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN02 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Retrieve follow notifications for a user in a read-only transaction. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> To provide consistent data while ensuring high performance, a read-only transaction with SERIALIZABLE READ ONLY isolation level is used to prevent updates during the transaction. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM follow_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 46: NewsNet Get Follow Notification Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN03 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Retrieve vote notifications for a user in a read-only transaction. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> To provide consistent data while ensuring high performance, a read-only transaction with SERIALIZABLE READ ONLY isolation level is used to prevent updates during the transaction. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM vote_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 47: NewsNet Get Vote Notification Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN04 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Retrieve comment notifications for a user in a read-only transaction. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> To provide consistent data while ensuring high performance, a read-only transaction with SERIALIZABLE READ ONLY isolation level is used to prevent updates during the transaction. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM comment_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 48: NewsNet Get Comment Notification Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN05 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Retrieve post notifications for a user in a read-only transaction. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> To provide consistent data while ensuring high performance, a read-only transaction with SERIALIZABLE READ ONLY isolation level is used to prevent updates during the transaction. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM post_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 49: NewsNet Get Post Notification Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN06 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Retrieve all comments for a specific post in a read-only transaction. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> Since this is a read-only operation with no risk of modification, SERIALIZABLE READ ONLY isolation level is used to ensure consistent reads. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT *
FROM comments 
WHERE post_id = $post_id 
ORDER BY created_time ASC;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 50: NewsNet Get Post Comments Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN07 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Insert a reply to an existing comment on a post. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> Ensures that the reply is inserted in a consistent manner, maintaining a strict order. REPEATABLE READ ensures no concurrent replies cause inconsistent replies within the transaction. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO comments (post_id, user_id, body, created_time)
VALUES ($post_id, $user_id, $body, NOW());

INSERT INTO replies (parent_comment_id, comment_id)
VALUES ($parent_comment_id, currval('comments_comment_id_seq'));

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 51: NewsNet Create Comment Reply Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN08 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Retrieve all comment replies for a specific comment in a read-only transaction. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> Since this is a read-only operation with no risk of modification, SERIALIZABLE READ ONLY isolation level is used to ensure consistent reads. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT *
FROM replies 
WHERE parent_comment_id = $parent_comment_id 
ORDER BY created_time ASC;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 52: NewsNet Get Comment Replies Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN09 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td>  Insert or update a user's vote on a post. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> Ensures consistent voting records by preventing race conditions where multiple votes from the same user could occur simultaneously. REPEATABLE READ is used to prevent inconsistent voting behavior. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO post_votes (user_id, post_id, is_like, time)
VALUES ($user_id, $post_id, $is_like, NOW())
ON CONFLICT (user_id, post_id)
DO UPDATE SET is_like = EXCLUDED.is_like, time = NOW();

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 53: NewsNet Create Post Vote Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN10 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Mark a follow notification as viewed for a user. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> This transaction ensures that marking a follow notification as viewed happens atomically. REPEATABLE READ is chosen to prevent inconsistent state if multiple notifications are marked read simultaneously. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE follow_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 54: NewsNet Mark Follow Notification As Viewed Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN11 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Mark a vote notification as viewed for a user. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> This transaction ensures that marking a vote notification as viewed happens atomically. REPEATABLE READ is chosen to prevent inconsistent state if multiple notifications are marked read simultaneously. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE vote_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 55: NewsNet Mark Vote Notification As Viewed Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN12 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Mark a comment notification as viewed for a user. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> This transaction ensures that marking a comment notification as viewed happens atomically. REPEATABLE READ is chosen to prevent inconsistent state if multiple notifications are marked read simultaneously. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE comment_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 56: NewsNet Mark Comment Notification As Viewed Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN13 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Mark a post notification as viewed for a user. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> This transaction ensures that marking a post notification as viewed happens atomically. REPEATABLE READ is chosen to prevent inconsistent state if multiple notifications are marked read simultaneously. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> REPEATABLE READ </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE post_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 57: NewsNet Mark Post Notification As Viewed Transaction._


<table>
<tr>
<th> <b>Transaction</b> </th> <th> TRAN14 </th>
</tr>
<tr>
<td> <b>Description</b> </td> <td> Delete a user from the database. </td>
</tr>
<tr>
<td> <b>Justification</b> </td> <td> To maintain the integrity of the database, it is crucial to use a transaction when deleting a user. If the transaction fails, a ROLLBACK will be executed to revert all changes, thus maintaining data consistency. </td>
</tr>
<tr>
<td> <b>Isolation Level</b> </td> <td> SERIALIZABLE READ ONLY </td>
</tr>
<tr>
<td> 

`SQL code` 

</td>
<td>

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

DELETE FROM users WHERE user_id = $user_id;

END TRANSACTION;
```

</td>
</tr>
</table>

_Table 58: NewsNet Delete User Transaction._


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation script can also be found in the repository at: [here](../../sql/db.sql).

```sql
-- CREATE DATABASE newsnet_db;

CREATE SCHEMA IF NOT EXISTS lbaw2484;
SET search_path TO lbaw2484;

-- Drop tables if they exist to reset the database
DROP TABLE IF EXISTS blocked_users CASCADE;
DROP TABLE IF EXISTS comment_report CASCADE;
DROP TABLE IF EXISTS post_report CASCADE;
DROP TABLE IF EXISTS user_report CASCADE;
DROP TABLE IF EXISTS post_notification CASCADE;
DROP TABLE IF EXISTS comment_notification CASCADE;
DROP TABLE IF EXISTS vote_notification CASCADE;
DROP TABLE IF EXISTS follow_notification CASCADE;
DROP TABLE IF EXISTS user_favorites CASCADE;
DROP TABLE IF EXISTS comment_votes CASCADE;
DROP TABLE IF EXISTS post_votes CASCADE;
DROP TABLE IF EXISTS replies CASCADE;
DROP TABLE IF EXISTS comments CASCADE;
DROP TABLE IF EXISTS post_categories CASCADE;
DROP TABLE IF EXISTS posts CASCADE;
DROP TABLE IF EXISTS user_category CASCADE;
DROP TABLE IF EXISTS categories CASCADE;
DROP TABLE IF EXISTS follows CASCADE;
DROP TABLE IF EXISTS system_managers CASCADE;
DROP TABLE IF EXISTS users CASCADE;

DROP INDEX IF EXISTS index_posts_user_id;
DROP INDEX IF EXISTS index_comments_post_id;
DROP INDEX IF EXISTS index_posts_created_time;

DROP TRIGGER IF EXISTS posts_search_update ON posts CASCADE;
DROP FUNCTION IF EXISTS posts_search_update CASCADE;
DROP INDEX IF EXISTS search_idx;

DROP TRIGGER IF EXISTS prevent_post_deletion ON posts CASCADE;
DROP FUNCTION IF EXISTS prevent_post_deletion CASCADE;
DROP TRIGGER IF EXISTS prevent_comment_deletion ON comments CASCADE;
DROP FUNCTION IF EXISTS prevent_comment_deletion CASCADE;
DROP TRIGGER IF EXISTS trigger_follow_notification ON follows CASCADE;
DROP FUNCTION IF EXISTS create_follow_notification CASCADE;
DROP TRIGGER IF EXISTS trigger_vote_notification_post ON post_votes CASCADE;
DROP FUNCTION IF EXISTS create_vote_notification_post CASCADE;
DROP TRIGGER IF EXISTS trigger_vote_notification_comment ON comment_votes CASCADE;
DROP FUNCTION IF EXISTS create_vote_notification_comment CASCADE;
DROP TRIGGER IF EXISTS trigger_comment_notification ON comments CASCADE;
DROP FUNCTION IF EXISTS create_comment_notification CASCADE;
DROP TRIGGER IF EXISTS trigger_reply_notification ON replies CASCADE;
DROP FUNCTION IF EXISTS create_reply_notification CASCADE;
DROP TRIGGER IF EXISTS trigger_post_notification ON posts CASCADE;
DROP FUNCTION IF EXISTS create_post_notification CASCADE;
DROP TRIGGER IF EXISTS update_reputation_post_vote ON post_votes CASCADE;
DROP TRIGGER IF EXISTS update_reputation_comment_vote ON comment_votes CASCADE;
DROP FUNCTION IF EXISTS update_user_reputation CASCADE;
DROP TRIGGER IF EXISTS check_comment_date_trigger ON comments CASCADE;
DROP FUNCTION IF EXISTS check_comment_date CASCADE;
DROP TRIGGER IF EXISTS check_reply_date_trigger ON comments CASCADE;
DROP FUNCTION IF EXISTS check_reply_date CASCADE;
DROP TRIGGER IF EXISTS no_self_vote_post_trigger ON post_votes CASCADE;
DROP FUNCTION IF EXISTS no_self_vote_post CASCADE;
DROP TRIGGER IF EXISTS no_self_vote_comment_trigger ON comment_votes CASCADE;
DROP FUNCTION IF EXISTS no_self_vote_comment CASCADE;
DROP TRIGGER IF EXISTS no_self_report_post_trigger ON post_report CASCADE;
DROP FUNCTION IF EXISTS no_self_report_post CASCADE;
DROP TRIGGER IF EXISTS no_self_report_comment_trigger ON comment_report CASCADE;
DROP FUNCTION IF EXISTS no_self_report_comment CASCADE;

-- Users table
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    reputation INT DEFAULT 0,
    created_time TIMESTAMP DEFAULT NOW()
);

-- System Managers table
CREATE TABLE system_managers (
    sm_id INT PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE
);

-- Follows table (for following users)
CREATE TABLE follows (
    follower_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    followed_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    PRIMARY KEY (follower_id, followed_id),
    CONSTRAINT no_self_follow CHECK (follower_id <> followed_id) -- BR07
);

-- Categories table
CREATE TABLE categories (
    category_id SERIAL PRIMARY KEY,
    name VARCHAR(50) UNIQUE NOT NULL
);

-- User follows categories
CREATE TABLE user_category (
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    category_id INT REFERENCES categories(category_id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, category_id)
);

-- Posts table
CREATE TABLE posts (
    post_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE SET NULL,
    title VARCHAR(255) NOT NULL,
    body TEXT NOT NULL,
    created_time TIMESTAMP DEFAULT NOW(),
    updated_time TIMESTAMP,
    CONSTRAINT check_edition_date CHECK (updated_time IS NULL OR updated_time > created_time) -- BR12
);

-- Post categories
CREATE TABLE post_categories (
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    category_id INT REFERENCES categories(category_id) ON DELETE CASCADE,
    PRIMARY KEY (post_id, category_id)
);

-- Comments table
CREATE TABLE comments (
    comment_id SERIAL PRIMARY KEY,
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    user_id INT REFERENCES users(user_id) ON DELETE SET NULL,
    body TEXT NOT NULL,
    created_time TIMESTAMP DEFAULT NOW(),
    updated_time TIMESTAMP,
    CONSTRAINT check_edition_date CHECK (updated_time IS NULL OR updated_time > created_time) -- BR12
);

-- Comment replies table
CREATE TABLE replies (
    parent_comment_id INT REFERENCES comments(comment_id) ON DELETE CASCADE,
    comment_id INT REFERENCES comments(comment_id) ON DELETE CASCADE,
    PRIMARY KEY (parent_comment_id, comment_id),
    CONSTRAINT check_parent_comment CHECK (parent_comment_id <> comment_id)
);

-- votes table for voting on posts 
CREATE TABLE post_votes (
    vote_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE SET NULL,
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    is_like BOOLEAN NOT NULL,
    time TIMESTAMP DEFAULT NOW(),
    CONSTRAINT unique_vote_per_post UNIQUE (user_id, post_id) -- BR14
);

-- votes table for voting on comments
CREATE TABLE comment_votes (
    vote_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE SET NULL,
    comment_id INT REFERENCES comments(comment_id) ON DELETE CASCADE,
    is_like BOOLEAN NOT NULL,
    time TIMESTAMP DEFAULT NOW(),
    CONSTRAINT unique_vote_per_comment UNIQUE (user_id, comment_id) -- BR14
);

-- User favorites table
CREATE TABLE user_favorites (
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    PRIMARY KEY (user_id, post_id)
);

-- Notifications tables
CREATE TABLE follow_notification(
    notification_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    follower_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    viewed BOOLEAN DEFAULT FALSE,
    time TIMESTAMP DEFAULT NOW()
);

CREATE TABLE vote_notification (
    notification_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    comment_id INT REFERENCES comments(comment_id) ON DELETE CASCADE,
    viewed BOOLEAN DEFAULT FALSE,
    time TIMESTAMP DEFAULT NOW()
);

CREATE TABLE comment_notification (
    notification_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    parent_comment_id INT REFERENCES comments(comment_id) ON DELETE CASCADE,
    comment_id INT REFERENCES comments(comment_id) ON DELETE CASCADE,
    viewed BOOLEAN DEFAULT FALSE,
    time TIMESTAMP DEFAULT NOW()
);

CREATE TABLE post_notification (
    notification_id SERIAL PRIMARY KEY,
    user_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    author_id INT REFERENCES users(user_id) ON DELETE SET NULL,
    post_id INT REFERENCES posts(post_id) ON DELETE CASCADE,
    viewed BOOLEAN DEFAULT FALSE,
    time TIMESTAMP DEFAULT NOW()
);

-- Reports tables
CREATE TABLE user_report (
    report_id SERIAL PRIMARY KEY,
    reporter_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    reported_id INT REFERENCES users(user_id) ON DELETE SET NULL,
    reason TEXT NOT NULL,
    time TIMESTAMP DEFAULT NOW(),
    CONSTRAINT no_self_report_user CHECK (reporter_id <> reported_id)
);

CREATE TABLE post_report (
    report_id SERIAL PRIMARY KEY,
    reporter_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    post_id INT REFERENCES posts(post_id) ON DELETE SET NULL,
    reason TEXT NOT NULL,
    time TIMESTAMP DEFAULT NOW()
);

CREATE TABLE comment_report (
    report_id SERIAL PRIMARY KEY,
    reporter_id INT REFERENCES users(user_id) ON DELETE CASCADE,
    comment_id INT REFERENCES comments(comment_id) ON DELETE SET NULL,
    reason TEXT NOT NULL,
    time TIMESTAMP DEFAULT NOW()
);

-- Blocked Users table with reason and reference to report leading to block
CREATE TABLE blocked_users (
    blocked_id INT PRIMARY KEY REFERENCES users(user_id) ON DELETE CASCADE,
    blocked_at TIMESTAMP DEFAULT NOW(),
    reason TEXT,
    report_id INT REFERENCES user_report(report_id) ON DELETE SET NULL
);


-- Indexes

CREATE INDEX index_posts_user_id ON posts USING hash(user_id);

CREATE INDEX index_comments_post_id ON comments USING hash(post_id);

CREATE INDEX index_posts_created_time ON posts USING btree(created_time);
CLUSTER posts USING index_posts_created_time;

-- Full-text Search Indexes

ALTER TABLE posts
ADD COLUMN tsvectors TSVECTOR;

CREATE FUNCTION posts_search_update()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
    IF TG_OP = 'INSERT' THEN
            NEW.tsvectors = (
            setweight(to_tsvector('english', NEW.title), 'A') ||
            setweight(to_tsvector('english', NEW.body), 'B')
            );
    END IF;
    IF TG_OP = 'UPDATE' THEN
            IF (NEW.title <> OLD.title OR NEW.body <> OLD.body) THEN
            NEW.tsvectors = (
                setweight(to_tsvector('english', NEW.title), 'A') ||
                setweight(to_tsvector('english', NEW.body), 'B')
            );
            END IF;
    END IF;
    RETURN NEW;
    END 
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER posts_search_update
BEFORE INSERT OR UPDATE ON posts
FOR EACH ROW
EXECUTE PROCEDURE posts_search_update();

CREATE INDEX search_idx ON posts USING GIN (tsvectors);


-- Triggers

-- BR02: A post or comment cannot be deleted by its author if it has votes or comments.
    -- Posts
CREATE FUNCTION prevent_post_deletion()
RETURNS TRIGGER AS
$BODY$
    BEGIN
        IF (SELECT COUNT(*) FROM comments WHERE post_id = OLD.post_id) > 0 OR
        (SELECT COUNT(*) FROM post_votes WHERE post_id = OLD.post_id) > 0 
        THEN
        RAISE EXCEPTION 'Cannot delete content with existing votes or comments.';
        END IF;
        RETURN OLD;
    END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_post_deletion
BEFORE DELETE ON posts
FOR EACH ROW 
EXECUTE PROCEDURE prevent_post_deletion();

    -- Comments
CREATE FUNCTION prevent_comment_deletion()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF (SELECT COUNT(*) FROM replies WHERE parent_comment_id = OLD.comment_id) > 0 OR
        (SELECT COUNT(*) FROM comment_votes WHERE comment_id = OLD.comment_id) > 0 
        THEN
        RAISE EXCEPTION 'Cannot delete content with existing votes or comments.';
        END IF;
        RETURN OLD;
    END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER prevent_comment_deletion
BEFORE DELETE ON comments
FOR EACH ROW 
EXECUTE PROCEDURE prevent_comment_deletion();

-- Notification Triggers
    -- Follow Notification Trigger
CREATE FUNCTION create_follow_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO follow_notification (user_id, follower_id, time)
        VALUES (NEW.followed_id, NEW.follower_id, NOW());
        RETURN NEW;
    END;
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER trigger_follow_notification
AFTER INSERT ON follows
FOR EACH ROW
EXECUTE PROCEDURE create_follow_notification();

    
    -- Post Vote Notification Trigger
CREATE FUNCTION create_vote_notification_post()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO vote_notification (user_id, post_id, time)
        VALUES ((SELECT user_id FROM posts WHERE post_id = NEW.post_id), NEW.post_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_vote_notification_post
AFTER INSERT ON post_votes
FOR EACH ROW
EXECUTE PROCEDURE create_vote_notification_post();


    -- Comment Vote Notification Trigger
CREATE FUNCTION create_vote_notification_comment()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO vote_notification (user_id, comment_id, time)
        VALUES ((SELECT user_id FROM comments WHERE comment_id = NEW.comment_id), NEW.comment_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_vote_notification_comment
AFTER INSERT ON comment_votes
FOR EACH ROW
EXECUTE PROCEDURE create_vote_notification_comment();


    -- Comment Notification Trigger
CREATE FUNCTION create_comment_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO comment_notification (user_id, post_id, comment_id, time)
        VALUES ((SELECT user_id FROM posts WHERE post_id = NEW.post_id), NEW.post_id, NEW.comment_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_comment_notification
AFTER INSERT ON comments
FOR EACH ROW
EXECUTE PROCEDURE create_comment_notification();


    -- Reply Notification Trigger
CREATE FUNCTION create_reply_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO comment_notification (user_id, post_id, parent_comment_id, comment_id, time)
        VALUES ((SELECT user_id FROM comments WHERE comment_id = NEW.parent_comment_id), (SELECT post_id FROM comments WHERE comment_id = NEW.comment_id), NEW.parent_comment_id, NEW.comment_id, NOW());
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_reply_notification
AFTER INSERT ON replies
FOR EACH ROW
EXECUTE PROCEDURE create_reply_notification();
            

    -- Post Notification Trigger (for followed users posting new content)
CREATE FUNCTION create_post_notification()
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        INSERT INTO post_notification (user_id, author_id, post_id, time)
        SELECT follower_id, NEW.user_id, NEW.post_id, NOW()
        FROM follows
        WHERE followed_id = NEW.user_id;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER trigger_post_notification
AFTER INSERT ON posts
FOR EACH ROW
EXECUTE PROCEDURE create_post_notification();

-- Reputation Triggers
CREATE FUNCTION update_user_reputation() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF TG_TABLE_NAME = 'post_votes' THEN
            IF NEW.is_like THEN
                UPDATE users
                SET reputation = reputation + 1
                WHERE user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id);
            ELSE
                UPDATE users
                SET reputation = reputation - 1
                WHERE user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id);
            END IF;
        ELSIF TG_TABLE_NAME = 'comment_votes' THEN
            IF NEW.is_like THEN
                UPDATE users
                SET reputation = reputation + 1
                WHERE user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id);
            ELSE
                UPDATE users
                SET reputation = reputation - 1
                WHERE user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id);
            END IF;
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

-- Trigger for post votes
CREATE TRIGGER update_reputation_post_vote
AFTER INSERT ON post_votes
FOR EACH ROW
EXECUTE PROCEDURE update_user_reputation();

-- Trigger for comment votes
CREATE TRIGGER update_reputation_comment_vote
AFTER INSERT ON comment_votes
FOR EACH ROW
EXECUTE PROCEDURE update_user_reputation();

-- BR05: Every comment date must be after the article date.
CREATE FUNCTION check_comment_date() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.created_time < (SELECT created_time FROM posts WHERE post_id = NEW.post_id) THEN
            RAISE EXCEPTION 'Comment date must be after the article date';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_comment_date_trigger
BEFORE INSERT OR UPDATE ON comments
FOR EACH ROW EXECUTE PROCEDURE check_comment_date();


-- BR05: Every reply date must be after the parent comment date.
CREATE FUNCTION check_reply_date() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF (SELECT created_time FROM comments WHERE comment_id = NEW.comment_id) < (SELECT created_time FROM comments WHERE comment_id = NEW.parent_comment_id) THEN
            RAISE EXCEPTION 'Reply date must be after the parent comment date';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER check_reply_date_trigger
BEFORE INSERT OR UPDATE ON replies
FOR EACH ROW EXECUTE PROCEDURE check_reply_date();


-- BR04: A user is unable to vote on their own article or comment.
    -- Posts
CREATE FUNCTION no_self_vote_post() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.user_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id) THEN
            RAISE EXCEPTION 'User cannot vote on their own post';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_vote_post_trigger
BEFORE INSERT OR UPDATE ON post_votes
FOR EACH ROW EXECUTE PROCEDURE no_self_vote_post();

    -- Comments
CREATE FUNCTION no_self_vote_comment() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.user_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id) THEN
            RAISE EXCEPTION 'User cannot vote on their own comment';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_vote_comment_trigger
BEFORE INSERT OR UPDATE ON comment_votes
FOR EACH ROW EXECUTE PROCEDURE no_self_vote_comment();


-- BR06: A user is unable to report themselves or their own content.
    -- Posts
CREATE FUNCTION no_self_report_post() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.reporter_id = (SELECT user_id FROM posts WHERE post_id = NEW.post_id) THEN
            RAISE EXCEPTION 'User cannot report their own post';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_report_post_trigger
BEFORE INSERT OR UPDATE ON post_report
FOR EACH ROW EXECUTE PROCEDURE no_self_report_post();

    -- Comments
CREATE FUNCTION no_self_report_comment() 
RETURNS TRIGGER AS 
$BODY$
    BEGIN
        IF NEW.reporter_id = (SELECT user_id FROM comments WHERE comment_id = NEW.comment_id) THEN
            RAISE EXCEPTION 'User cannot report their own comment';
        END IF;
        RETURN NEW;
    END;
$BODY$ 
LANGUAGE plpgsql;

CREATE TRIGGER no_self_report_comment_trigger
BEFORE INSERT OR UPDATE ON comment_report
FOR EACH ROW EXECUTE PROCEDURE no_self_report_comment();

-- DROP DATABASE IF EXISTS newsnet_db;
```

> The complete database transactions script can also be found in the repository at: [here](../../sql/transactions.sql).
```sql
-- Transactions

    -- Create Post
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO posts (user_id, title, body, created_time)
VALUES ($user_id, $title, $body, NOW());

INSERT INTO post_categories (post_id, category_id)
VALUES (currval('posts_post_id_seq'), $category_id);

END TRANSACTION;

    -- Get User Follow Notifications
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM follow_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;

    -- Get User Vote Notifications
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM vote_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;

    -- Get User Comment Notifications
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM comment_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;

    -- Get User Post Notifications
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT * FROM post_notification
WHERE user_id = $user_id
ORDER BY created_time DESC;

END TRANSACTION;

    -- Get Post Comments
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT *
FROM comments 
WHERE post_id = $post_id 
ORDER BY created_time ASC;

END TRANSACTION;

    -- Create Reply
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO comments (post_id, user_id, body, created_time)
VALUES ($post_id, $user_id, $body, NOW());

INSERT INTO replies (parent_comment_id, comment_id)
VALUES ($parent_comment_id, currval('comments_comment_id_seq'));

END TRANSACTION;

    -- Get Comment Replies
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

SELECT *
FROM replies 
WHERE parent_comment_id = $parent_comment_id 
ORDER BY created_time ASC;

END TRANSACTION;

    -- Create Vote On Post
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

INSERT INTO post_votes (user_id, post_id, is_like, time)
VALUES ($user_id, $post_id, $is_like, NOW())
ON CONFLICT (user_id, post_id)
DO UPDATE SET is_like = EXCLUDED.is_like, time = NOW();

END TRANSACTION;

    -- Mark Follow Notification As Viewed
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE follow_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;

    -- Mark Vote Notification As Viewed
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE vote_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;

    -- Mark Comment Notification As Viewed
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE comment_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;

    -- Mark Post Notification As Viewed
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

UPDATE post_notification
SET viewed = TRUE
WHERE notification_id = $notification_id AND user_id = $user_id;

END TRANSACTION;

    -- Delete User
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL SERIALIZABLE READ ONLY;

DELETE FROM users WHERE user_id = $user_id;

END TRANSACTION;
```

### A.2. Database population

> The complete database population script can also be found in the repository at: [here](../../sql/populate.sql).

```sql
INSERT INTO users (username, email, password, reputation, created_time) VALUES 
    ('johndoe', 'johndoe@example.com', 'password123', 10, NOW()),
    ('janedoe', 'janedoe@example.com', 'password456', 20, NOW()),
    ('alice', 'alice@example.com', 'password789', 5, NOW());

INSERT INTO system_managers (sm_id) VALUES (1);

INSERT INTO categories (name) VALUES 
    ('Technology'),
    ('Science'),
    ('Health'),
    ('Entertainment');

INSERT INTO user_category (user_id, category_id) VALUES 
    (1, 1),
    (2, 2),
    (3, 3);

INSERT INTO posts (user_id, title, body, created_time) VALUES 
    (1, 'Latest in AI Technology', 'This article explores the latest advancements in AI...', NOW()),
    (2, 'Breakthroughs in Quantum Computing', 'Quantum computing is advancing at a rapid pace...', NOW()),
    (3, 'Health Benefits of a Balanced Diet', 'A balanced diet is crucial for maintaining health...', NOW());

INSERT INTO post_categories (post_id, category_id) VALUES 
    (1, 1),
    (2, 2),
    (3, 3);

INSERT INTO comments (post_id, user_id, body, created_time) VALUES 
    (1, 2, 'Great article on AI advancements!', NOW()),
    (2, 3, 'Quantum computing has so much potential!', NOW()),
    (3, 1, 'Very informative, thanks!', NOW());

INSERT INTO replies (parent_comment_id, comment_id) VALUES 
    (1, 2),
    (2, 3);
    
INSERT INTO post_votes (user_id, post_id, is_like, time) VALUES 
    (2, 1, TRUE, NOW()),
    (3, 2, FALSE, NOW());

INSERT INTO comment_votes (user_id, comment_id, is_like, time) VALUES 
    (1, 1, TRUE, NOW()),
    (2, 2, TRUE, NOW());

INSERT INTO user_favorites (user_id, post_id) VALUES 
    (1, 1),
    (2, 3);

INSERT INTO user_report (reporter_id, reported_id, reason, time) VALUES 
    (1, 2, 'Inappropriate behavior', NOW()),
    (3, 1, 'Spam content', NOW());

INSERT INTO post_report (reporter_id, post_id, reason, time) VALUES 
    (2, 1, 'Inaccurate information', NOW());

INSERT INTO comment_report (reporter_id, comment_id, reason, time) VALUES 
    (1, 2, 'Offensive comment', NOW());

INSERT INTO blocked_users (blocked_id, blocked_at, reason, report_id) VALUES 
    (2, NOW(), 'Repeated violations', 1);
```

---

## Revision history

Changes made to the first submission:
1. Fixed population script

---

GROUP2484, 07/10/2024

* Carlota Leite
* Alexandre Santos (Editor)
* Eduarda Araújo
* João Couto