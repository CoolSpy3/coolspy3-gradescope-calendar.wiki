# How the Site Works
This site is a frontend for a [Python script](https://github.com/CoolSpy3/gradescope-calendar) I wrote to put my Gradescope Assignments onto my Google Calendar. This site simplifies the process of using the script by providing a web interface for linking your accounts and managing your settings. Additionally, some features of the site (such as the ability to update the due date of an assignment when it is changed on Gradescope) are not available in the standalone script.

## Hosting
Ultimately, the site is hosted on [Google Firebase](https://firebase.google.com/), which provides an extensive enough free tier that I can host this site without too many API costs. Ideally, I would host the site on my own server, but I don't have the money to do so, and Google will likely provide better maintenance than I could. However, in order to make sure that I can continue to provide this service for free, I have set a $1 price cap on the remaining usage. If this site exceeds the usage cap, it will be shut down until the next month. Conversely, if this service goes mostly unused, I may decide to shut it down and/or stop maintaining it. Additionally, if this site becomes widely popular, I may have to look into adding a donation button to cover the hosting costs.

In order to make sure that the site does not exceed the usage cap, I have done my best to optimize the site's backend to minimize API calls and backend processing. This means that I perform more processing in the browser than I would if I were hosting the site myself (you shouldn't notice anything though), I have chosen to not implement features which would require more backend support (ex. more frequent course/assignment fetching from Gradescope), and there are some places where I have neglected to implement more extensive user input checking/validation.

I've tried to do this last part in a way where you should not notice any issues unless you are intentionally trying to break the site (Please don't. <a href="TODO">Test the site locally instead</a>). Even so, the backend is designed to isolate operations done on different accounts, so sending malformed data should only affect your user account.

## How is Data Stored?
All data is stored in a [Firebase Realtime Database](https://firebase.google.com/docs/database). The database is structured into a couple sections depending on the type of data. Each of these then has separate "subsections" for each user. In every case, the backend has full read/write access to the database, and the accessible data on the frontend is limited to the data for the currently signed-in user. Sections with read access for signed-in users can be downloaded from the frontend by pressing the "<a href="#section-how-to-use-dashboard-download-data">Download My Data</a>" button on the <a href="section-how-to-use-dashboard">account dashboard</a>.

### Assignment Cache
Access Control: Only accessible from backend

This section of the database is used by the backend to keep track of what assignment's it's added to each user's calendar as well as the state of each assignment. This allows the backend to only send API calls to Google Calendar when necessary.

### Auth Status
Access Control: Read-only for signed-in users

This section of the database is used to keep track of which accounts (Google/Gradescope) are successfully linked to each user's account. This allows the frontend to display the correct information to the user.

### Credentials
Access Control: Only accessible from backend

This section of the database is used to store the token and credentials for each user's Gradescope account as well as the token issued by Google to access their calendar.

### Settings
Access Control: Read-write for signed-in users

This section of the database is used to store each user's settings. This allows the frontend to display the correct information and update it on request. It also allows the backend to know how to process each user's data. This is also where your course list is stored.

## How the Code Works
Google Firebase places a limit on the runtime of backend functions, so in order to make sure that the backend is fast enough to scale (at least in the short-mid term), I've divided the backend into two main functions. One which fetches new data from Gradescope and one which updates the calendar. The  two functions run 4 times per day offset from each other by 30 minutes. The two functions communicate through the <a href="#section-implementation-data-storage-assignment-cache">assignment cache</a>. This keeps track of which assignments each user has, their status, and whether they've been added to the calendar.

The basic flow of the backend is as follows:

### Fetching from Gradescope
In order to fetch data from Gradescope, the backend first enumerates the list of courses which have been associated with the given user (See: <a href="#section-how-to-use-dashboard-refresh-courses">Refresh Course List</a>). For each course, it then retrieves the assignment's id, name, due date, and whether it's been turned in. It then compares this to the user's assignment cache. Firstly, any assignments in the cache which are not part of an active course and any assignments which are completed but not in the cache are discarded. Then, any assignments which are not in the cache are added to it. Finally, all assignments already in the cache are updated with the new data.

### Updating the Calendar
In order to update the calendar, the backend first retrieves the user's assignment cache. It then runs through the list applying the following logic to each assignment:

* If the assignment is not associated with an event, a new event is created for it
* If the assignment is associated with an event and has been updated with new data, the event is updated
* If the assignment is marked as completed, it is removed from the cache
