# Gamers Social

A PHP and MySQL discussion platform where gamers can publish game-related topics and participate in comment discussions.

## Features

- User registration, login, and logout.
- Password hashing with bcrypt.
- Role-based access for regular users and administrators.
- Admin-controlled creation, editing, and deletion of discussion topics.
- Topic details including title, game name, description, and optional cover image.
- Comments with optional image attachments.
- JPEG, PNG, and GIF upload support with a 2 MB limit.
- Responsive interface with light/dark styling based on system preference.
- Database queries implemented with prepared statements.

## Technology stack

- PHP 7.4+
- MySQL / MariaDB
- HTML5
- CSS3
- JavaScript

## Project structure

```text
.
├── assets/
│   └── style.css
├── config/
│   └── db.php
├── includes/
│   ├── header.php
│   └── footer.php
├── images/
├── dashboard.php
├── delete_post.php
├── edit_post.php
├── index.php
├── login.php
├── logout.php
├── new_post.php
├── post.php
├── register.php
└── README.md
```

## Run locally

### Prerequisites

- PHP 7.4 or later
- MySQL or MariaDB
- Apache or another PHP-capable web server (XAMPP is suitable)

### Setup

1. Clone the repository:

```bash
git clone https://github.com/RabihMoustapha/NFA042.git
```

2. Create a MySQL database for the application.
3. Create the required tables for users, posts, and comments using the schema below.
4. Update the local database connection values in `config/db.php`.
5. Place the project in your web server document root and open it in your browser.

### Database schema

The application uses three main entities: users, posts, and comments. Posts belong to users; comments belong to both a post and a user. The foreign keys use cascading deletion as defined in the project schema.

> Use local development credentials only. Do not commit production database passwords.

## Usage

1. Register a user account and log in.
2. Regular users can browse topics and comment.
3. Administrator accounts can create, edit, and delete discussion topics.
4. Comments may include an image attachment.

## Project purpose

This project demonstrates PHP server-side development, relational database integration, role-based authorization, file uploads, and dynamic web page development.
