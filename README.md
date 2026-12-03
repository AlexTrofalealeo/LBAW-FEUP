# LBAW (Laboratório de Bases de Dados e Aplicações Web) 2024/2025

> **NewsNet** is a web-based collaborative news management platform, developed by a group of students in the context of the **Database and Web Applications Laboratory (LBAW)** course in the **Bachelor in Informatics and Computing Engineering (LEIC)** at **FEUP (Faculdade de Engenharia da Universidade do Porto)**, academic year 2024/2025. It is designed for news lovers and aspiring journalists to have a place to create, share and engage in news.

**Final Grade:** 86% (17.2/20)

## Team - lbaw2484

* Alexandre Henrique Silva dos Santos
* Maria Carlota Gomes Ribeiro Matos Leite
* Maria Eduarda Pacheco Mendes Araújo
* João Pedro Cardoso do Couto

## Features

* User authentication, profile management and reputation system
* Create, edit, vote on and comment news posts and comments
* Personalized feeds based on followed users and categories
* Favorites, content/user reporting and system manager moderation (blocking, category management)
* Notifications for follows, votes, comments and posts

## Technologies

* **Backend:** PHP with the Laravel framework
* **Database:** PostgreSQL (SQL with triggers, transactions and indexes)
* **Frontend:** Blade templates with HTML, CSS and JavaScript
* **Deployment:** Docker containerized application

## Documentation

The full project documentation is available in the [wiki](docs/wiki/home.md):

* [ER: Requirements Specification](docs/wiki/ER.md) _(Grade: 92%)_
* [EBD: Database Specification](docs/wiki/ebd.md) _(Grade: 99%)_
* [EAP: Architecture Specification and Prototype](docs/wiki/eap.md) _(Grade: 97%)_
* [PA: Product and Presentation](docs/wiki/PA.md) _(Grade: 70%)_

## Prototype setup _(deprecated)_
```sh
# Pull latest image
docker pull gitlab.up.pt:5050/lbaw/lbaw2425/lbaw2484

# Remove container if already exists
docker rm lbaw2484

# Run container
docker run -d --name lbaw2484 -p 8001:80 gitlab.up.pt:5050/lbaw/lbaw2425/lbaw2484
```

### Admin credentials
* email: **admin@lbaw2484.com**
* password: **12345678**

### User credentials
* email: **cristiano_cr7_ronaldo@goat.pt**
* password: **12345678**
