# Initial Steps

1. install [mySQL](https://dev.mysql.com/downloads/file/?id=514518)

   if you need help follow this [tutorial](https://youtu.be/7S_tz1z_5bA?t=591) which explains how to install MySQL on your local machine for development.

2. clone the repo

3. run `npm i -g @nestjs/cli` to install NestJs

4. once you open the repo, navigate to backend folder by `cd backend`

5. run `npm install`, to install all dependencies

6. copy `cp .env.example .env` file in the root folder

7. change the values in `nano .env` file to suite your environment _( nano editor is used as example, you can use your preferred editor of choice )_

8. Finally run the backend server by `npm start`
   to view swagger enter `http://localhost:8080/api` in a web browser

.env.example:
```env
APP_Name=skillswipe
APP_VERSION=1.0
APP_SECRET=12
DB_HOST=127.0.0.1
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=root
DB_NAME=world
DB_TYPE=mysql
```

# Database Setup
a database backup will be shared soon. this is the current state of the database
![image](https://user-images.githubusercontent.com/87375351/212582766-ba08921a-cab4-4c45-84b1-9a2850dcb435.png)

