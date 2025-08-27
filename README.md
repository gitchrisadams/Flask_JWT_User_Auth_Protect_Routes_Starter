# Flask JWT User Auth Protect Route Starter

This repo shows an example starter app that allows authentication with JWT tokens. The main root / route is protected unless a user is authenticated.

# Create a virtual env and source it (Windows instructions)

`python -m venv .venv`

`source .venv/Scripts/activate`

## Installing dependencies:

Try this first:
`pip install -r requirements.txt --upgrade`

If errors or issues with out of date libs install latest dependencies of main libs mentioned in the requirements individually with `pip install <packagename-here>`

## Running the app:

`python main.py`

or

`flask run`

# End points to test in Postman or other endpont tool :

http://localhost:5000/signup

{
"first_name": "Chris",
"last_name": "Adams",
"email": "chrismichaeladams@gmail.com",
"password": "myfancypassword"
}

http://localhost:5000/signin

{
"email": "chrismichaeladams@gmail.com",
"password": "myfancypassword"
}

http://localhost:5000

Add token from signin

Add to the "Headers" add an Athorization Key that starts with "Bearer" then space, then the token
