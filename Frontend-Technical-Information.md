# Frontend Technical Information

>This section of the documentation covers the technical aspects of the Wayfinder frontend, as highlighted in Figure 1.

The frontend of Wayfinder uses a combination of [local storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) and [state management](https://en.wikipedia.org/wiki/State_management) to store and update the application's data and user interface state. These two elements are essential for providing a smoother user experience.

<br>

```mermaid
flowchart LR
    F(Frontend) -- User Request --> A(Express API)
    style F stroke:green,stroke-width:2px
    A -- MongoDB Query --> D(MongoDB Database)
    D -- Results --> A
    A -- Server Response --> F
```
*[Figure 1. Data Flow Model Wayfinder Architecture]*

<br>

## Local Storage

Local storage plays a significant role in the frontend caching strategy within Wayfinder. It caches the app data along with user settings to ensure persistence across the app. However, local storage has limitations. It can only store primitive data types such as strings, numbers, and booleans. It cannot store complex objects.

>Tip: When you want to save an object in local storage, convert it into a string using `JSON.stringify`. Later, when you retrieve the string from local storage, you can convert it back to an object using `JSON.parse`.

To store data in local storage, you assign a key to the primitive data. This key can be used to access, update, or delete the data. Currently, we are caching the following items in local storage:

<br>

| Key | Description |
| --- | --- |
| **eulaAccepted**     | A boolean that determines whether or not the user has agreed to the initial terms of use. |
| **appData**          | An object that contains all of our current office and service data pulled from the API. |
| **currentLocation**  | An object containing the latitude and longitude of the user's device. |
| **settings** | An object containing the user's preferences such as language, location range, offline mode, and analytics opt-out.|
| **reports** | An array of report objects that contain successfully sent reports for display in the report history. |
| **unsentReports**    | An array of report objects containing unsuccessfully sent reports, to be sent when the device is back online.|
| **analyticsOffline** | An array of analytic objects containing unsuccessfully sent analytics to be sent when the device is back online. |

<br>

Using local storage is a powerful tool for enhancing the offline user experience. By utilizing the appropriate keys, you can create a seamless and engaging user experience without relying on cookies or user accounts. 

<br>

### Handling Local Storage For Development

Handling a user's local storage is made fast and efficient through a file named **AppLocalStorage.ts** located in the `src\frontend-pwa\src\utils` folder. This file plays a crucial role in handling the user's local storage. 

AppLocalStorage.ts provides four key functions to simplify working with the end user's local storage. These functions enable you to save, retrieve, check the existence of keys, and delete stored data effortlessly.

By utilizing these functions, you can simplify the handling of local storage data during the development process. 

- **saveDataToLocalStorage**: This function takes `key` (string), and `data` (any) as parameters and saves them as key-value pairs in local storage.

- **getDataFromLocalStorage**: This function takes `key` (string) as a parameter and returns the associated data if the key matches an existing key in the local storage.

- **localStorageKeyExists**: takes a `key` (string) as a parameter and returns `true` if the key exists; otherwise, it returns `false`.

- **deleteLocalStorageKey**: takes a `key` (string) as a parameter and deletes the associated data if it exists.

<br>

These four functions are used within a custom hook named **useAppService**. This hook is responsible for managing values in the local storage and updating them as they change in the application's state.

<br>

## State Management

Wayfinder's state management strategy combines the use of [useContext](https://react.dev/reference/react/useContext), [useReducer](https://react.dev/reference/react/useReducer), and [useMemo](https://react.dev/reference/react/useMemo) hooks to ensure that the application's state persists even when the user closes the application. This strategy effectively updates and maintains state throughout the app, providing a seamless user experience. By leveraging these hooks, Wayfinder enables efficient state management and persistence across different components.

The strategy involves two components: the base context provider (**BaseProvider**) and the app provider (**AppProvider**). The base provider is a reusable component that receives context, reducer, initial state, and children as props. It provides the state and dispatch functions through the context, eliminating code duplication.

An enum (**AppActionType**) is defined to represent different types of actions that can be dispatched to the app's state. It includes actions such as **setting app data**, **setting loading state**, **setting current location**, etc.

A reducer function is defined that handles the actions (**AppActionType**) and updates the state accordingly.

Finally, a custom hook (**useAppService**) was made that provides app-related functions and access to the app's state and dispatch. This hook uses the **useContext** hook to retrieve the **state** and **dispatch** from the app context and returns a memoized object with various functions for manipulating the state.

Every time the user opens the app, the custom hook (**useAppService**) is used to set the state according to local storage. This ensures user settings and app data persist.
