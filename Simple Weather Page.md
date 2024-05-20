# Practice React Exercise:  Eric’s Weather front end
## Topics

## Exercise 
1. Use create-react-app to initialize a react front end
```Shell
PS C:\filepath\to\your\directory npx create-react-app exercise1
```
 
The react front end will load and display weather data from a file [StJohnsWeather.json](https://github.com/Parker-Wallace/CP4282/blob/main/Practice/practicereactexercise/src/StJohnsWeather.json)

Here is an example of loading the weather data from file:

```js
import localweather from './StJohnsWeather.json';
```
Here is an example of what the display may look like:![html page with days of the week as headers an dwether information as list elements](image.png)
 
I suggest using two react components to achieve this.  One would be called ‘WeatherList’ which will loop through each day of the week and render one additional component called ‘Weather’ which displays the weather for a single day.  Since this is a very simple example, there is no need to separate components into separate files.

Next you must add a button which displays the name of the current city.  When the button is pressed, the weather forecast will switch cities.  The file OttawaWeather.json contains the weather forecast for Ottawa.

Here is what the screen will look like when first loaded: 
![the same image as before with a button in the top left](image-1.png)

And here is what the screen will look like after the button is pressed one time:
![the same webpage with a similar structure however the infomration has changed to match the new location](image-2.png)
 
Pressing the button again will simply re-display the forecast for St John’s.


