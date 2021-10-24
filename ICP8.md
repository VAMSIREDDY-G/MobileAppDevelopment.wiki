**** ICP 8 ****

ICP Group:  8

Name :- Vamsi Gottugundala

Email:- vgymc@umsystem.edu


**** My Partner ****

Name:- Preethi Mondem

Email:- pmt4h@umsystem.edu

partner repository:- https://github.com/UMKC-APL-WebMobileProgramming/ICP8-PreethiMondem/tree/main/HelloWorldApp


**** My report, video and source code links ****

report link:- https://github.com/VAMSIREDDY-G/MobileAppDevelopment/wiki/ICP8

video link:- https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=91ffeecd-42e3-45a8-9657-adcb012e9d33

source link:- https://github.com/UMKC-APL-WebMobileProgramming/ICP8-VAMSIREDDY-G/tree/main/HelloWorldApp


In this ICP we have created a basic Login application and we used Java programming language to develop the application.

## Project structure
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/projStructure.PNG)


## AndroidManifest.xml file
This file contains App's activities, Services, Permissions requested by apps, minimum API required etc.,.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/manifest_code.PNG)

## activity_main GUI design
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_main_GUI.PNG)
Here we design GUI of the app by dragging the elements and dropping them in the location where we want to display and each element has unique id. When performing these tasks, simultaneously xml code will be automatically generated.

## activity_main.xml file
This file contains the GUI code.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_main_xml1.PNG)
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_main_xml2.PNG)
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_main_xml3.PNG)
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_main_xml4.PNG)
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_main_xml5.PNG)



## MainActivity.java file

* This file contains the java code to perform actions. Here we need to override the onCreate() by extending the AppCompatActivity class. We first created variables where we store the content by retrieving the GUI elements by its id using findViewById(). 

* By clicking the Login button we want to call the validate(). So we used setOnClickListener() on Login button. When the event triggers it calls the validate() by passing 2 variables name and password which are entered by user, user entered text can be retrieved by using getText() and this should be converted to string (using toString())while passing to the validate method.

* Inside the validate() we wrote the logic to check whether the username and password entered by the user matches with the given login details or not. If the user entered credentials matches then we want to redirect to the "HomeActivity.class". If not we will display a error message stating that "UserName or Password is invalid !!!". To redirect from 1 activity to another we create Intent object and we will provide in the constructure() to which activity we want to navigate to.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/mainactivitycode1.PNG)

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/mainactivitycode2.PNG)



## activity_home GUI

We have created Home screen, this page contains a image  and a logout button .
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/activity_home_GUI.PNG)

## activity_home.xml file
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/home_activity_xml1.PNG)
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/home_activity_xml2.PNG)
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/home_activity_xml3.PNG)

## HomeActivity.java file
Here we used setOnClickListener() on logout button. By clicking on it, the page wil be navigating to login page(MainActivity).
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/home_activity_java.PNG)

## OUTPUT:-
We have used Emulator to deploy the ouput.

Initial the application will display login page(MainActivity)

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/loginpageInitial.PNG)


Now we entered the correct login credentials.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/logindetails.PNG)


After clicking the login button it will navigate to Home Screen(HomeActivity). 
![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/homescreenPage.PNG)


When we click the logout button it will navigate to login screen(Mainactivity)

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/afterlogout.PNG)


Now we entered wrong credentials .

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/wrongdetails.PNG)


After clicking the Login button it will generate an error message since we entered wrong username.

![](https://github.com/VAMSIREDDY-G/MobileAppDevelopment/blob/main/ICP8DocImages/errormsg.PNG)
 















