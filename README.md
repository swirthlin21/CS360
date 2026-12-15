Scott Wirthlin

December 15, 2026

CS 360: Mobile Architecture and Programming

Inventory Tracker (Option 1)

Inventory Tracker is a native Android app for tracking the stock in a construction company's warehouse and yard. Users create an account, log in and manage 
every item in a grid, and the app can send a text message when an item runs out.

Files in this repository:

ScottWirthlin_Option1_InventoryApp_Project3.zip: the complete Android Studio project, including the Project Two UI design it was built on
Option 1 - Inventory App - Launch Plan - Scott Wirthlin.docx: the plan for publishing the app on Google Play

Built with: Java, Android Studio, SQLite, Material Design 3 and RecyclerView. Runs on Android 14 (API 34) and newer and targets Android 17 (API 37).

Requirements, goals and user needs:

The app was built for the people who depend on accurate stock counts: the estimator, the warehouse manager and the foreman. The idea came from my own work, 
where a backflow preventer that was out of stock delayed a job by eight days. The requirements were to let users create an account and log in, store inventory
in a database that persists after the app closes, add, view, edit and delete items in a grid and send an optional SMS alert when an item's quantity reaches 
zero. The goal was to replace guesswork and spreadsheets with one simple, reliable place to check stock and get warned before a shortage stalls a crew.

Screens, features and user-centered UI:

The app has four screens: a login screen with account creation, an inventory grid, an Add/Edit Item form and an SMS Alerts settings screen. The grid shows each 
item's name, location and quantity at a glance. Plus and minus buttons let users adjust counts without opening a form, since that is the most frequent task. 
Items at zero turn red with an "Out of stock" label, and deleting asks for confirmation because it can't be undone. I followed Material Design 3 for familiar 
controls, used consistent colors throughout (brand blue with safety orange for the main action button) and kept the language plain. The SMS screen explains why 
the permission is needed before asking for it. The design works because it puts the most common tasks one tap away, makes problems hard to miss and never leaves 
the user guessing what the app is doing.

Coding approach:

I built the app in small steps and ran it on the emulator after each one, instead of writing large amounts of code at once. I wireframed the screens and planned 
the database in Project One, built the UI in Project Two and connected it to SQLite in Project Three. I kept classes focused on one job each: a database helper, 
a data model, an adapter for the grid and one activity per screen. I used descriptive names and comments that explain why the code does what it does. For security
and performance, passwords are salted and hashed with PBKDF2, every query uses parameterized "?" arguments to prevent SQL injection, and database work runs on a 
background thread so the screen never freezes. These habits apply to any future project: plan before coding, build incrementally, separate responsibilities and 
treat security as a requirement rather than an afterthought.

Testing:

I tested every feature on a Pixel 8 emulator as I built it. That included logging in with wrong credentials, creating a duplicate username, adding, editing and 
deleting items and closing and reopening the app to confirm the data persisted. For SMS, I tested both granting and denying the permission and confirmed the app 
keeps working without it. Testing matters because a feature that works once on the happy path can still fail for a real user. It also revealed a problem I didn't 
expect: after a user denies the SMS permission twice, Android stops showing the permission dialog. Tapping the switch then did nothing visible, so the app looked 
broken even though it wasn't.

Innovation:

That permission discovery is where I had to innovate. I added a check that recognizes when Android has blocked the request and shows a dialog explaining the situation, 
with a shortcut that opens the app's Settings page so the user can turn SMS on if they change their mind. While writing the launch plan, I also learned that Google Play 
restricts the SMS permission to default texting apps and approved exceptions. I planned around that with a permissions declaration and a fallback that opens the user's 
own messaging app with the alert already written, which requires no permission.

Area of greatest success:

I was most successful with the database and login. I designed the users and items tables, wrote a full set of create, read, update and delete methods and connected them to 
the grid so every change is saved and survives restarts. I went beyond the basic requirement by hashing passwords with a unique salt for each user, making usernames 
case-insensitive and unique, using parameterized queries throughout and keeping all database work off the main thread. That component shows both that I can build an app 
work and that I can make it secure and responsive.
