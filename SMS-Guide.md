# SMS Guide for ExpenseTrack

## Purpose

I wrote this guide to show how an Android app can send and receive SMS messages, using ExpenseTrack as the example. Thornsby (2018) notes that nearly every Android smartphone fully supports messages, so an SMS feature can reach most users. The guide follows tutorials by Tutorialspoint (n.d.), Thornsby (2018), and Suterwala (2024).

## Step 1. Add the permission

Sending a message needs the SEND_SMS permission, and Tutorialspoint (n.d.) says both sending methods require it. The line goes in AndroidManifest.xml.

```xml
<uses-permission android:name="android.permission.SEND_SMS" />
```

Thornsby (2018) explains that Android 6.0 and higher also asks for permission while the app runs, so the app must check for it and request it if needed. If the user refuses, the send button should be disabled.

## Step 2. Send with SmsManager

The SmsManager class sends the text straight from the app. Tutorialspoint (n.d.) shows that the app gets the default SmsManager and then calls sendTextMessage with the phone number and the message.

```java
SmsManager smsManager = SmsManager.getDefault();
smsManager.sendTextMessage(phoneNo, null, message, null, null);
```

For long texts, the same tutorial lists divideMessage and sendMultipartTextMessage.

## Step 3. Open the default messaging app

The other option is to open the phone's messaging app with the details already filled in. Suterwala (2024) builds an intent with the number and an sms_body extra, and the user edits the message and presses send.

## Step 4. Check the result

Thornsby (2018) describes two optional parameters of sendTextMessage. The sent intent returns RESULT_OK when the message is queued for delivery, or an error code such as RESULT_ERROR_RADIO_OFF. The delivery intent depends on the carrier sending a delivery report, so it may not always arrive.

## Step 5. Receive messages

Suterwala (2024) shows that an app catches incoming messages with a class that extends BroadcastReceiver. The manifest needs the RECEIVE_SMS permission, and the onReceive method reads the sender and message text from the intent. Tutorialspoint (n.d.) advises testing on a real phone because the emulator may not work, although Suterwala tested with two emulator instances.

## Design and data

Thornsby (2018) says an app that depends on telephony hardware should declare it in the manifest, so the app is not installed on devices such as tablets that cannot use it. An app that sends messages to many people also needs stored data. A local SQLite database can hold the numbers and message history, as the [SQLite Database Guide](https://github.com/christiancollins96/ExpenseTrack/wiki/SQLite-Database-Guide) shows.

## Using SMS in ExpenseTrack

The [Home](https://github.com/christiancollins96/ExpenseTrack/wiki) page lists alerts when spending gets close to the budget as a future improvement. I could use SMS for that. After the user saves an expense, the app would add up the expenses in SQLite, compare the total with the budget in SharedPreferences, and send a short text when the remaining amount is low. The user would agree to the SEND_SMS permission first, and the app would keep working if the user refuses.

## Summary

SMS gives ExpenseTrack a simple way to reach the user outside the app. The developer needs the right permission, a choice between direct sending and the messaging app, a check of the result, and a database for the data.

## References

Suterwala, A. (2024, November 11). *How to handle SMS in Android development*. SitePoint. [https://www.sitepoint.com/how-to-handle-sms-in-android/](https://www.sitepoint.com/how-to-handle-sms-in-android/)

Thornsby, J. (2018, December 2). *App development: How to make calls, send SMS, and retrieve the user's contacts*. Android Authority. [https://www.androidauthority.com/send-sms-messages-app-development-856280/](https://www.androidauthority.com/send-sms-messages-app-development-856280/)

Tutorialspoint. (n.d.). *Android - Sending SMS*. [https://www.tutorialspoint.com/android/android_sending_sms.htm](https://www.tutorialspoint.com/android/android_sending_sms.htm)