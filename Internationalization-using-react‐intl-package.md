We plan to make the app multilingual using [react-intl](https://www.npmjs.com/package/react-intl) package, and reusing [learnings from past project](https://github.com/nicmart-dev/linguistnow/wiki/Internationalization-using-react%E2%80%90intl-package).

### Overview
This document outlines the implementation of internationalization (i18n) using the [react-intl](https://www.npmjs.com/package/react-intl) library in a React application. String translations are externalized to a `strings.json` file.

### Components Involved

1. **App Component**
2. **LanguageProvider Component**
3. **Locale Context**

### App Component

- Renders the top-level component hierarchy.
- Wraps the entire application with the `LanguageProvider` component to provide internationalization context.

### LanguageProvider Component

- Manages the current locale and language messages.
- Initializes the `IntlProvider` from `react-intl`, providing localization data to the application.
- Exposes methods to change the locale and update language messages dynamically.

### Locale Context

- Utilizes React's context API to provide locale data to child components.
- Allows components throughout the application to access current locale and language messages.

### Workflow

1. **Initialization**: The `LanguageProvider` component initializes the application with default locale and language messages from `strings.json`.
2. **Locale Change**: Users can change the locale through the language selector, triggering an update in the `LanguageProvider`.
3. **Localization**: Components access localized messages from `strings.json` using `FormattedMessage` or `useIntl` hooks provided by `react-intl`.

### Conclusion

This design provides a straightforward approach to implementing internationalization in a React application using the `react-intl` library. It centralizes locale management and provides a seamless way to handle language translations throughout the application.



# Browser language is set by default

Testing changing the browser language involves adjusting the settings of your browser. Here's how you can do it in different browsers:
Google Chrome
1. Open Chrome and go to a new tab.
2. Open Developer Tools by pressing Ctrl + Shift + I (Windows/Linux) or Cmd + Option + I (Mac).
3. In the DevTools window, click on the three vertical dots (⋮) in the top-right corner.
4. Go to "More tools" > "Sensors".
Under "Geolocation", select the desired language from the dropdown menu.
