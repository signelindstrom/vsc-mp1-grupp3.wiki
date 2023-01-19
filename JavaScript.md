## API
Vi valde API:et OpenWeather (https://openweathermap.org/api). Där använde vi oss av "Current Weather Data", "5 Day / 3 Hour Forecast" och deras verktyg "Geocoder" för att göra våran väder-app. 

På våran startsida ville vi att webbläsaren skulle känner av användarens egna position. JS inbyggda _"navigator.geolocation.getCurrentPosition"_ hittar positionen av användarens enhet i våra funktioner **getLocation** och **showPosition**. Där får vi ut position i longitud och latitud, som vi därefter skickar vidare till funktionerna **getCityName**, **getWeather** och **getDailyForecast**. Om t.ex. användaren inte tillåter oss att hämta sin plats så skickas man istället till funktionen **displayError** som loggar ett error-meddelande. 

### getCityName
I denna funktion fetch:ar vi på API:ets "Geocoder", och använder oss av "Reverse Geocoding". Med den kan vi föra in long- och latitud koordinater och få ut platsens namn. Det skickas sen vidare till funktionen **locationData** som skriver ut informationen i en existerande div från vår Index.html-fil.

### getWeather
Återigen så fetch:ar vi, men den här gången från "Current Weather Data". I den url använder man sig också av long- och latitud koordinaterna. Den data vi får använder vi oss av för att få ut temperaturen just nu, luftfuktighet, soluppgång/solnedgång, vindhastighet och vad temperaturen känns som för användarens plats. Temperaturen får man ut i enheten Kelvin och för det har vi en separat funktion som gör en omvandling från Kelvin till Celsius, **kelvinToCelsius**, som återanvänds många gånger i koden. Soluppgång och solnedgångs informationen får vi ut i UTC-kod, så det skickar vi till en funktion, **UTCToDate**, som omvandlar det till en tidsstämpel. När vi fått informationen skriver vi ut den genom att använda _"querySelector"_ och hämta HTML-element med hjälp av deras _"Id"_.

### getDailyForecast
Till sist så skickar vi long- och latitud koordinaterna till en funktion där vi får en kommande väderprognos. Där använder vi oss av "5 Day / 3 Hour Forecast" för att få temperatur och väder-ikon kl 12:00 kommande fyra dagar. Dessutom får vi ut 3-timmars spann för resten av dagens väder. För att allt det ska funka så hämtar vi dagens datum med hjälp av _"getDate"_, _"getMonth"_ och _"getFullYear"_ som hämtar den lokala datan. När vi då ska hämta våran 4-dagars prognos så går den igenom all information vi får och skippar datan där den hittar dagens datum. Därefter körs det igenom igen och letar denna gång upp all information som innehåller tiden 12:00:00. Alltså får vi ut väder kl 12:00 dom fyra kommande dagarna (samt temperatur och ikoner). 
Sen vill vi få ut 3-timmars spannen för resten av dagen. Eftersom att API:et uppdateras med tiden så räcker det med att vi med hjälp av en for-loop får informationen från dom första fyra kommande 3-timmars spannen. Vi använder oss också av metoden _"split"_ för att kunna skriva ut bara den relevanta informationen.

### kelvinToCelsius
En funktion som tar emot en parameter i Kelvin och omvandlar den till Celsius.  

### UTCToDate
En funktion som tar emot en UTC-kod och omvandlar den till timmar och minuter i HH:MM-format.

### openNav
Ändrar width på .sideNav till 95vW.

### closeNav
Ändrar width på .sideNav till 0.

### displayError
console loggar följande meddelande: "Geolocation is not supported by this browser".

## Search
Search.js används endast på search.html- filen. I search.js finns en eventListener som lyssnar efter ett klick på search-knappen. När användaren klickar på knappen hämtas informationen om den staden användaren sökt på.

### getCity
Tar emot en parameter med användarens sökning, hämtar staden som matchar sökningen och kallar sedan på **getCityData()**. 

### getCityData
Denna funktionen tar emot informationen från **getCity()** och tar fram coordinaterna för staden. sedan anropas funktionen **getWeather()**.

### getWeather
Denna funktionen tar emot latitude, longitude och cityData. Sedan hämtar den informationen om staden som skickats med och kallar på **weatherData()**.

### weatherData
Denna funktionen skapar html-kod och lägger till css-klassen .info-container. Därefter fylls html-koden med informationen om staden som skickats med som parameter. 

### Övrigt
Övrig kod är likadan som i script.js
