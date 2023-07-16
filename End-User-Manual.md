# End User Manual
`Version Number: V0.8.1`
>This page is meant to provide an end-user manual for the Wayfinder application, encapsulated within one page. This page will contain an introduction to Wayfinder, instructions on how to use Wayfinder, and a concluding statement about the Wayfinder application.

***
<p align="center">
<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/c80c392a-d6f0-451b-801f-4952620968ab>
</p>

## Introduction

Wayfinder is an app that assists citizens in locating the services they require while also providing accurate information about provincial service locations. Wayfinder, as opposed to relying on third-party solutions such as "Google Maps," directs users to public-facing government offices, ensuring a more reliable and relevant search experience.

Wayfinder displays the user's current location on an interactive map and dynamically displays requested offices by service type, such as "Service BC" or "Hospital." Users can also search for locations based on the service they require, such as "Driver Licensing."

As a Progressive Web Application (PWA), Wayfinder combines the functionality of a regular webpage with that of a native app. It can be installed on devices, allowing offline access and continuous user functionality. Wayfinder takes advantage of this offline accessibility by including a set of map data stored on the device, ensuring access even in remote areas.

Wayfinder features a user-friendly interface that is easy to navigate, ensuring a seamless and efficient experience for users. As an application developed for the BC Government, Wayfinder offers distinct advantages over competitors by providing accurate and up-to-date information and serving as a reliable source of truth.

***
## How To Use Wayfinder 

