## API
Vi valde API:et OpenWeather (https://openweathermap.org/api). Där använde vi oss av "Current Weather Data", "5 Day / 3 Hour Forecast" och deras verktyg "Geocoder" för att göra våran väder-app. 

På våran startsida ville vi att webbläsaren skulle känner av användarens egna position. JS inbyggda _"navigator.geolocation.getCurrentPosition"_ hittar positionen av användarens enhet i våra funktioner **getLocation** och **showPosition**. Där får vi ut position i longitud och latitud, som vi därefter skickar vidare till funktionerna **getCityName**, **getWeather** och **getDailyForecast**.

### getCityName
I denna funktion fetch:ar vi på API:ets "Geocoder", och använder oss av "Reverse Geocoding". Med den kan vi föra in long- och latitud koordinater och få ut platsens namn. Det skickas sen vidare till funktionen **locationData** som skriver ut informationen i en existerande div från vår Index.html-fil.

### getWeather
Återigen så fetch:ar vi, men den här gången från "Current Weather Data". I den url använder man sig också av long- och latitud koordinaterna. Den data vi får använder vi oss av för att få ut temperaturen just nu, luftfuktighet, soluppgång/solnedgång, vindhastighet och vad temperaturen känns som för användarens plats. Temperaturen får man ut i enheten Kelvin och för det har vi en separat funktion som gör en omvandling från Kelvin till Celsius, **kelvinToCelsius**, som återanvänds många gånger i koden. När vi fått informationen skriver vi ut den genom att använda _"querySelector"_ och hämta HTML-element med hjälp av deras _"Id"_.

### getDailyForecast
Till sist så skickar vi long- och latitud koordinaterna till en funktion där vi får en kommande väderprognos. jag ska fortsätta skriva :))))