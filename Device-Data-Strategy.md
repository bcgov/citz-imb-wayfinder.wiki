# Device Data Strategy

## Wayfinder Application

### 1. Objectives and Goals

The primary objectives of the Wayfinder application are:

- Provide an efficient and user-friendly ServiceBC location and service finder experience for citizens.
- Collect and analyze data to improve the application's functionality and user experience.
- Ensure the privacy and security of user data by not capturing personally identifying information.
- Gather event reports from users for further analysis and improvement.

***

### 2. Data Collection and Storage

#### Modes: Locate Office, Find Service, Report Event

**Collected Data**

To support the objectives mentioned above, the Wayfinder application will collect the following data:

#### 1. Find an Office

This view will send analytic data in the form of:

- On/Offline status
- Distance between the searched location and the user’s current location
- Time the request was made, and the Date the request was made (will be sent as a single Date object, which contains both)
- Frequency of Requests from this device
- Frequency of Requests in total

#### 2. Find BC Services

This view will send analytic data in the form of:

- On/Offline status
- Distance between the searched location and the user’s current location
- Time the request was made, and the Date the request was made (will be sent as a single Date object, which contains both)
- Service Requested
- Frequency of Requests from this device
- Frequency of Requests in total

#### 3. Report Event

This view will send analytic data in the form of:

- On/Offline Status
- Current Location
- Event Type
- Event Details
- Contact Number
- Time the request was made, and the Date the request was made (will be sent as a single Date object, which contains both)

The data collected by the application will be securely stored on a government server, adhering to best practices for data storage and protection.


***

### 3. Data Governance and Privacy

To ensure data governance and privacy, the following measures will be implemented:

- Personally identifying information will not be captured or stored in the application, outside of one scenario: The user provides a phone number, should they wish to be contacted about the event they reported. That field is optional, meaning no private data submission is mandated.
- Compliance with relevant data protection and privacy regulations, such as the General Data Protection Regulation (GDPR) and applicable local laws.
- Regular data audits and reviews to ensure compliance and data integrity.
- Data will be standardized and validated as much as possible to ensure accuracy and avoid junk data (resulting in junk analytics).

***

### 4. Data Analysis and Utilization

The collected data will be analyzed and utilized for the following purposes:

- Provide the government with knowledge of what services citizens are searching for, to better inform future decisions.
- Identify under-served areas and provide better service outreach.
- Identify trends and patterns in user behavior to improve service outreach.
- Evaluate and prioritize feature enhancements based on user feedback and event reports.

Data analysis techniques, such as statistical analysis and machine learning algorithms, may be employed to derive insights and drive application improvements. Though the data is sourced from citizens, it does not contain any personal information. Note: The citizen may elect to submit their phone number along with the report they have filled out on the "Report An Event" page. This is optional.

***

### 5. Infrastructure and Resources

To support the data strategy, the following infrastructure and resources will be required:

- A secure server or cloud-based storage solution to store the collected data.
- Data analysis tools and technologies for processing and extracting insights from the collected data. (PowerBI)
- Adequate computing resources to handle data processing and analysis tasks.
- Skilled personnel responsible for managing and analyzing the data.

***

## 6. Data Security and Risk Management

To ensure data security and mitigate risks, the following measures will be implemented:

- Data is anonymized.
- Secure transmission of data from the application to the server using encryption protocols.
- Implementing access controls and authentication mechanisms to restrict unauthorized access.
- Regular security assessments and updates to address emerging threats and vulnerabilities.
- Disaster recovery and backup procedures to prevent data loss.

***

## 7. Integration with Existing Systems

The Wayfinder application's data strategy will integrate with the existing IT infrastructure and systems as follows:

- Ensure compatibility with the existing back-end systems responsible for retrieving ServiceBC location data.
- Consider existing data management and governance practices to maintain consistency and coherence.

***

## 8. Implementation Plan and Timelines

The Wayfinder application is currently able to accept user submitted reports. By July 27th, the Wayfinder application will also have analytic points referenced earlier in the document:

- Report by Mode               (For date/time range, and for online/offline status)
- Report by Device Type        (Are they using: Android, iOS, web?)
- Report by Service Type       (What kind of service was searched for?)
- Report by Location of use    (Distance to service office)
- Report by Frequency of use   (How often do they use the application?)
- Report by Event Type         (What kind of event was reported?)


***

## 9. Summary

Who is using the data?
- The Government of British Columbia.

What data is being utilized?
- User actions regarding search queries for BC services, mentioned above. Analytics regarding user location at time of search, distance from user to location, and frequency of search will be utilized to assist the Government of British Columbia.

Where is the data stored?
- The data is being stored on a protected government analytic endpoint.

Why is the data being gathered?
- To assist the Government Of British Columbia in informing future decisions regarding service outreach.

How is the data being gathered?
- User actions regarding queries or reports automatically log analytic points for submission to our analytic endpoint.
