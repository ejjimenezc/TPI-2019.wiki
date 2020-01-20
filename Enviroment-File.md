To run the code on a local enviroment using SQLite3, you must create a .env file in the root of the project and paste inside this content:

DATABASE_URL=sqlite:///db.sqlite3  
REACT_APP__API_URL=http://localhost:8000/

This way the application will take this settings, and its will be compatible with Heroku, and if you use another URL, this file is a easy way to change the URL which the application look up for data.