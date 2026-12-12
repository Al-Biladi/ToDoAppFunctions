# Add AppFunctions to an existing app

Read this in other languages: [Deutsch](README.de.md)

Article on architecture, setup & AppFunctions as an on-device MCP interface for AI agents (German):
[Android AppFunctions im praktischen Einsatz](https://www.heise.de/ratgeber/MCP-fuer-Android-Apps-Android-AppFunctions-im-praktischen-Einsatz-11493658.html)


## Video tutorial

This video shows how Android AppFunctions 1.0.0 are implemented with Kotlin, Jetpack Compose, and Room.

[![Android AppFunctions tutorial](https://img.youtube.com/vi/8JtFqF_xm28/0.jpg)](https://www.youtube.com/watch?v=8JtFqF_xm28)

▶ Watch the full tutorial on YouTube.

## Extending a to-do app with AppFunctions

## 1. Prepare the project

The AppFunctions and KSP entries are defined in `gradle/libs.versions.toml`:

```toml

[versions]
...
ksp = "2.3.10"
appfunctions = "1.0.0"


[libraries]
...
androidx-appfunctions = { module = "androidx.appfunctions:appfunctions", version.ref = "appfunctions" }
androidx-appfunctions-compiler = { module = "androidx.appfunctions:appfunctions-compiler", version.ref = "appfunctions" }

[plugins]
...
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

The project-level `build.gradle.kts` makes the KSP plug-in available to the modules:

```kotlin
plugins {
  alias(libs.plugins.android.application) apply false
  alias(libs.plugins.kotlin.compose) apply false
  alias(libs.plugins.ksp) apply false
}
```

KSP is enabled and AppFunctions is added in `app/build.gradle.kts`:

```kotlin
plugins {
...
  alias(libs.plugins.ksp)
}

android {
    namespace = "de.albiladi.todoappfunctions"
    compileSdk {
        version = release(37)
    }

    defaultConfig {
        applicationId = "de.albiladi.todoappfunctions"
        minSdk = 26
        targetSdk = 37
        versionCode = 1
        versionName = "1.0"

        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
...
}

dependencies {
...
  implementation(libs.androidx.appfunctions)
  ksp(libs.androidx.appfunctions.compiler)
}
```

## 2. Implement AppFunctions

Data types used by AppFunctions are defined with `@AppFunctionSerializable(isDescribedByKDoc = true)`. The `AppFunctionService` exposes functions with `@AppFunctionDeclaration(isDescribedByKDoc = true)`. KDoc descriptions explain the function, its parameters, and its returned data in natural language. The compiler copies these descriptions into the generated metadata.

Signature excerpt (implementation omitted):

```kotlin
...
/**
 * Creates a new task in the user's task list.
 *
 * @param title The required, non-empty title of the task.
 * @param date The optional due date.
 * @param time The optional due time.
 * @return The newly created task.
 */
@AppFunctionDeclaration(isDescribedByKDoc = true)
suspend fun createTask(
    title: String,
    date: LocalDate? = null,
    time: LocalTime? = null,
): AppFunctionTask
...
```

## 3. Register the service

Register the generated AppFunctions service in `AndroidManifest.xml`:

```xml
...
<service
            android:name=".appfunctions.TodoAppFunctionService"
            android:permission="android.permission.BIND_APP_FUNCTION_SERVICE"
            android:exported="true"
            tools:targetApi="36">

            <property
                android:name="android.app.appfunctions.schema"
                android:value="app_functions_schema.xsd" />

            <property
                android:name="android.app.appfunctions.v2"
                android:value="todo_app_function_service.xml" />

            <intent-filter>
                <action android:name="android.app.appfunctions.AppFunctionService" />
            </intent-filter>
        </service>
...
```

## 4. Test AppFunctions

### ADB
```bash
ANDROID_HOME=/home/yasser/Android/Sdk/platform-tools/
 export PATH="~/Android/Sdk/platform-tools/:$PATH"
```


After building and installing the app, you can inspect the registered AppFunctions through ADB and invoke them directly.

- Create a task with only a title
  ```sh
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#createTask' \
  --parameters '{\"title\":\"Shopping\"}'"
  ```
- Create a task with a date only (without a time)
  ```sh
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#createTask' \
  --parameters '{\"title\":\"Shopping\",\"date\":\"2026-10-02\"}'"
  ```
- Create a task with a time only (without a date)
  ```sh
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#createTask' \
  --parameters '{\"title\":\"Shopping\",\"time\":\"18:00:00\"}'"
  ```
- Query all open tasks (both optional parameters omitted)
  ```sh
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#getOpenTasks' \
  --parameters '{}'"
  ```
- Query tasks for a specific day (fromDate only)
  ```sh
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#getOpenTasks' \
  --parameters '{\"fromDate\":\"2026-10-02\"}'"
  ```
- Query tasks for a date range (fromDate and toDate)
  ```sh
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#getOpenTasks' \
  --parameters '{\"fromDate\":\"2026-10-01\",\"toDate\":\"2026-10-31\"}'"
  ```
- Passing only toDate aborts the call with an error message.

For natural-language testing, you can also use the AppFunctions Testing Agent.