1. In your web browser, navigate to the [Wayfinder homepage.](https://wayfinder.apps.silver.devops.gov.bc.ca/) 

2. Review and consent to the `Terms and Conditions` page seen in Figure 1.

>The user may later opt out of analytics and location tracking if they wish. Opting out of location tracking will not affect the app's functionality.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/044ce52a-10a2-4691-b01f-175b591b75c2 width=220px>

*[Figure 1: Terms and Conditions]*

<br>

Congratulations! By accepting the Terms and Conditions, you now have full access to all functionality of the Wayfinder app. We hope that our app proves to be a valuable tool in helping you find the offices and services you need.

<br>

## Features

### Find an Office

The Wayfinder application allows users to search for provincial service locations of various types, including ServiceBC, ICBC, Hospitals, Provincial Courts, and BC Housing. The app displays the specified service group on a map along with your current location. Additionally, it provides the distance from your location to each service location, listed in ascending order.

Here is how to get started with finding the office you need.

1. Select `Find an Office` from the main menu.

2. Select the type of service you need from the menu in Figure 2.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/066d0dac-3152-46fa-b3c3-db97041fcd1e width=220px>

*[Figure 2: Provincial Service Menu]*

<br>

A new view should load, displaying a map with your current location and all offices of your selected type. An example is provided in Figure 3.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/2de6cbcc-2d19-4cab-baed-3513b403d546 width=220px>

*[Figure 3: Provincial Service Office Map]*

<br>

> *Tip:* If you're having difficulty finding the location you need, you can filter your results by using the search bar. An example is provided in Figure 4.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/4c12e364-9910-4bd2-bc35-c0b802c22a7a width=220px>

*[Figure 4: Provincial Service Office Map, with filter applied]*

<br>


***

### Find a Service
The Wayfinder application allows you to search for a specific service offered by the government. Whether it's angling guide exams or pesticide license applications, the application will display your location on the map along with markers for each location offering a service on your list. Here is how to get started with using the feature:

1. Select the `Find a Service` menu button.
    * This should take you to a view showing your current location and a list of all services available, as shown in Figure 5.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/190d6442-8ae2-4eb9-82a3-61f7fc2263fd width=220px>

*[Figure 5: Provincial Service Map]*

<br>

3. Use the search bar to enter the service you are looking for.          

> The list and map will filter with your search, allowing for partial queries as shown in Figure 6.

<br>

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/470a604a-93b4-4d23-a688-ea892f86fce4 width=220px>

*[Figure 6: Provincial Service Map, with search filter applied]*

***

### Report an Event
With the Wayfinder application, you can submit reports to the BC Government about witnessed events, utilizing your geolocation to assist in their response and record-keeping. Follow these steps to submit a report:

>**Important Note**: In case of an emergency, dial 911. The Wayfinder application does not replace Emergency Services.

1. Select `Report an Event` from the main menu.

2. Choose the event type from the `Event Type` dropdown menu.

3. Provide all necessary event details in the `Event Details` text area. 

    * *Optional:* If you wish to be contacted, enter your phone number in the `Phone Number` field.

<br>

4. Press the `Submit` button to send your completed report to the server.

> The Submission status will be displayed above the submit button, along with your reference number. An example is shown in Figure 7.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/ef4ddca3-8cfd-4b12-979d-17df2e5b9747 width=270px>

*[Figure 7. Report Submission Success]*

Congratulations! You have submitted your first report using the Wayfinder application! That data will be stored and evaluated promptly.

***

### Report History

Once you have submitted your first report, you can access the history of your past report submissions. Follow these steps to view your report history. 

>If you are already in the `Report an Event` section, proceed to step 2.

1. Select `Report an Event` from the main menu.

2. Select the `History` button located at the top of the page.

3. Select a row in the table displayed in Figure 8

> **Tip:** To send a follow-up email, you can select the ticket number to open your default mailing application.

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/d2e5bda9-39b9-42b0-b520-83ae571bdb50 width=220px>

*[Figure 8. Report History View]*


>Each table row represents your previous report submissions; values in the table may vary.


***

### Settings
As a Wayfinder app user, you are able to customize your experience through the settings menu. Accessing the `Settings` page is a simple process.

1. Open the home page of the application.

2. Select the gear icon located in the top-right corner. &nbsp; <img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/1a404dd0-ed29-4f3b-940b-b8e7d5299e28 alt="Gear Icon">

>This will take you to the `Settings` menu shown in Figure 9.

The Settings page contains a complete list of all the customization options available to you. A brief summary of each setting and its functionality is as follows:

| Setting | Description |
| -- | -- |
| Language | Drop-down menu allowing the user to specify the application language (English or French) |
| Location Range | Slider to set the maximum distance in kilometers (1 to 1000) |
| Offline Mode | Checkbox for forcing the application to act as if it were in offline mode, loading cached maps and services regardless of status. |
| Analytics | Checkbox for opting out of submitting analytic information (collected data is anonymous and helps refine service outreach). |
| About/Contact | Button leading to an "About/Contact" page with project information, team members, and contact options |
| License Agreement | Button leading to the Terms and Conditions page for reference |

The "Settings" view is shown below for visual reference:

<br>

<img src=https://github.com/bcgov/citz-imb-wayfinder/assets/62873746/030a39bb-3b6e-45c5-8b74-977e06f1788f width=220px>

*[Figure 9: Settings menu.]*

<br>

## Conclusion
In conclusion, the Wayfinder user manual has provided comprehensive guidance on utilizing the various functionality offered by the application. By following the instructions contained in this manual, you can now confidently navigate through the Wayfinder application to accomplish the following tasks

- Make event reports
- Find office locations
- Find service locations
- Customize your user experience

We hope our manual provided clear instructions and insight into using the Wayfinder application. If you have any further questions or need additional assistance, please contact the developers at [wayfinderdevelopers@gmail.com](mailto:wayfinderdevelopers@gmail.com).

The Wayfinder application serves as an open-source proof-of-concept, showcasing the provincial government's ability to provide a useful visualization of available services and their locations. It also highlights the 
The Wayfinder application serves as an effective open-source proof-of-concept, demonstrating that it is well within the capabilities of the provincial government to provide a useful visualization of what services are offered and where they are offered. It also demonstrates the ease with which event reporting may be integrated, and how analytics about user actions can better inform government responses. 

Should you have comments or concerns about the application, you can send the developer team an email at: wayfinderdevelopers@gmail.com

Should you wish to view our GitHub repository, you may do so [here](https://github.com/bcgov/citz-imb-wayfinder). 
