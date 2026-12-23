# Android Mobile Automation Testing

## Project Overview

A mobile UI automation testing portfolio for Android using Appium and WebdriverIO. This project applies the Page Object Model (POM) design pattern to automate user interactions within the Android API Demos application.

## Tech Stack

- JavaScript
- Node.js
- Appium
- UiAutomator2
- WebdriverIO
- Mocha
- Chai
- Allure Report
- Android Studio Emulator

## Testing Scope

| No. | Test Scenario |
|---|---|
| 1 | Application menu navigation and element visibility |
| 2 | Alert dialog interaction and form input validation |
| 3 | Scroll interaction and navigation to the Layouts menu |

## Project Features

- Page Object Model (POM)
- Reusable page objects
- Automated mobile UI interactions
- Assertions using Chai
- Allure test reporting
- Screenshot capture on test failure

## Project Structure

```text
Android-Regression-Wdio/
├── pages/
├── test/
│   └── emulatorTesting.test.js
├── wdio.conf.js
├── package.json
├── package-lock.json
└── README.md
```

## Prerequisites

- Node.js and npm compatible with Appium 3
- Android Studio and Android SDK
- Android 14 emulator
- Appium UiAutomator2 driver
- Android API Demos application installed on the emulator
- Java Development Kit (JDK)

## Installation

```bash
git clone https://github.com/obyy47/Android-Regression-Wdio.git
cd Android-Regression-Wdio
npm ci
```

## Test Execution

Start the Android emulator and ensure the API Demos application is installed.

Adjust the device capabilities in `wdio.conf.js` to match your emulator.

Start the Appium server:

```bash
npx appium
```

Open another terminal and execute:

```bash
npm test
```

## Test Reporting

Generate the Allure report after executing the tests:

```bash
npm run allure:generate
```

Open the report:

```bash
npm run allure:open
```

## Author

Robby Adriansyah Fadillah

[LinkedIn](https://linkedin.com/in/robbyadriansyahf) |
[GitHub](https://github.com/obyy47)
