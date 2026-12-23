# Retail Ordering and Rewards App

An Android app where customers and retailers order products, scan QR codes to earn points and redeem their rewards.

## Features

- Sign up and login with OTP, for customers and retailers
- Product list and product details
- Cart saved on the device
- Checkout with address, and online payment with Razorpay
- My orders, order details and cancel request
- QR code scan to earn reward points
- Reward points, redeem and transaction history
- Address book and retailer profile
- Push notifications
- App languages: English, Hindi, Bengali, Punjabi and Urdu

## Tech stack

- **Languages:** Java, with some Kotlin data classes
- **UI:** XML layouts, Material Components, Shimmer
- **Networking:** Volley, Retrofit
- **Storage:** Room, SharedPreferences
- **Firebase:** Cloud Messaging, Crashlytics, Analytics, Performance Monitoring
- **Payments:** Razorpay Android SDK
- **Images:** Glide

## Architecture

- Separate Fragments for home, cart, orders, transactions and profile.
- The cart is stored in a Room database, so it stays after the app closes.
- A messaging service receives Firebase notifications.
- Text is kept in string resources for each language.

## Source code

The source code is private. I can explain the design and my work on this app in an interview.
