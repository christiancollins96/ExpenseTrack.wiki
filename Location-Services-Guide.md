# Location Services Guide for ExpenseTrack

## Purpose

I wrote this guide to explain how location services work in an Android app and how ExpenseTrack could use them. It draws on Android Developers (2026), Ieremenko (n.d.), Nield (2018), and what3words (n.d.).

## Why location services matter

Android Developers (2026) explains that location awareness gives users a more contextual experience because people take their phones everywhere. Its location APIs in Google Play services support automated location tracking, geofencing, and activity recognition. Ieremenko (n.d.) describes location intelligence as the use of GPS or mapping data to learn about a market and its customers. A Boston Consulting Group survey of more than 500 executives, reported by Ieremenko, found that 95% called location intelligence critical to their goals in 2021, and 91% expected it to matter more within three to five years. Location services are not only for connecting a user to a game.

## Who, what, when, where, how, and why

The developer builds the feature, and the user decides whether to allow it. The business behind the app gains from the data, whether it is a bank, a retailer, or a delivery company. The what is the position of the phone, which the app uses to change what it shows. The when is any moment where position changes the best action, such as passing a store or paying with a card. The where is the phone itself, together with the satellites, towers, and networks it contacts. The how is covered in the steps below. The why is an app that is more useful and more relevant to the person holding it.

## Step 1. Understand how a phone finds its position

Nield (2018) explains that a phone finds where it is by contacting GPS satellites, cell towers, and nearby public wifi. Ieremenko (n.d.) adds that Bluetooth beacons can also help. If the user turns off the main location setting, the phone stops knowing where it is. what3words (n.d.) notes that GPS has near universal coverage and works best outside, where the phone can see the sky.

## Step 2. Ask for permission

Android Developers (2026) tells developers to declare permissions and make requests that match what each feature needs. Nield (2018) explains that users can block location for single apps. On iOS they can choose Always, While Using the App, or Never, and the second choice stops background tracking. Nield also points out that blocking an app does not stop its company from learning a location in other ways, such as the IP address used to log in through a browser.

## Step 3. Receive location updates

Android Developers (2026) points to the Fused Location Provider for delivering location information to users. Its sample projects cover requesting permissions, fetching the current location, receiving updates, accessing location in the background, creating geofences, and recognizing user activity. It also asks developers to follow the background location limits so the app does not drain the battery.

## Step 4. Show a map

Ieremenko (n.d.) explains that a location app usually needs one API to find the device and another to put the position on a map. For finding the device, the article lists the Google Maps API, Apple's Core Location API, and the W3C Geolocation API, which only works over HTTPS. For maps it lists the Google Maps SDK, Apple MapKit, and Google's Directions API for routes. Data from Google can become costly for apps with heavy use, so Ieremenko suggests buying location data in bulk on data platforms. Speed matters too, because the survey Ieremenko cites found that a one second delay in map loading can cut conversions by 15%.

## Step 5. Respect privacy

Nield (2018) describes location as a trade between convenience and privacy. Google and Apple can collect location data through the operating system whenever the main setting is on, and each company explains this in its privacy policy. Users decide how much trust to give, so the app should explain why it needs location and work without it when permission is refused.

## Examples in use today

Ieremenko (n.d.) describes Starbucks sending a discount when a customer is about to pass a store, and US Bank checking a phone's location when a card is used. UPS saves over $200 million a year with network planning software, and Flaschenpost, a German delivery company, saves over 700 working hours a day by cutting two minutes from each round trip. In real estate, map layers such as commute time and schools help buyers compare homes.

what3words (n.d.) gives every three metre square in the world a three word address, which helps in places like parks, hiking trails, and loading bays that have no street address. Three words allow 64 trillion addresses, while two words would give only 1.6 billion. Unlike a shared pin, the address can be spoken over the phone or written down. The app and online map are free, and businesses that use the API pay.

## Using location in ExpenseTrack

A future improvement for ExpenseTrack could be saving the place where each expense was logged. The app would ask for permission when the user opens Add Expense, store the place beside the amount in the SQLite database, and show past spending by place in History. The app should keep working if the user refuses. The [SQLite Database Guide](https://github.com/christiancollins96/ExpenseTrack/wiki/SQLite-Database-Guide) explains how the data would be stored, and the [SMS Guide](https://github.com/christiancollins96/ExpenseTrack/wiki/SMS-Guide) shows how a text alert could be added later.

## Summary

Location services help an app react to where the user is. The developer needs a clear reason for the data, careful permission requests, a way to find the device and show a map, and respect for battery and privacy.

## References

Android Developers. (2026, December 2). *Build location-aware apps*. Google. [https://developer.android.com/training/location](https://developer.android.com/training/location)

Ieremenko, D. (n.d.). *Geolocation app development: How to use location intelligence to improve customer experience and operations*. MindK. [https://www.mindk.com/blog/build-a-geolocation-app/](https://www.mindk.com/blog/build-a-geolocation-app/)

Nield, D. (2018, September 3). *How location tracking actually works on your smartphone*. Gizmodo. [https://gizmodo.com/how-location-tracking-actually-works-on-your-smartphone-1828356441](https://gizmodo.com/how-location-tracking-actually-works-on-your-smartphone-1828356441)

what3words. (n.d.). *About what3words*. [https://what3words.com/about](https://what3words.com/about)