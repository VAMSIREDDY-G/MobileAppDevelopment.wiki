**** ICP 8 ****

ICP Group:  8

Name :- Vamsi Gottugundala

Email:- vgymc@umsystem.edu


**** My Partner ****

Name:- Preethi Mondem

Email:- pmt4h@umsystem.edu

partner repository:- https://github.com/UMKC-APL-WebMobileProgramming/ICP10-PreethiMondem


**** My report, video and source code links ****

report link:- https://github.com/VAMSIREDDY-G/MobileAppDevelopment/wiki/ICP-10

video link:- https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=c3ef8f9a-546e-4efc-91da-adda005274d5

source link:- https://github.com/UMKC-APL-WebMobileProgramming/ICP10-VAMSIREDDY-G/tree/main/source/EarthquakeApp


* In this project we have created a simple application which displays list of earthquakes. We have used an API "earthquake.usgs.gov" to get the data of earthquake's. And we used RESTFUL Services, Adapter, Multi-Threading and Async Task.

### Project directory

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/dirimage.PNG)

### Manifest File

In this file we have written code to give permission for INTERNET access. 
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/manifestfile.PNG)

* I this project we have 3 Java classes those are Earthquake, EarthquakeAdapter and QueryUtils, we also have 1 activity which is EarthquakeActivity, inside this activity we have EarthquakeAsyncTask class.

* Earthquake class contains variables(Magnitude,Location,url,time) that we want to display and getter methods to get data.

* EarthquakeAdapter class contains formatting methods and and getView() which helps in converting data items into view items and it also controls the content displayed in the list as well as how to display it.

### earthquake_aactivity.xml

Here we have ListView with Id "list".
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/activityLayout.PNG)


### EarthquakeActivity

This activity gets executed as soon as we run the project.
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/earthquaheActi1.PNG)

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/earthquaheActi2.PNG)

Here first we store the API url in a string variable by specifying the constraints. Initially we have created a reference to the layout by using its ID,created an adaptar that takes empty list of earthquakes as input, we have set this adaptar to the reference variable of the layout. With the help of the listener we will find the item which was clicked and will get its url by using getUrl(). And we have created intent object to view the earthquake URI.

Before this to happen we first create instance to EarthquakeAsyncTask class and using this instance we will call the execute() by passing the API url.

In EarthquakeAsyncTask class we have 2 methods doInBackground and onPostExecute.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/async1.PNG)
doInBackground :- This will be used to get list of earthquake events from the provided API url by using QueryUtils.fetchEarthquakeData2().

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/async2.PNG)

onPostExecute:- Here we update the adapter with the new list of earthquakes.

### QueryUtils class

Here first we created a Empty array list which is used to store the list of earthquake events, created a url object to store the url which is in string format and we created a openconnection object and StringBuilder object. Using getInputStream() we get the data and store it in the BufferReader object and further we use readLine() parse through each item and then stored in the StringBuilder object and this object is further converted to String. And we parse this jsonResponse string  into json object to extract the values of "mag","place","time","url"for every earth quake and create corresponding Earthquake objects with them and add each earthquake object to the list(earthquakes) and return it.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/querycode-1.PNG)

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/querycode-2.PNG)

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/querycode-3.PNG)

### OUTPUT
we are retrieving 8 items and they are display as soon as the applications gets executed


![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/main1.PNG)



By clicking on the particular item it will navigate to the item URL


![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP-10-DocImages/out2.PNG)














