# AppFunctions zu einer bestehenden App hinzufügen

Artikel zu Architektur, Setup und der Funktionsweise von AppFunctions als On-Device-MCP-Schnittstelle für KI-Agenten:

[Android AppFunctions im praktischen Einsatz]([[https://dein-link-de.de](https://www.heise.de/ratgeber/MCP-fuer-Android-Apps-Android-AppFunctions-im-praktischen-Einsatz-11493658.html)](https://www.heise.de/ratgeber/MCP-fuer-Android-Apps-Android-AppFunctions-im-praktischen-Einsatz-11493658.html))

## Video-Tutorial

Android AppFunctions 1.0.0 mit Kotlin, Jetpack Compose und Room implementieren.

[![Android AppFunctions Tutorial](https://img.youtube.com/vi/8JtFqF_xm28/0.jpg)](https://www.youtube.com/watch?v=8JtFqF_xm28)

▶ Das vollständige Tutorial auf YouTube ansehen.

## Erweiterung einer To-do-App um AppFunctions.
## 1. Projekt vorbereiten

In `gradle/libs.versions.toml` stehen die Einträge für AppFunctions und KSP:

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

Die projektweite build.gradle.kts stellt das KSP-Plug-in für die Module bereit:

```kotlin
plugins {
  alias(libs.plugins.android.application) apply false
  alias(libs.plugins.kotlin.compose) apply false
  alias(libs.plugins.ksp) apply false
}
```

In der app/build.gradle.kts wird KSP aktiviert und AppFunctions eingebunden:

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

## 2. AppFunctions implementieren

Die für AppFunctions verwendeten Datentypen werden mit @AppFunctionSerializable(isDescribedByKDoc = true) definiert. Funktionen stellt der AppFunctionService mit @AppFunctionDeclaration(isDescribedByKDoc = true) bereit. KDoc-Beschreibungen erläutern die Funktion, ihre Parameter und Rückgabedaten in natürlicher Sprache. Der Compiler übernimmt diese Beschreibungen in die generierten Metadaten.

Ausschnitt:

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



## 3. Service registrieren

Der generierte AppFunctions-Service wird im `AndroidManifest.xml` registriert:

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

## 4. AppFunctions testen

### ADB

Nach Build und Installation können die registrierten AppFunctions über ADB geprüft und direkt aufgerufen werden. 


- Aufruf nur mit Titel) - Aufgabe erstellen
  ```
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#createTask' \
  --parameters '{\"title\":\"Shopping\"}'"
  ```
- Nur date übergeben (ohne time) - Aufgabe erstellen
  ```
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#createTask' \
  --parameters '{\"title\":\"Shopping\",\"date\":\"2026-10-02\"}'"
  ```
- Nur time übergeben (ohne date)
  ```
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#createTask' \
  --parameters '{\"title\":\"Shopping\",\"time\":\"18:00:00\"}'"
  ```
    
- Alle offenen Aufgaben abfragen (beide null)
  ```
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#getOpenTasks' \
  --parameters '{}'"
  ```
- Aufgaben für einen bestimmten Tag abfragen (nur fromDate)
  ```
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#getOpenTasks' \
  --parameters '{\"fromDate\":\"2026-10-02\"}'"
  ```
- Aufgaben für einen Zeitraum abfragen (fromDate & toDate)
  ```
  ~/Android/Sdk/platform-tools/adb shell "cmd app_function execute-app-function \
  --package de.albiladi.todoappfunctions \
  --function 'de.albiladi.todoappfunctions.appfunctions.BaseTodoAppFunctionService#getOpenTasks' \
  --parameters '{\"fromDate\":\"2026-10-01\",\"toDate\":\"2026-10-31\"}'"
  ```
- Wird nur toDate übergeben, wird der Aufruf mit einer Fehlermeldung abgebrochen  

Für natürlichsprachige Tests steht zusätzlich der AppFunctions Testing Agent zur Verfügung.





