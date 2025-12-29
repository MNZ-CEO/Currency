# Currency

Welcome to the **Currency App** repository! This Flutter-based application allows users to quickly
convert currencies and view historical exchange rates. The app is designed with simplicity and
usability in mind, providing real-time conversion and easy navigation between screens.

📱 **App Overview**
**Currency App** helps users convert currencies between different countries and view exchange rates
in Uzbek so‘m. The app consists of two main screens on the Home Screen and a Detail Screen for
currency calculations. Users can also select the language and pick specific dates to get historical
currency rates.

* **Home Screen**: Browse a list of currencies. Includes:

    * **Language Switcher**: Change item language by tapping the language icon.
    * **Calendar**: Select a date to view currency rates for that specific day.
* **Detail Screen**: Opened by selecting a currency from the Home Screen. Allows users to:

    * Convert the selected currency to Uzbek so‘m or vice versa.
    * Perform real-time calculations with a smooth and user-friendly interface.

🚀 **Features**

* **Currency Conversion**: Convert between different currencies and Uzbek so‘m.
* **Language Switching**: Easily switch app language from the Home Screen.
* **Historical Rates**: Pick a date from the calendar to view past currency exchange rates.
* **Interactive UI**: Tap on a currency to go to the Detail Screen for conversions.
* **Two Main Screens + Detail Screen**: Home Screen and conversion Detail Screen for seamless
  navigation.

⚙️ **Technologies Used**

* **flutter_bloc** (`^9.1.1`): State management for handling app state efficiently.
* **Dio** (`^5.9.0`): HTTP client for fetching real-time and historical currency data.
* **talker_dio_logger** (`^5.1.8`): Logging network requests for easier debugging.

![Home Screen](images/home.png)
![Language](images/language.png)
![Calendar](images/calendar.png)
![Conversion](images/img.png)
![Conversion](images/img_1.png)
