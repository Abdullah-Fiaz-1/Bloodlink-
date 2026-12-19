# BloodLink

Blood donor and recipient matching Android app for CS02310 Mobile Application Development (7th semester), The University of Lahore.

Repository: https://github.com/Abdullah-Fiaz-1/Blood-Donation

## Objective

When blood is needed urgently, families depend on phone calls and social media posts. Requests get lost, donors cannot tell if their blood group is compatible, and nobody knows whether a request is still open. BloodLink puts donors and recipients in one app and tracks every request from Pending to Accepted to Completed.

## Features

- Registration and login as **Donor** or **Recipient** (Room database)
- Session saved in SharedPreferences, so the app opens directly on the home screen next time
- Recipients publish requests with patient name, hospital, contact number, blood group and urgency (Normal, Urgent, Critical)
- Donors see only pending requests they can donate to (`canDonate()` blood group compatibility) and only while their availability switch is on
- Request status flow: Pending, Accepted, Completed, with the accepting donor's name on the card
- RecyclerView list with coloured status labels
- Local notifications, an AlarmManager donation reminder (15 minute demo interval) and a JobScheduler check for pending requests
- Settings screen: notifications switch, reminder switch and city preference

Not included: Firebase push notifications, GPS or live location, shared online server.

## Tools and technologies

- Android Studio, Java, XML layouts
- Room (Entity, DAO, Database), ViewModel, LiveData
- RecyclerView, SharedPreferences, PreferenceFragmentCompat
- NotificationManager, AlarmManager, BroadcastReceiver, JobScheduler
- Package `com.example.blooddonor`, minSdk 24, targetSdk 34, compileSdk 34

## Project structure

| Class | Purpose |
| --- | --- |
| LoginActivity, RegisterActivity | Authentication against the users table |
| MainActivity | Home screen, role and compatibility filtering, status changes |
| CreateRequestActivity | Form for a new blood request |
| RequestAdapter | RecyclerView adapter and ViewHolder |
| BloodViewModel, AppDao, AppDatabase | ViewModel with LiveData, SQL queries, single Room instance |
| User, BloodRequest | Room entities (tables `users` and `requests`) |
| Session | Logged-in user in SharedPreferences |
| NotificationHelper, AlarmReceiver, RequestJobService | Notifications, reminder alarm, background job |
| SettingsActivity | Settings screen built from `preferences.xml` |

## Setup

1. Clone the repository or unzip the project ZIP.
2. Open the project folder in Android Studio and let Gradle sync.
3. Run on an emulator or device with Android 7.0 (API 24) or higher.
4. On Android 13 and above, allow the notification permission when asked.
5. To install without building, copy the APK included in the project ZIP to a phone and open it.

No Firebase or API key is needed. The app uses no network service, so there is no `google-services.json` in the repository.

## How to test the full flow

1. Register a Recipient with blood group A+ and a Donor with blood group O-.
2. Log in as the Recipient and create a request. It appears as Pending.
3. Log out and log in as the Donor. The compatible pending request is visible.
4. The Donor taps the request, and its status becomes Accepted.
5. Log in as the Recipient and tap the accepted request. Its status becomes Completed.

## Screenshots

Add the screenshots of the running app here (Login, Register, Home for Recipient and Donor, Create request, Settings).

## Known limitations

- Data is stored only on the device
- Passwords are stored as plain text in this demo build
- Database calls run on the main thread
- Notifications are local, not Firebase Cloud Messaging

## Team

| Name | SAP ID |
| --- | --- |
| Syed Ahmad Shahzad | 70145323 |
| Hassan Ali Khan | 70146981 |
| Abdullah | 70145552 |
