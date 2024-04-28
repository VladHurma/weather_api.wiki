Weather API - service, that provides only nessessary data about current weather in described location, without useless for moust of users information.

That was made for simplifying usage and easy-to-integrate response format.
All the information provided from that service was offered by OpenWeatherMap.

### Usage:
To get information from the API you should send your request to:
http://localhost:3000/weather_api/weather

API works on simple _get_ requests with following query parameters:
| Parameter | Reqired | Possible values | Request example | Description |
| :---: | :---: | :---: | --- | --- |
| location | Yes | any string | http://localhost:3000/weather_api/weather?location=Tokyo | Place where the weather user interested in. |
| scale | Optional | celsius, fahrenheit, kelvin | http://localhost:3000/weather_api/weather?location=Minsk&scale=fahrenheit | Allows to choose temperature scale you prefear to get from API |

### Response format:
Response from API is a JSON formatted data:
```json
{
  "location" : "Minsk City, BY",
  "general_weather" : "Clouds: scattered clouds",
  "temperature" : "291.07 °K",
  "temperature_feels_like" : "290.33 °K",
  "humidity" : "54%",
  "wind_speed" : "3.41 M/S"
}
```
| Key | Value format | Description | Extra |
| --- | --- | --- | --- |
| location | `{Name of the place}, {country code}` | Simple format place name | - |
| general_weather | `{Basic clouds information}: {additional information}` | Basic information about whats going on in the sky, extended with cloudy grades if needed | - | 
| temperature | `{Temperature with two digits after the decimal point} {scale name}` | Location temperature | Possible scale symbols: °C, °F, °K |
| temperature_feels_like | `{Temperature with two digits after the decimal point} {scale name}` | How that temperature actualy feels | Possible scale symbols: °C, °F, °K |
| humidity | `{humidity}%` | Current humidity at the location | - |
| wind_speed | `{Wind speed} M/S` | Current wind speed in meters per second | - |