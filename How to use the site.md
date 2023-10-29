# How to use the site
## Logging in
![Login Button Location](images/login-button-location.jpg)
    You will then be prompted to log in with your Google account. If this is your first time logging in, you may also be prompted to log in again with the same account in order to authorize our server to access your Google Calendar. <a href="#section-implementation-hosting">Why is this?</a>

## Your Account Dashboard
            <img src="" alt="TODO">
Your account dashboard is where you can manage your account. The first thing you should do after creating your account is to press the button to link your Gradescope account. This will allow us to access your Gradescope assignments. (See: <a href="#section-how-to-use-linking-gradescope">Linking Your Gradescope Account</a>)

There are five other buttons on the page:

### Refresh Course List
Gradescope Calendar does not automatically update your course list (<a href="#section-implementation-hosting">Why is this?</a>). After you link your Gradescope account, you will need to press this button to load your course list from Gradescope. Gradescope Calendar will only load courses for which you are currently enrolled.

### Update Calendar Events
Gradescope Calendar automatically fetches your assignments from Gradescope <a href="">TODO  times per day</a>. If you want to update your calendar immediately, you can press this button to force an update. Additionally, because <a href="TODO">we don't have a way to automatically inform you about problems with your account</a>, pressing this button will show a popup if an error occurs while updating your calendar.

### Save Changes
This button saves any changes you've made to your settings.

See: <a href="#section-how-to-use-dashboard-settings">Settings</a>

### Download My Data
This button downloads a copy of the available data we have about you. Note that for security reasons, some of your data (such as your Google/Gradescope account information) is not accessible from the client side, and therefore cannot be downloaded.

See: <a href="/privacy-policy">Privacy Policy</a> and <a href="#section-implementation-data-storage">How is data stored?</a>

### Delete My Account
This button deletes your account and all associated data from our servers.

See: <a href="/privacy-policy">Privacy Policy</a>

### Settings
The bulk of your account dashboard is the settings menu. It allows you to customize how Gradescope Calendar works for you.

There are three settings you can change:

#### Calendar
This setting allows you to choose which Google calendar Gradescope Calendar will put your assignments in. You can select any calendar which you have write access to. Personally, I recommend [creating a new calendar](https://support.google.com/calendar/answer/37095?hl=en/) specifically for Gradescope assignments, but you can use any calendar you want. If you do not select a calendar, Gradescope Calendar will not add any events to your calendar.

#### Completed Assignment Color
This setting allows you to choose the color of assignments that you have turned in. If you do not select a color, completed assignments will not be colored differently from incomplete assignments.

#### Course Colors
You can also choose the color of assignments for each course. To do so, select the color dropdown next to the course name. At the moment, you cannot not select a color for a course. If this feature is important to people, I can add it in the future.


## Linking Your Gradescope Account
In order to access your Gradescope assignments, you must link your Gradescope account. To do so, press the "Link Gradescope Account" button on your account dashboard. Unsurprisingly, Gradescope is not thrilled about a random website accessing people's Gradescope accounts, so there's not a good way to log you in through Gradescope. Instead, you can log in to Gradescope through our site with one of two methods:

### With a Gradescope Token (More Secure, More Difficult)
This method involves extracting your gradescope token from your browser's cookies and pasting it into our site. This method is more secure because it does not require you to enter your Gradescope password, so our site never has access to your password. However, it requires you to go through DevTools to get the token. To do so, follow these steps:
* Open Gradescope in your browser
* Open DevTools (Ctrl+Shift+I on Windows/Linux, Cmd+Shift+I on Mac)
* Go to the "Application" tab
* Expand the "Cookies" dropdown
* Click on "https://www.gradescope.com"
* Find the "signed_token" cookie
* Make sure "Show URL-decoded" is checked (As far a I can tell this is specific to chromium-based browsers. On Firefox/other browsers, you will have to decode the string by hand or use an online decoder.)
* Copy the value of the cookie
* Paste the value into the Gradescope Token field on our site
* Press the "Link Gradescope Account" button
![Gradescope Token Extraction](images/gradescope-token-extraction.jpg)

### With Your Gradescope Username and Password (Less Secure, Easier)
This method involves entering your Gradescope username and password into our site. This method is less secure because it requires your Gradescope password to be sent to our backend for processing. (Browsers do not like it when you try to login to another site and send the results somewhere else.) To login with this method, simply enter your username and password into the appropriate fields and press the "Link Gradescope Account" button. This will send your username and password to our backend, which will then log in to Gradescope on your behalf and extract your token. These tokens typically expire after ~6 months, so you will need to re-link your account periodically. If our backend is able to detect the expiry date, it will allow you to put an event on your calendar to remind you to re-link your account. You are also given the option to store your credentials on our backend. If you choose to do so, our backend will store your username and password and use them to automatically re-link your account when your token expires. I don't recommend this because, while I've done my best to ensure our backend is secure, this website was programmed by a single programmer in his free time while learning the technologies, so there may be security vulnerabilities that I am unaware of. If you choose to store your credentials, you can delete them at any time by relinking your account and unchecking the "Store Credentials" box, linking your account with a token, or deleting your account.

#### My School Forces Me to Log In to Gradescope with School Credentials/Google
In my experience, even if your school forces you to log in to Gradescope with your school credentials, you can still add a password login to your account.

To do so, follow these steps:

* Log in to Gradescope with your school credentials
* Go to your account settings
*  Verify your email if you have not already (I'm not sure if this is a necessary step, but better safe than sorry) As far as I can tell, if you have multiple email addresses associated with your account, you can use any of them in your login.
* Fill in the fields to change your password
* Press the "Save Changes" button
* Your email-address/password combination can now be used to log into your Gradescope account
![Gradescope Add Password](images/gradescope-add-password.jpg)