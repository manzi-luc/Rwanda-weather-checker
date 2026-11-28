# Rwanda Weather Checker

A web application that is used to show weather of eight Rwandan cities . It helps people check weather condition so rain or too much sun might not ruin their plans

Playing Around with APIs assignment.

Demo video: https://www.loom.com/share/dd089e17ec334c8a80a4d0d1481b7570
Live application:http://16.61.243.116/
GitHub repository: 
https://github.com/manzi-luc/Rwanda-weather-checker

## What the app does

The Rwanda Weather Checker displays current weather information for eight cities:

Kigali, Huye, Musanze, Rubavu, Muhanga, Nyanza, Kayonza, and Rwamagana.

Each city card displays:

- Temperature in Celsius
- Feels-like temperature
- Humidity
- Wind speed
- Weather description
- Rain in the last hour, when available

### App features

- **Search: Search for a city by typing part of its name.
- **Filter: All, warm (above 22), rainy , cool
- **Sort: city in alpahabetical order , hottest first , coolest first
- **Error handling: I implemented error handling in in flask by handling Api errors and connection problems.

### Why I chose this project

the reason that i made this . I thought about people who make plans and sometimes the weather ruins that plan so it is to avoid that

## API used

This application uses the **OpenWeatherMap Current Weather Data API**.

- API documentation: https://openweathermap.org/current
- OpenWeather website: https://openweathermap.org

The Flask server requests weather information from OpenWeatherMap. The API key is stored in a `.env` file on the server and is not sent to the browser.

## Technologies used

- Python 3
- Flask
- requests
- python-dotenv

## Running the project locally

### 1. Clone the repository

git clone https://github.com/manzi-luc/Rwanda-weather-checker
cd Rwanda-weather-checker

### 2. Create a virtual environment
python3 -m venv .venv

Activate it:

**Windows PowerShell**

powershell
venv\Scripts\Activate.ps1

 # Linux or Window 

source .venv/bin/activate

### 3. Install dependencies
pip install -r requirements.txt

### 4. Set up the API key
Add your own OpenWeatherMap API key:
env
OpenWeather_API_KEY=your_key_here

The real `.env` file is listed in `.gitignore` and should never be uploaded to GitHub.

### 5. Run the application

python app.py


## Deployment

The application is deployed on two web servers, Web01 and Web02. HAProxy on Lb01 acts as the load balancer and distributes incoming requests between the two web servers.

### Web01 and Web02

Both web servers run the same Rwanda Weather Checker application.

The application is run using Gunicorn and managed by systemd.

## Lb01 - HAProxy

HAProxy is used as the load balancer.

It receives incoming HTTP requests on port 80 and forwards them to Web01 or Web02.

### How the load balancer works
HAproxy is a load balancer that I installed in Lb01. Its job is to receive incoming requests from users and distribute them between my two web servers in web01 and web02. I configured it to use the round-robin algorithm which sends requests to the server in turns

## Challenges and what I learned

During development, I experienced several challenges:

- **Incorrect temperature units:** The API returned a temperature around 295 instead of Celsius. I learned that the API requires the correct `metric` units parameter.
- **API key error:** I received a 401 error while using a new API key. I learned that a new key may need time before it works.
- **Missing city name:** I received a 400 error when a city name was missing from the API request.

This README was prepared with assistance from an AI assistant and reviewed and edited by me. I am responsible for understanding and explaining my project and its implementation.


