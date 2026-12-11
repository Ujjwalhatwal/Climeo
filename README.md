# Climeo Weather Application

Climeo is a Spring Boot REST application that retrieves current weather information for a city through the Weatherstack API.

## Features

- Fetch current weather data by city name
- Return location, temperature, wind, humidity, pressure, visibility, air-quality, and other provider fields as JSON
- Handle missing city names and missing API configuration
- Accept requests from local frontend applications on port `5173`
- Run locally with Maven or in a Docker container

## Tech Stack

- Java 17
- Spring Boot 3.3.5
- Spring Web / Spring MVC
- Spring Data JPA
- H2 Database
- Weatherstack API
- Maven
- Docker

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Returns a welcome message |
| `GET` | `/about` | Returns the application description |
| `GET` | `/login` | Returns the login placeholder message |
| `GET` | `/weather/{city}` | Returns current weather data for a city |

### Weather Example

```powershell
Invoke-RestMethod "http://localhost:8080/weather/London"
```

Example response shape:

```json
{
  "request": {},
  "location": {
    "name": "London",
    "country": "United Kingdom"
  },
  "current": {
    "temperature": 12,
    "weatherDescriptions": ["Partly cloudy"],
    "humidity": 81,
    "windSpeed": 16
  }
}
```

The exact provider response can vary. Unknown JSON fields are ignored.

## Prerequisites

- Java 17 or newer
- Maven, or use the included Maven wrapper
- A Weatherstack API access key
- Docker, if running with containers

## Configuration

The application reads configuration from environment variables:

| Variable | Description | Default |
| --- | --- | --- |
| `api_key` | Weatherstack API access key | Required |
| `PORT` | HTTP server port | `8080` |

## Run Locally

### Windows PowerShell

```powershell
$env:api_key = "your-weatherstack-api-key"
.\mvnw.cmd spring-boot:run
```

### macOS or Linux

```bash
export api_key="your-weatherstack-api-key"
./mvnw spring-boot:run
```

The application is available at `http://localhost:8080` by default.

Without `api_key`, weather requests return HTTP `503 Service Unavailable`. Invalid city or provider requests are also returned as meaningful HTTP errors.

## Build and Test

Build the application:

```powershell
.\mvnw.cmd clean package
```

Run the tests:

```powershell
.\mvnw.cmd test
```

The generated JAR is written to `target/WeatherApplication-0.0.1-SNAPSHOT.jar`.

## Run with Docker

Build the image:

```bash
docker build -t climeo-weather .
```

Run the container:

```bash
docker run --rm -p 8080:8080 -e api_key="your-weatherstack-api-key" climeo-weather
```

Override the application port with:

```bash
docker run --rm -p 8080:8080 -e PORT=8080 -e api_key="your-weatherstack-api-key" climeo-weather
```

## Project Structure

```text
src/main/java/com/Ujjwal/simpleWebApp/
├── SimpleWebAppApplication.java
├── config/
│   └── WebConfig.java
├── controller/
│   ├── HomeController.java
│   ├── LoginController.java
│   └── WeatherController.java
├── model/
│   └── WeatherApiResponse.java
└── service/
    └── WeatherService.java
```
