# ICP 10 using Android studio

## Objective :

In here we display the recent Earthquake information using a mobile application with the following requirements.
1. When ever the user clicks on one of the earthquake link they must be redirected to webpage of USGS which contains further information about the earthquake in the web browser.

* In here we have TODO instructions to be followed, where we have three TODO instructions in QueryUtils.javafile and two more TODO instructions in  EarthquakeActivity.javafile and AndroidManifest.xml.

##  Technologies used:

* Android Studio
* Github Desktop

## Procedure:

Created the URL GET Request. We created a URL from the requestURL string and made a get request to it.

![TODO 1](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/Screenshot%20(34).png)

We initially open the connection and store the data in stringBuilder and later is converted into string which is stored in jsonResponse.

![TODO 2](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/Screenshot%20(34).png)

The json string is parsed and the values of mag, time, place and URL are fetched.

![TODO 3](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/Screenshot%20(35).png) 

### EarthquakeActivity.java
API URL to fetch the request from USGS Create a new intent to view the earthquake API using ActionView

![TODO 4](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/Screenshot%20(36).png)

### Earthquake_list.xml

![TODO 5](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/Screenshot%20(37).png)

# OUTPUT :

In here we display the nearby earthquake affected places

![Output 1](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/output1.JPG)

When we click on one of the links we get the details regarding the earthquake in that particular area.

![Output 2](https://github.com/Bhargav-Davuluri/Mobile-ICPs/blob/master/ICP10/Documentation/output2.JPG)