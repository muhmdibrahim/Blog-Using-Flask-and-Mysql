# Blog with Flask and MySQL

A small blog built with Flask and MySQL: user accounts, posts, comments, and an admin panel for moderation.

## Features

- Register and sign in with session-based authentication
- Create posts and comment on other users' posts
- Admin panel: delete users, posts and comments
- Server-rendered pages with Jinja templates and Bootstrap

## Tech stack

Python, Flask, MySQL (Flask-MySQLdb), Jinja2, HTML/CSS, Bootstrap

## Routes

| Route | Purpose |
| --- | --- |
| `/pythonlogin/login` | Sign in |
| `/pythonlogin/register` | Create an account |
| `/` | Home page |
| `/blog` | All posts |
| `/pythonlogin/create_post` | Write a post |
| `/pythonlogin/create_comment/<id>` | Comment on a post |
| `/pythonlogin/admin` | Admin panel |

## Running locally

1. Create a MySQL database and the `accounts` table (see `login_user.sql`).
2. Set your database connection details as environment variables:

   ```bash
   export MYSQL_HOST=localhost
   export MYSQL_USER=your_user
   export MYSQL_PASSWORD=your_password
   export MYSQL_DB=login_user
   ```

3. Install the dependencies and run:

   ```bash
   pip install flask flask-mysqldb
   python app.py
   ```

## Author

Muhammed Ibrahim - [LinkedIn](https://www.linkedin.com/in/hemaa-ai) - [Portfolio](https://muhammedibrahimportofolio.netlify.app/)
