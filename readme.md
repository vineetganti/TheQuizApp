# 📚 The Quiz App — A Beginner's Guide to Android MVVM

A learning-focused walkthrough of a multiple-choice quiz Android app that fetches its questions from a remote API.

> **🎯 Who this is for:** Developers who know a bit of Java, have built (or seen) a "Hello World" Android app, and now want to understand **how real-world Android apps are structured**. No prior knowledge of Retrofit, MVVM, LiveData, or Data Binding required.

---

## 📑 Table of Contents

1. [TL;DR and What You'll Learn](#1-tldr-and-what-youll-learn)
2. [The Big Picture (Visual First)](#2-the-big-picture-visual-first)
3. [Project Structure](#3-project-structure)
4. [Concept-by-Concept Deep Dives](#4-concept-by-concept-deep-dives)
    - [4.1 Gradle Dependencies](#41-gradle-dependencies--the-shopping-list)
    - [4.2 XML Layouts](#42-xml-layouts--the-blueprint-of-the-screen)
    - [4.3 The Model (`Question` & `QuestionList`)](#43-the-model-question--questionlist)
    - [4.4 The PHP Backend (`myquizapi.php`)](#44-the-php-backend-myquizapiphp)
    - [4.5 Retrofit API Interface (`QuestionsAPI`)](#45-retrofit-api-interface-questionsapi)
    - [4.6 Retrofit Instance (`RetrofitInstance`)](#46-retrofit-instance-retrofitinstance)
    - [4.7 The Repository (`QuizRepository`)](#47-the-repository-quizrepository)
    - [4.8 LiveData — The Observable Mailbox](#48-livedata--the-observable-mailbox)
    - [4.9 The ViewModel (`QuizViewModel`)](#49-the-viewmodel-quizviewmodel)
    - [4.10 Data Binding](#410-data-binding--gluing-xml-to-java)
    - [4.11 The Manifest & Network Security Config](#411-the-manifest--network-security-config)
    - [4.12 MainActivity — The Conductor](#412-mainactivity--the-conductor)
    - [4.13 ResultsActivity — The Encore](#413-resultsactivity--the-encore)
5. [End-to-End Walkthrough](#5-end-to-end-walkthrough)
6. [Glossary](#6-glossary)
7. [Suggested Enhancements](#7-suggested-enhancements)
8. [Further Reading](#8-further-reading)

---

## 1. TL;DR and What You'll Learn

**The Quiz App** is a simple, single-player multiple-choice quiz. When you launch it, it talks to a PHP web service (running locally on your machine), pulls a list of math questions out of a MySQL database, and walks you through them one at a time. At the end, it shows your score.

It's a tiny app — under 300 lines of Java — but it's a complete tour of the most important patterns in modern Android development.

### 🎓 By the end of this guide you will understand

- How an Android app talks to a web API using **Retrofit**
- What **MVVM** (Model–View–ViewModel) is and why almost every modern Android app uses it
- What **LiveData** is and how it solves the "Activity got destroyed mid-network-call" problem
- What a **Repository** is and why it sits between your ViewModel and your data sources
- What **Data Binding** is and why it's nicer than `findViewById` everywhere
- How to pass data between two Activities
- Why HTTP traffic to localhost requires special configuration on Android
- The "single source of truth" principle and the "separation of concerns" principle in plain English

### Prerequisites

- Java basics (classes, interfaces, generics, anonymous inner classes / lambdas)
- You've opened Android Studio at least once
- You know that an Activity is roughly "one screen"
- You don't need to know what Retrofit, Gson, or LiveData is — we'll teach those

### Estimated reading time

**~45 minutes** if you read straight through. **~2 hours** if you open the files alongside and play with the code as you go (recommended).

---

## 2. The Big Picture (Visual First)

### 🍽️ The Restaurant Analogy

Think of this app as a small restaurant:

| Restaurant role          | App role                | What it does                                                |
| ------------------------ | ----------------------- | ----------------------------------------------------------- |
| The **customer**         | The user                | Wants something (questions, then a score)                   |
| The **waiter**           | `MainActivity` (View)   | Takes orders, brings food, talks to the customer            |
| The **maître d'**        | `QuizViewModel`         | Coordinates between the waiter and the kitchen              |
| The **kitchen**          | `QuizRepository`        | Knows *where* to get ingredients (API? cache? local DB?)    |
| The **delivery service** | `Retrofit`              | Brings ingredients from the supplier                        |
| The **supplier**         | PHP + MySQL backend     | The ultimate source of the raw ingredients (questions)      |
| The **recipe card**      | `Question` model class  | Describes the *shape* of a question so we can recognise one |

The waiter never goes to the supplier directly. The maître d' never cooks. Each role has one job. This is **separation of concerns**, and it's the central idea of MVVM.

### 🗺️ Data Flow (User Action → Network → UI)

```mermaid
flowchart LR
    U([👤 User<br/>opens app]) --> A[MainActivity<br/>onCreate]
    A --> VM[QuizViewModel<br/>created]
    VM --> R[QuizRepository<br/>getQuestionsFromAPI]
    R --> RA[Retrofit<br/>QuestionsAPI]
    RA -->|HTTP GET| API[(PHP /<br/>MySQL<br/>backend)]
    API -->|JSON| RA
    RA -->|Gson parses| R
    R -->|MutableLiveData<br/>setValue| VM
    VM -->|LiveData<br/>changed!| A
    A -->|update views| UI[📱 Screen shows<br/>Question 1]
```

**What this picture is saying:** the request goes *down* through layers (Activity → ViewModel → Repository → Retrofit → server), and the data comes *back up* the same layers. Each layer only knows about the one immediately below it — the Activity has no idea Retrofit exists, and the Repository has no idea an Activity exists.

> **🔑 Key idea:** Data flows down through layers as a *request*. It flows back up as a *notification* via LiveData. This is sometimes called a **unidirectional data flow**.

### 🧩 The "Who Knows Whom" Diagram

```mermaid
classDiagram
    class MainActivity {
        +QuizViewModel quizViewModel
        +ActivityMainBinding binding
        +DisplayFirstQuestion()
        +DisplayNextQuestions()
    }
    class QuizViewModel {
        +LiveData questionListLiveData
        +getQuestionListLiveData()
    }
    class QuizRepository {
        -QuestionsAPI questionsAPI
        +getQuestionsFromAPI() LiveData
    }
    class RetrofitInstance {
        +getRetrofitInstance() Retrofit
    }
    class QuestionsAPI {
        <<interface>>
        +getQuestions() Call
    }
    class Question {
        +String question
        +String option1..4
        +String correctOption
    }
    class QuestionList
    class ResultsActivity {
        +ActivityResultsBinding binding
    }

    MainActivity --> QuizViewModel : creates & observes
    MainActivity ..> ResultsActivity : startActivity()
    QuizViewModel --> QuizRepository : owns
    QuizRepository --> QuestionsAPI : uses
    QuizRepository --> RetrofitInstance : uses
    RetrofitInstance ..> QuestionsAPI : produces impl of
    QuestionsAPI --> QuestionList : returns
    QuestionList "1" *-- "*" Question : contains
```

Notice the **arrows only point one way**. The Repository doesn't know about the ViewModel. The ViewModel doesn't know about the Activity. This means you could change the Activity completely (or even replace it with a Compose screen) and the layers below wouldn't need to change.

### 🤔 Why this architecture? (vs. doing everything in MainActivity)

A naive Android app puts *everything* in `MainActivity` — the network call, the JSON parsing, the UI update. It works for ten minutes, until:

1. **The user rotates the screen.** Android destroys and recreates the Activity. Your in-flight network request is now talking to a dead Activity → crash, or worse, silently lost data.
2. **You want to test the logic.** Good luck — your logic is wrapped inside an Activity that needs the Android framework to even instantiate.
3. **You want to reuse the same data on another screen.** Now you're copy-pasting network code.
4. **Your `MainActivity` is 800 lines** and nobody (including future-you) can find anything.

MVVM fixes all four. The ViewModel survives rotation. The Repository can be unit-tested with no Android dependencies. Multiple Activities can share one ViewModel-shaped piece of logic. And each file stays small enough to read in one sitting.

---

## 3. Project Structure

```
TheQuizApp/
├── app/
│   ├── build.gradle.kts                  ← Lists app dependencies
│   └── src/main/
│       ├── AndroidManifest.xml           ← App's identity card: name, icon, screens, permissions
│       ├── java/com/vineetganti/thequizapp/
│       │   ├── MainActivity.java         ← The quiz screen (controller / view)
│       │   ├── ResultsActivity.java      ← The score screen
│       │   ├── model/
│       │   │   ├── Question.java         ← Shape of one quiz question
│       │   │   └── QuestionList.java     ← A list of Questions (typed alias)
│       │   ├── retrofit/
│       │   │   ├── QuestionsAPI.java     ← Defines what API endpoints exist
│       │   │   └── RetrofitInstance.java ← Configures the HTTP client
│       │   ├── repository/
│       │   │   └── QuizRepository.java   ← Single source of truth for questions
│       │   └── viewmodel/
│       │       └── QuizViewModel.java    ← Holds UI-relevant data, survives rotation
│       └── res/
│           ├── layout/
│           │   ├── activity_main.xml     ← Quiz screen layout
│           │   └── activity_results.xml  ← Results screen layout
│           └── xml/
│               └── network_security_config.xml  ← Allows HTTP to localhost
└── server/
    └── myquizapi.php                     ← The PHP backend (runs separately on your machine)
```

### Quick primer on standard Android folders

- **`java/`** holds your Java (or Kotlin) source files. Subfolders match the package name.
- **`res/`** ("resources") holds *everything that isn't code* — XML layouts, images, strings, colors.
- **`res/layout/`** holds XML files that describe what each screen looks like.
- **`res/xml/`** holds miscellaneous XML config (like the network security config).
- **`AndroidManifest.xml`** is the table of contents Android reads first to know what your app is, what screens it has, and what permissions it wants.

> **💡 Tip:** The package structure (`model`, `retrofit`, `repository`, `viewmodel`) is **just a convention** — Android doesn't care. But following the convention makes your code instantly familiar to other Android devs.

---

## 4. Concept-by-Concept Deep Dives

We'll go through the app **bottom-up** — starting from the foundations (dependencies, layouts, data shapes) and working up to the UI code that ties everything together. This order matters: you can't appreciate `MainActivity` until you know what the ViewModel gives it.

---

### 4.1 Gradle Dependencies — The Shopping List

#### 🧠 The Concept (Plain English)

Before you cook a meal, you make a shopping list. Gradle dependencies are exactly that: a shopping list that tells Android Studio "go to the internet, download these libraries, and make them available to my code."

**Why it exists:** Nobody wants to write a JSON parser, an HTTP client, or a lifecycle manager from scratch. Other people have already done it well. The dependency list lets you borrow their work.

**Real-world examples:** Almost every Android app uses Retrofit (for networking), Glide or Coil (for images), Gson or Moshi (for JSON), and one of Hilt/Koin/Dagger (for dependency injection).

#### 🎨 Visual Aid

```
build.gradle.kts (the shopping list)
        │
        ├── retrofit + converter-gson  ──► HTTP calls + JSON ↔ Java conversion
        ├── gson                       ──► The JSON parser itself
        ├── lifecycle-viewmodel        ──► ViewModel base class
        ├── lifecycle-livedata         ──► LiveData class
        ├── appcompat / material       ──► Backwards-compatible UI widgets
        └── constraintlayout           ──► A powerful, flexible layout
```

#### 💻 How This App Uses It

From `build.gradle.kts`:

```kotlin
val lifecycle_version = "2.10.0"
// ViewModel
implementation("androidx.lifecycle:lifecycle-viewmodel:${lifecycle_version}")
// LiveData
implementation("androidx.lifecycle:lifecycle-livedata:${lifecycle_version}")
// Retrofit
implementation("com.squareup.retrofit2:retrofit:2.11.0")
implementation("com.squareup.retrofit2:converter-gson:2.11.0")
implementation("com.google.code.gson:gson:2.14.0")
```

**The two-line pattern** — `retrofit` + `converter-gson` — is the standard way to wire up Retrofit. The first line is the HTTP client; the second is a plugin that teaches Retrofit how to turn JSON into Java objects using Gson.

Also notice this block in `android { }`:

```kotlin
buildFeatures {
    dataBinding = true
}
```

This isn't a *dependency*, it's a *feature flag*. It tells the Android build system: "When you see a layout file wrapped in `<layout>…</layout>`, please auto-generate a `Binding` class for it." That's how `ActivityMainBinding` magically exists even though you never wrote it.

#### ⚠️ Common Pitfalls

- **Forgetting to sync Gradle.** After editing this file, click "Sync Now" or your IDE won't see the new libraries.
- **Version mismatches between libraries that should be in lockstep.** Lifecycle libraries should all be on the same version (here we use a `lifecycle_version` variable to enforce that — copy this pattern).
- **Forgetting the `converter-gson` line.** You'll get a confusing runtime error about "no converter found for class …" because Retrofit on its own doesn't speak JSON.

---

### 4.2 XML Layouts — The Blueprint of the Screen

#### 🧠 The Concept (Plain English)

An XML layout file is a **blueprint of a screen**. It says "put a title at the top, four radio buttons in the middle, a Next button below them" — but it doesn't say what happens when the user taps anything. That's the Activity's job.

**Why it exists:** Separating the *look* of a screen from the *behavior* of a screen lets designers and developers work in parallel, lets you swap layouts for different screen sizes, and (with Data Binding) lets the system auto-generate boilerplate for you.

**Analogy:** XML layout is to an Activity what a stage set is to a play. The set describes what's on stage; the actors (Activity code) decide what happens during the scene.

#### 🎨 Visual Aid — `activity_main.xml`

```
┌──────────────────────────────────────┐
│                                      │
│             Quiz App                 │  ← textView2 (title)
│                                      │
│        Ready for the Challenge?      │  ← txtQuestion
│                                      │
│   ○ Option 1                         │  ┐
│   ○ Option 2                         │  │ RadioGroup
│   ○ Option 3                         │  │ (radio1..radio4)
│   ○ Option 4                         │  ┘
│                                      │
│              [ Next ]                │  ← btnNext
│                                      │
│         correct                      │  ← txtResult
└──────────────────────────────────────┘
```

#### 💻 How This App Uses It

Two unusual things to notice in `activity_main.xml`:

```xml
<layout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools">

    <androidx.constraintlayout.widget.ConstraintLayout
        ...
```

**The outer `<layout>` tag** is the magic switch for Data Binding. When the build system sees this, it generates an `ActivityMainBinding` class with one field per view that has an `android:id`. Without `<layout>` as the root, you'd have to use `findViewById` everywhere.

**`ConstraintLayout`** is a flexible layout that positions children using "constraints" — rules like "the top of this view is below the bottom of that other view." For example:

```xml
<TextView
    android:id="@+id/txtQuestion"
    ...
    app:layout_constraintTop_toBottomOf="@id/textView2" />
```

This says "place `txtQuestion` directly below `textView2`." This style scales much better than nested LinearLayouts when your UI gets complex.

#### ⚠️ Common Pitfalls

- **Forgetting the `<layout>` wrapper** if you want Data Binding. Without it, `ActivityMainBinding` won't be generated.
- **Setting `textSize="30dp"` instead of `30sp`** (you'll see one of each in this app's XML — `sp` is correct for text because it scales with the user's font size setting; `dp` doesn't).
- **Forgetting `android:id`** on a view you later want to reference from Java. No id → no field in the binding class.

---

### 4.3 The Model (`Question` & `QuestionList`)

#### 🧠 The Concept (Plain English)

A **model class** is a Java class whose only job is to describe the *shape* of some data. It's the "recipe card" from our restaurant analogy. When questions arrive from the server as JSON text, we need a Java equivalent to hold them — that's a model.

**Why it exists:** Once data is inside a typed Java object, your IDE can autocomplete its fields, the compiler can catch typos, and you stop dealing with raw strings everywhere.

**Real-world examples:** A `User` class with `name`, `email`, `avatarUrl`. A `Movie` class with `title`, `year`, `posterUrl`. A `Tweet` class with `text`, `authorHandle`, `createdAt`.

#### 🎨 Visual Aid — JSON to Java

```
JSON from server               ──Gson──►        Java object
─────────────────────                           ────────────────
{                                               Question {
  "question": "2+2?",                             question     = "2+2?"
  "option1":  "3",                                option1      = "3"
  "option2":  "4",                                option2      = "4"
  "option3":  "5",                                option3      = "5"
  "option4":  "6",                                option4      = "6"
  "correct_option": "4"                           correctOption = "4"
}                                               }
```

Note the rename: JSON key `correct_option` → Java field `correctOption`. That's what `@SerializedName` is for.

#### 💻 How This App Uses It

`Question.java` defines one quiz question:

```java
public class Question {

    @SerializedName("question")
    @Expose
    private String question;

    @SerializedName("correct_option")
    @Expose
    private String correctOption;
    // ... option1..option4 also fields
    // ... and a getter/setter for each
}
```

The two annotations on top of each field are the important bits:

- **`@SerializedName("correct_option")`** tells Gson "in the JSON, this field is called `correct_option` — please match it to my Java field `correctOption`." Without this, Gson would look for a JSON key called `correctOption` (camelCase) and fail because PHP returned `correct_option` (snake_case).
- **`@Expose`** is a Gson marker that means "include this field when (de)serializing." It only has an effect if you configure Gson with `excludeFieldsWithoutExposeAnnotation()`. This app doesn't actually do that, so `@Expose` here is harmless but redundant — a common copy-paste artifact.

Then `QuestionList.java`:

```java
public class QuestionList extends ArrayList<Question> {
}
```

This is a **typed alias**: an `ArrayList<Question>` with a friendlier name. It's used because Retrofit needs a concrete `Class` object to deserialize into, and `QuestionList.class` is easier to pass around than `List<Question>` would be with generics.

#### ⚠️ Common Pitfalls

- **Mismatched `@SerializedName` strings.** If your annotation says `"correctoption"` but the JSON has `"correct_option"`, the field will silently be `null`. Always copy-paste the JSON key.
- **Forgetting a no-args constructor.** Gson uses reflection to instantiate your class; if you add a constructor with arguments and don't add a no-args one, Gson breaks.
- **Making fields `private` without getters.** Gson can still set them via reflection, but your Activity code can't read them. Always add getters.

---

### 4.4 The PHP Backend (`myquizapi.php`)

#### 🧠 The Concept (Plain English)

The Android app doesn't store quiz questions itself. It asks a server, and the server returns them as JSON. `myquizapi.php` is that server endpoint: a small script that talks to a MySQL database and prints the results as JSON.

**Why it exists:** Storing questions on a server means you can add, edit, or remove questions without re-shipping the app. Real apps work this way: Instagram doesn't ship every photo in its APK.

#### 🎨 Visual Aid

```
   ┌──────────────┐    GET /quiz/myquizapi.php    ┌─────────────┐
   │ Android app  │ ────────────────────────────► │  Apache /   │
   │ (Retrofit)   │                               │  PHP        │
   │              │ ◄──── [ { "question": ..  } ] │             │
   └──────────────┘         (JSON response)       └──────┬──────┘
                                                         │ SQL
                                                         ▼
                                                  ┌─────────────┐
                                                  │   MySQL     │
                                                  │  my_quiz_db │
                                                  │  math_table │
                                                  └─────────────┘
```

#### 💻 How This App Uses It

Here is the file (with a few bugs called out — see Pitfalls):

```php
<?php
$conn = msqli_connect("localhost", "root", "", "my_quiz_db", "3306");

$stmt = $conn->prepare(
    "SELECT question, option1, option2, option3, option4, correct_option
     FROM math_table"
);
$stmt->execute();
$stmt->bind_result($question, $option1, $option2, $option3, $option4, $correct_option);

$questions_arry = array();
while ($stmt->fetch()) {
    $temp = array();
    $temp['question']       = $question;
    $temp['option1']        = $option1;
    // ... option2..option4
    $temp['correct_option'] = $correct_option;
    array_push($questions_array, $temp);
}

echo json_encode($question_array);
?>
```

**The shape of the output** matches the `Question` model exactly. Each row of the database becomes one JSON object; all the rows become a JSON array. That JSON array is what `QuestionList` corresponds to.

#### ⚠️ Common Pitfalls

The file as-shipped contains **three typos** that will prevent it from running. They're a good "spot the bug" exercise:

1. `msqli_connect` → should be `mysqli_connect`
2. `array_push($questions_array, $temp)` → variable was declared as `$questions_arry` (missing `a`); pick one name and use it consistently
3. `echo json_encode($question_array)` → should be `$questions_array` (no `s` — same naming issue)

Fix these before testing. Also note that this app stores plain-text answers — fine for a learning project, **not** safe for production (the user can intercept the response and see the correct answer).

---

### 4.5 Retrofit API Interface (`QuestionsAPI`)

#### 🧠 The Concept (Plain English)

Retrofit is a library that turns a **Java interface** into a working HTTP client. You describe what your API looks like (using annotations like `@GET`), and Retrofit generates the code that actually makes the network call.

**Analogy:** Imagine ordering at a restaurant by *pointing at a menu* instead of *describing how to cook the meal*. The menu (your interface) lists what you can order; the kitchen (Retrofit) handles the cooking.

**Why it exists:** Without Retrofit, every network call is 30+ lines of `HttpURLConnection`, threading, stream-reading, and JSON-parsing boilerplate. With Retrofit, it's an annotated method signature.

#### 🎨 Visual Aid

```
You write this:                       Retrofit gives you this:
─────────────────                     ─────────────────────────
@GET("myquizapi.php")            ──►  An object with a getQuestions()
Call<QuestionList> getQuestions();    method that:
                                       1. Sends HTTP GET to <base>/myquizapi.php
                                       2. Parses JSON response into QuestionList
                                       3. Hands it to your callback
```

#### 💻 How This App Uses It

```java
public interface QuestionsAPI {
    @GET("myquizapi.php")
    Call<QuestionList> getQuestions();
}
```

That's the entire file. Three things to notice:

1. **It's an `interface`, not a class.** You never write an implementation; Retrofit writes one at runtime.
2. **`@GET("myquizapi.php")`** is a *relative* URL. The full URL is `baseUrl + "myquizapi.php"`, where `baseUrl` is set in `RetrofitInstance`. This makes it easy to switch between dev and production servers — just change one place.
3. **`Call<QuestionList>`** is Retrofit's "I haven't run yet" object. You call `.enqueue(...)` on it later to actually fire the request. (Coroutine-based code uses `suspend` functions instead of `Call`, but this app uses the classic style.)

#### ⚠️ Common Pitfalls

- **Putting the full URL in `@GET`.** Use just the path. If you ever need an absolute URL, prefix it with a leading slash and Retrofit will respect that.
- **Forgetting the trailing slash on the `baseUrl`.** `"http://10.0.2.2/quiz/"` works; `"http://10.0.2.2/quiz"` will silently strip the last path segment when combined with relative URLs.
- **Trying to call the method on the main thread synchronously.** `Call.execute()` blocks; `Call.enqueue()` runs on a background thread. Use `enqueue` (as this app does) for UI work.

---

### 4.6 Retrofit Instance (`RetrofitInstance`)

#### 🧠 The Concept (Plain English)

`RetrofitInstance` is the factory that builds a configured `Retrofit` object. The `Retrofit` object itself is the "delivery service" — it knows the base URL, knows how to convert JSON, and can spawn implementations of any interface (like `QuestionsAPI`).

**Why it exists:** You want one Retrofit instance per app, configured once, used everywhere. This class is *almost* a singleton — see Pitfalls.

#### 💻 How This App Uses It

```java
public class RetrofitInstance {
    String baseUrl = "http://10.0.2.2/quiz/";

    public Retrofit getRetrofitInstance() {
        return new Retrofit.Builder()
            .baseUrl(baseUrl)
            .addConverterFactory(GsonConverterFactory.create())
            .build();
    }
}
```

Three lines of configuration:

- **`.baseUrl(...)`** — every relative URL in `QuestionsAPI` is appended to this.
- **`.addConverterFactory(GsonConverterFactory.create())`** — "use Gson to convert between JSON and Java objects." This is what makes `Call<QuestionList>` actually work.
- **`.build()`** — produce the final `Retrofit` object.

Why **`http://10.0.2.2`**? This is a magic IP that the Android emulator exposes to refer to **the host machine's `localhost`**. From inside the emulator, `127.0.0.1` would mean the emulator itself; `10.0.2.2` reaches out to your laptop. (On a physical device you'd need your laptop's LAN IP instead, like `192.168.1.42`.)

#### ⚠️ Common Pitfalls

- **Creating a new Retrofit instance on every call.** This works but wastes resources. In a bigger app you'd make this a singleton (`private static Retrofit INSTANCE;`) or use a dependency injection framework. The repository here calls `new RetrofitInstance()` once in its constructor, so it's not catastrophic.
- **Using `http://localhost` from the emulator.** It won't work. Use `10.0.2.2`.
- **Using `http://` URLs on Android 9+.** By default, cleartext HTTP is blocked. The fix is in `network_security_config.xml` — covered later.

---

### 4.7 The Repository (`QuizRepository`)

#### 🧠 The Concept (Plain English)

A **Repository** is the only place in your app that knows where data comes from. The ViewModel asks the Repository for questions, and the Repository decides: "fetch from the network? load from a local database? return a cached result?" The ViewModel doesn't care.

**Analogy:** The Repository is the **head chef** in our restaurant. The maître d' (ViewModel) says "I need questions." The head chef decides whether to grab them from the fridge (cache), the pantry (local DB), or order from the supplier (API). The maître d' just gets the dish.

**Why it exists:** This is the **single source of truth** principle. If you want to add offline support, caching, or multiple data sources later, you change *one file* — the Repository — and the rest of the app keeps working unchanged.

#### 🎨 Visual Aid

```
                 ┌────────────────┐
   ViewModel ───►│   Repository   │── ?
                 └───────┬────────┘    \
                         │              ├──► Network (this app)
                         │              ├──► Local cache
                         │              └──► Database
                         ▼
                  Single LiveData
                  with the result
```

#### 💻 How This App Uses It

```java
public class QuizRepository {
    private QuestionsAPI questionsAPI;

    public QuizRepository() {
        this.questionsAPI = new RetrofitInstance()
                .getRetrofitInstance()
                .create(QuestionsAPI.class);
    }

    public LiveData<QuestionList> getQuestionsFromAPI() {
        MutableLiveData<QuestionList> data = new MutableLiveData<>();

        Call<QuestionList> response = questionsAPI.getQuestions();

        response.enqueue(new Callback<QuestionList>() {
            @Override
            public void onResponse(Call<QuestionList> call, Response<QuestionList> response) {
                QuestionList list = response.body();
                data.setValue(list);
            }

            @Override
            public void onFailure(Call<QuestionList> call, Throwable throwable) {
                // (empty for now)
            }
        });
        return data;
    }
}
```

**The pattern to learn here:** create an empty `MutableLiveData`, return it *immediately*, then fill it in later when the network responds. This is asynchronous programming. The method returns *before* the network call finishes. The caller gets back a "promise-shaped" object (`LiveData`) that will *eventually* be filled with data, and they listen for that filling-in to happen.

The two-line trick:

```java
MutableLiveData<QuestionList> data = new MutableLiveData<>();
// ... later, inside the callback:
data.setValue(list);
```

`MutableLiveData` is the writable kind. The method returns it *as `LiveData`* (the read-only interface), so callers can subscribe but can't modify it. This is good encapsulation.

#### ⚠️ Common Pitfalls

- **The empty `onFailure` is a real bug.** If the network call fails, the LiveData is never updated, and the UI sits there forever showing "Ready for the Challenge?" Always at least log the error, ideally push an error state into a second LiveData. (See Suggested Enhancements §7.)
- **Calling `data.setValue` from a background thread** will throw. Inside Retrofit's `enqueue` callbacks you're already on the main thread, so it's fine here — but if you switch to coroutines or RxJava, use `postValue` instead.
- **Returning a *new* LiveData every time `getQuestionsFromAPI` is called.** The ViewModel here calls it once in its constructor (good), but if a buggy caller called it twice they'd get two separate LiveDatas. A more robust pattern caches the LiveData inside the Repository.

---

### 4.8 LiveData — The Observable Mailbox

#### 🧠 The Concept (Plain English)

**LiveData is a mailbox.** You drop a letter in it (`setValue`) and anyone who has subscribed (`observe`) is notified immediately. There are two superpowers compared to a regular variable:

1. **Lifecycle awareness.** If the subscriber (your Activity) is in the background or destroyed, LiveData *quietly skips* them. No crash, no memory leak. When they come back, they automatically get the latest value.
2. **Stickiness.** A new subscriber instantly gets the most recent value, even if it was set before they subscribed.

**Why it exists:** Before LiveData, hooking up "tell my Activity when the data changes" required manual listener registration *and* manual unregistration in `onDestroy`. Forget the unregister → memory leak. Forget to handle the case where the Activity is rotating → crash. LiveData makes both impossible.

#### 🎨 Visual Aid — Lifecycle awareness

```
Time   ─►   t=0           t=1           t=2          t=3
            Activity      User          Network       Activity
            STARTED       rotates       responds      RESUMED
                          (DESTROYED)                 again

LiveData   subscribed     (subscriber   setValue       new subscriber
state                     auto-removed) (no crash,     receives value
                                        no observer
                                        called)
```

#### 💻 How This App Uses It

LiveData flows through three files in this app. Here's the chain:

```java
// QuizRepository — produces LiveData
public LiveData<QuestionList> getQuestionsFromAPI() {
    MutableLiveData<QuestionList> data = new MutableLiveData<>();
    // ... fills `data` async ...
    return data;
}

// QuizViewModel — holds and exposes it
public QuizViewModel() {
    questionListLiveData = repository.getQuestionsFromAPI();
}
public LiveData<QuestionList> getQuestionListLiveData() {
    return questionListLiveData;
}

// MainActivity — subscribes to it
quizViewModel.getQuestionListLiveData().observe(this, new Observer<QuestionList>() {
    @Override
    public void onChanged(QuestionList questions) {
        // update UI with `questions`
    }
});
```

The `this` passed to `observe(this, …)` is the **LifecycleOwner** — it's how LiveData knows whether the Activity is alive. `AppCompatActivity` implements `LifecycleOwner` for you, so you can just pass `this`.

> **🔑 Key idea:** The ViewModel *doesn't push* data to the Activity. The Activity *pulls* it by subscribing. This inversion is what makes rotation safe.

#### ⚠️ Common Pitfalls

- **Calling `setValue` from a background thread** throws an `IllegalStateException`. Use `postValue` for background threads.
- **Returning `MutableLiveData` from a public method.** Callers can then mutate your data from anywhere. Expose `LiveData` (the read-only interface) and keep `MutableLiveData` private.
- **Observing in `onCreate` versus `onCreateView` (for Fragments).** With Fragments, use `viewLifecycleOwner` instead of `this` — there's a subtle bug where the Fragment outlives its view and you can get phantom updates.

---

### 4.9 The ViewModel (`QuizViewModel`)

#### 🧠 The Concept (Plain English)

A **ViewModel** is a piece of state that *belongs to a screen but outlives the screen's recreations*. When the user rotates their phone, Android destroys and rebuilds your `MainActivity`, but the *same* `QuizViewModel` instance is handed back to the new Activity. Your network results aren't lost.

**Analogy:** Think of a hotel concierge. Guests come and go, but the concierge stays in place and remembers things on their behalf. Same idea — the Activity is the guest, the ViewModel is the concierge.

**Why it exists:** Before ViewModel, you had to manually save state in `onSaveInstanceState`, restore it in `onCreate`, and somehow re-attach to ongoing network calls. Most apps just didn't bother and lost data on rotation. ViewModel makes survival the default.

#### 🎨 Visual Aid

```
Time ─►       t=0                t=1               t=2
              MainActivity #1    user rotates      MainActivity #2
              created            screen            created
                                                   (Android creates
                                                    NEW Activity)

ViewModel:    created            UNTOUCHED         RETURNED (same
              new instance       (Android keeps    instance) to #2
                                  it alive)

Network:      starts call        in flight         delivers to ViewModel
                                                   ──► to LiveData
                                                   ──► to MainActivity #2 ✓
```

#### 💻 How This App Uses It

The entire `QuizViewModel` is tiny:

```java
public class QuizViewModel extends ViewModel {
    QuizRepository repository = new QuizRepository();

    LiveData<QuestionList> questionListLiveData;

    public QuizViewModel() {
        questionListLiveData = repository.getQuestionsFromAPI();
    }

    public LiveData<QuestionList> getQuestionListLiveData() {
        return questionListLiveData;
    }
}
```

What's happening:

1. **Extends `ViewModel`.** Required, so Android knows to treat this specially.
2. **Triggers the network call in the constructor.** Because the ViewModel is only constructed *once per screen lifetime* (not once per rotation), this call only happens once even if the user rotates ten times. ✅
3. **Stores the resulting LiveData as a field.** Multiple Activity instances can subscribe to the same LiveData and get the same data.

And in `MainActivity`:

```java
quizViewModel = new ViewModelProvider(this).get(QuizViewModel.class);
```

`ViewModelProvider` is the factory. The `this` (the Activity) is the *scope* — "give me the QuizViewModel that's associated with this screen." If one exists from before the rotation, return it; otherwise create a new one.

> **🤔 Why?:** Why does the ViewModel construct its own `QuizRepository`? It's a small project, so it's fine — but in larger apps you'd inject the Repository (see Suggested Enhancements). Constructing dependencies inside makes the class harder to unit-test.

#### ⚠️ Common Pitfalls

- **Holding an Activity, Context, or View reference in your ViewModel.** This is *the* classic ViewModel memory leak — the ViewModel survives rotation, so if it holds the old Activity, the old Activity can't be garbage-collected. Never store views or contexts in a ViewModel.
- **Calling `new QuizViewModel()` directly.** Always go through `ViewModelProvider`, otherwise you lose the rotation-survival benefit.
- **Putting too much in one ViewModel.** If your screen has multiple unrelated sections, consider multiple smaller ViewModels.

---

### 4.10 Data Binding — Gluing XML to Java

#### 🧠 The Concept (Plain English)

Data Binding generates a class for each layout XML file that gives you typed, autocomplete-friendly references to every view that has an `android:id`. Instead of:

```java
TextView txtQuestion = (TextView) findViewById(R.id.txtQuestion);
RadioButton radio1   = (RadioButton) findViewById(R.id.radio1);
// ... ad nauseam
```

You write:

```java
binding.txtQuestion.setText("…");
binding.radio1.setText("…");
```

**Why it exists:** Less boilerplate, no casting, and `findViewById`-returning-null bugs become compile errors instead of runtime crashes.

#### 🎨 Visual Aid

```
activity_main.xml                  Auto-generated
─────────────────                  ─────────────────────────
<layout>                           class ActivityMainBinding {
  <TextView                          TextView  textView2;
     android:id="@+id/textView2"     TextView  txtQuestion;
     ... />                          RadioGroup radioGroup;
                                     RadioButton radio1;
  <RadioGroup ...>                   RadioButton radio2;
    <RadioButton                     RadioButton radio3;
       android:id="@+id/radio1"/>    RadioButton radio4;
    ...                              Button     btnNext;
  </RadioGroup>                      TextView   txtResult;
  ...                              }
</layout>
```

#### 💻 How This App Uses It

In `MainActivity`:

```java
ActivityMainBinding binding;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);  // ← see Pitfalls

    binding = DataBindingUtil.setContentView(this, R.layout.activity_main);

    // Now use:
    binding.txtQuestion.setText("Question 1: ...");
    binding.btnNext.setOnClickListener(v -> DisplayNextQuestions());
}
```

`DataBindingUtil.setContentView` does two things: inflates the layout *and* returns the generated `ActivityMainBinding` instance.

#### ⚠️ Common Pitfalls

- **Calling `setContentView` twice** (once with a plain layout id, once with `DataBindingUtil`). This app does this — `setContentView(R.layout.activity_main)` immediately followed by `DataBindingUtil.setContentView(this, R.layout.activity_main)`. The first call is redundant and can be deleted. It's harmless because the second call replaces the content view, but it's confusing.
- **Forgetting the `<layout>` root tag.** No `<layout>` → no binding class generated → compile error.
- **Mistyping the generated class name.** It's the layout filename in PascalCase + "Binding". `activity_main.xml` → `ActivityMainBinding`. `activity_results.xml` → `ActivityResultsBinding`.

---

### 4.11 The Manifest & Network Security Config

#### 🧠 The Concept (Plain English)

**`AndroidManifest.xml`** is your app's identity card. It lists every screen (Activity) the app has, what permissions the app needs, and global settings like the app icon and theme.

**`network_security_config.xml`** is a fine-grained policy file: "which servers is this app allowed to talk to, and over which protocols (HTTP vs HTTPS)?"

**Why it exists:** Android needs to know about your screens to be able to launch them. And since Android 9, **plaintext HTTP is blocked by default** to protect users from network snooping. You have to *explicitly* opt back in if you really need it (like for `10.0.2.2` during development).

#### 💻 How This App Uses It

`AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />

<application
    android:networkSecurityConfig="@xml/network_security_config"
    ...>
    <activity android:name=".ResultsActivity"
              android:exported="false" />
    <activity android:name=".MainActivity"
              android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
</application>
```

- **`<uses-permission ... INTERNET />`** — required to make any network call. Forget this, and Retrofit fails silently.
- **`<intent-filter>` on `MainActivity`** with `MAIN` + `LAUNCHER` — this is what makes `MainActivity` the screen that opens when you tap the app icon.
- **`android:exported="true"` vs `"false"`** — `MainActivity` is exported (other apps can launch it via Intent) because it's the launcher. `ResultsActivity` is not exported (only your own app can open it).
- **`android:networkSecurityConfig="@xml/network_security_config"`** — points at the policy file.

`network_security_config.xml`:

```xml
<network-security-config>
    <base-config cleartextTrafficPermitted="true">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
</network-security-config>
```

`cleartextTrafficPermitted="true"` is what makes `http://10.0.2.2/...` work. Without this line, your network call throws `CleartextNotPermittedException`.

#### ⚠️ Common Pitfalls

- **Shipping `cleartextTrafficPermitted="true"` to production.** It's a *development-only* setting. For production, scope it to specific domains: `<domain-config>` with `<domain>your-dev-server.example.com</domain>`.
- **Forgetting the `INTERNET` permission** and getting confusing "unable to resolve host" errors that look like DNS problems but are really permission denials.
- **Missing `<intent-filter>` on the launcher Activity.** Your app installs but doesn't appear in the app drawer.

---

### 4.12 MainActivity — The Conductor

#### 🧠 The Concept (Plain English)

`MainActivity` is the **conductor of the orchestra**. It doesn't play any instrument itself (no networking, no business logic), but it tells everyone when to start, when to stop, and reacts to the music produced.

In our app it does just four things:

1. Sets up the layout (Data Binding)
2. Gets a ViewModel
3. Subscribes to the ViewModel's LiveData
4. Reacts to user taps (Next button, radio buttons)

#### 🎨 Visual Aid — onCreate sequence

```
onCreate
  │
  ├── setContentView(activity_main)
  ├── DataBindingUtil.setContentView(...) ──► binding
  ├── reset score counters (result, totalQuestions, i)
  ├── ViewModelProvider(this).get(QuizViewModel.class) ──► quizViewModel
  ├── DisplayFirstQuestion()
  │     └── quizViewModel.getQuestionListLiveData().observe(this, observer)
  │            │
  │            └── (later, when LiveData fires)
  │                  └── populate binding.txtQuestion / radio1..4
  └── binding.btnNext.setOnClickListener(...)
        └── DisplayNextQuestions()  ← runs on each tap
```

#### 💻 How This App Uses It

Three important code chunks. First, **wiring up**:

```java
binding = DataBindingUtil.setContentView(this, R.layout.activity_main);

result = 0;
totalQuestions = 0;

quizViewModel = new ViewModelProvider(this).get(QuizViewModel.class);

DisplayFirstQuestion();

binding.btnNext.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        DisplayNextQuestions();
    }
});
```

Why are `result` and `totalQuestions` reset here? Because they're declared `static`:

```java
static int result = 0;
static int totalQuestions = 0;
```

Static fields belong to the class, not an instance. They survive even when you `finish()` the Activity. That's how `ResultsActivity` later reads `MainActivity.result`. The downside: if you don't reset them at the start, the next round of the quiz starts with the previous round's score.

> **🔑 Key idea:** Using `static` fields to pass data between Activities is a *hack*. The proper way is to put values into an `Intent` with `putExtra()` and read them with `getIntExtra()` in the next Activity. See Suggested Enhancements §7.

Second, **subscribing to the data**:

```java
public void DisplayFirstQuestion() {
    quizViewModel.getQuestionListLiveData().observe(this, new Observer<QuestionList>() {
        @Override
        public void onChanged(QuestionList questions) {
            questionList = questions;

            binding.txtQuestion.setText("Question 1: " + questions.get(0).getQuestion());
            binding.radio1.setText(questions.get(0).getOption1());
            // ... radio2..4
        }
    });
}
```

`onChanged` runs every time the LiveData's value changes. Because the LiveData starts empty and is filled exactly once (when the network responds), this fires exactly once for the first question. The list is stashed in `questionList` so subsequent question changes (driven by the Next button) can read from it without re-subscribing.

Third, **moving to the next question** — `DisplayNextQuestions()`:

```java
// Direct the user to the Results activity
if (binding.btnNext.getText().equals("Finish")) {
    Intent i = new Intent(MainActivity.this, ResultsActivity.class);
    startActivity(i);
    finish();
}

int selectedOption = binding.radioGroup.getCheckedRadioButtonId();
if (selectedOption != -1) {
    RadioButton radioButton = findViewById(selectedOption);

    if ((questionList.size() - i) > 0) {
        totalQuestions = questionList.size();

        if (radioButton.getText().toString()
            .equals(questionList.get(i).getCorrectOption())) {
            result++;
            binding.txtResult.setText("Correct Answers: " + result);
        }

        if (i == 0) { i++; }

        binding.txtQuestion.setText("Question " + (i + 1) + " : " + questionList.get(i).getQuestion());
        binding.radio1.setText(questionList.get(i).getOption1());
        // ... radio2..4

        if (i == (questionList.size() - 1)) {
            binding.btnNext.setText("Finish");
        }
        binding.radioGroup.clearCheck();
        i++;
    } else {
        // ... handle the very last answer
    }
} else {
    Toast.makeText(this, "You need to make a selection", Toast.LENGTH_SHORT).show();
}
```

The logic is, in plain English:

1. If the button now says "Finish", jump to the Results screen.
2. Otherwise: did the user pick something? If not, show a Toast.
3. If yes: was their pick correct? If so, bump `result`. Update the score display.
4. Display the *next* question's text and options.
5. If this is the last question, change the button text to "Finish".
6. Clear the radio selection and increment `i`.

> **⚠️ Warning:** This method has some quirks. The first call increments `i` from 0 *twice* (the `if (i == 0) i++;` line plus the `i++;` at the end), which skips question 1's text but is what makes the math work out — easy to break by accident. The state machine is fragile. The Suggested Enhancements section proposes a clean refactor.

#### ⚠️ Common Pitfalls

- **Static fields as state-sharing mechanism** — fragile and leaky. Use Intent extras or a shared ViewModel.
- **Indexing arithmetic off by one** — this is exactly why we should let the ViewModel hold the "current index" instead of the Activity.
- **Holding the `questionList` as an Activity field** — if rotation happens before the user has tapped through some questions, the field is repopulated but `i` is reset, restarting the quiz.

---

### 4.13 ResultsActivity — The Encore

#### 🧠 The Concept (Plain English)

The Results screen is a stripped-down Activity that does one thing: shows your score. It reads the score from `MainActivity`'s static fields and renders them.

#### 💻 How This App Uses It

```java
public class ResultsActivity extends AppCompatActivity {
    ActivityResultsBinding binding;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        binding = DataBindingUtil.setContentView(this, R.layout.activity_results);
        binding.txtAnswer.setText("Your Score is : "
            + MainActivity.result
            + "/" + MainActivity.totalQuestions);

        binding.btnBack.setOnClickListener(v -> {
            Intent intent = new Intent(ResultsActivity.this, MainActivity.class);
            startActivity(intent);
        });
    }
}
```

It demonstrates two patterns we've already seen — Data Binding and Intents for navigation — plus the static-field anti-pattern.

When the user taps "Back", we launch a *new* `MainActivity`. Because the old one already called `finish()` before starting Results, this works fine. (But notice we don't `finish()` Results before starting Main — so after multiple rounds the back stack grows. Add `finish()` after `startActivity(intent)` to fix this.)

#### ⚠️ Common Pitfalls

- **Forgetting to finish the previous Activity** when navigating "back" via a new Intent — fills the back stack.
- **Reading from stale statics** if the user navigates to Results without going through the quiz path that resets them.

---

## 5. End-to-End Walkthrough

Now we have all the pieces. Let's trace what happens, in order, when a user opens the app and answers the first question.

### 🎬 The Sequence Diagram

```mermaid
sequenceDiagram
    actor U as User
    participant A as MainActivity
    participant VM as QuizViewModel
    participant R as QuizRepository
    participant RT as Retrofit /<br/>QuestionsAPI
    participant S as PHP/MySQL<br/>(10.0.2.2)

    U->>A: taps app icon
    A->>A: onCreate()<br/>setContentView + Data Binding
    A->>VM: ViewModelProvider.get(QuizViewModel)
    Note over VM: ViewModel is constructed<br/>(only on first launch)
    VM->>R: getQuestionsFromAPI()
    R->>R: creates empty MutableLiveData
    R->>RT: questionsAPI.getQuestions().enqueue(...)
    R-->>VM: returns LiveData (empty for now)
    VM-->>A: returns LiveData
    A->>A: observe(this, observer)
    Note over A: UI shows<br/>"Ready for the Challenge?"<br/>(no data yet)

    RT->>S: HTTP GET /quiz/myquizapi.php
    S->>S: SELECT * FROM math_table
    S-->>RT: JSON response
    RT->>RT: Gson parses JSON ──► QuestionList
    RT-->>R: onResponse(call, response)
    R->>R: data.setValue(list)
    Note over R: LiveData now has a value!

    R-->>VM: (LiveData internally fires)
    VM-->>A: observer.onChanged(questions)
    A->>A: binding.txtQuestion.setText(...)<br/>binding.radio1..4.setText(...)
    A-->>U: 📱 Question 1 visible

    U->>A: taps a radio button
    U->>A: taps "Next"
    A->>A: DisplayNextQuestions()
    A->>A: checks correctness,<br/>increments score,<br/>renders question 2
    A-->>U: 📱 Question 2 visible
```

### 📖 The Narrative

**T+0 ms — Tap.** The user taps the app icon on their home screen. Android reads `AndroidManifest.xml`, sees that `MainActivity` has the launcher intent filter, and creates an instance of it.

**T+10 ms — `onCreate` runs.** The Activity inflates `activity_main.xml` via Data Binding (recall §4.10), giving us `binding` — a typed handle to every view on the screen. The user sees the title, the placeholder "Ready for the Challenge?", four empty radio buttons, and a "Next" button.

**T+15 ms — ViewModel materialized.** `ViewModelProvider(this).get(QuizViewModel.class)` either returns a previously created instance (on rotation) or constructs a new one. On first launch it's new, which means the `QuizViewModel` constructor runs:

```java
public QuizViewModel() {
    questionListLiveData = repository.getQuestionsFromAPI();
}
```

This synchronously builds the Repository and *kicks off* the network call, but doesn't wait for it. The constructor returns immediately with `questionListLiveData` pointing at an empty `MutableLiveData`.

**T+20 ms — Subscription set up.** `MainActivity.DisplayFirstQuestion()` calls `.observe(this, observer)` on the LiveData. Because the LiveData currently has no value, `onChanged` does *not* fire yet. The UI still shows the placeholder text. The Activity is now in a waiting state.

**T+25 ms — Network call leaves the device.** Retrofit, on a background thread, opens an HTTP connection to `10.0.2.2:80` and sends `GET /quiz/myquizapi.php`. The Android emulator routes `10.0.2.2` to the host machine's `localhost`, where Apache and PHP are running.

**T+50 ms — Server responds.** PHP runs the SQL query, packages each row into an associative array, and `echo`s a JSON array. Apache sends it back as the HTTP response body.

**T+60 ms — Gson parses the response.** Retrofit reads the JSON and, thanks to `GsonConverterFactory`, converts the JSON array into a `QuestionList` (which is an `ArrayList<Question>`). The `@SerializedName` annotations on `Question` ensure that JSON keys like `correct_option` are mapped to the right Java field.

**T+62 ms — Callback fires on main thread.** Retrofit's `onResponse` runs on the main thread (this is `enqueue`'s default). The Repository calls `data.setValue(list)`. The LiveData now has a value.

**T+63 ms — LiveData notifies its observer.** Because `MainActivity` is `STARTED`/`RESUMED`, LiveData wakes up our observer. The `onChanged(QuestionList questions)` method runs and pushes the first question's text + four options into the views via the binding. The user sees question 1.

**T+ several seconds — User reads, picks, taps Next.** `DisplayNextQuestions()` runs (§4.12). It checks whether the selected option matches `questions.get(i).getCorrectOption()`, increments `result` if so, and then renders question `i+1`. The score TextView updates. Repeat.

**T+ end of quiz — Finish.** When `i == questionList.size() - 1`, the Next button's text becomes "Finish". The next tap launches `ResultsActivity` via an Intent and calls `finish()` on `MainActivity`. `ResultsActivity` reads `MainActivity.result` and `MainActivity.totalQuestions` (the static fields), renders them, and waits for the user to tap "Back" to start over.

> **🔑 Key idea to take away:** Look how much of this happens *because of subscriptions*, not direct calls. The Activity never *asks* "is the data ready yet?" — it just waits for the LiveData to ring its bell. That's reactive programming in a nutshell.

---

## 6. Glossary

| Term | One-sentence definition |
|---|---|
| **Activity** | A single screen of an Android app; one of Android's four "components." |
| **AndroidManifest.xml** | The XML file that lists your app's screens, permissions, and global settings — Android reads it first. |
| **Anonymous inner class** | An unnamed class defined inline, often used (as in this app) to implement listener interfaces like `Observer` or `OnClickListener`. |
| **API (Application Programming Interface)** | A contract describing how two pieces of software talk; here, the HTTP endpoints the app calls. |
| **Base URL** | The shared prefix of all of an app's API URLs, set once in `RetrofitInstance`. |
| **Callback** | A function passed into another function to be invoked when something finishes (e.g., a network response). |
| **Cleartext traffic** | HTTP (unencrypted) — blocked by default on Android 9+. |
| **ConstraintLayout** | A flexible Android layout that positions children using rule-based constraints. |
| **Context** | An object that gives access to system services (themes, resources, starting Activities); usually an Activity or Application. |
| **Data Binding** | An Android feature that auto-generates a class to give typed access to every view in an XML layout. |
| **Dependency** | A library your app borrows; listed in `build.gradle.kts`. |
| **Emulator** | A virtual Android device running on your computer for development. |
| **Endpoint** | A specific URL on a server that returns data, e.g., `/quiz/myquizapi.php`. |
| **Generics** | Java syntax like `LiveData<QuestionList>` that lets a class be parameterized by a type. |
| **Gson** | Google's library for converting between JSON text and Java objects. |
| **HTTP** | The protocol web browsers and most apps use to fetch data from servers. |
| **Intent** | A messaging object used to start an Activity or pass data between Activities. |
| **Intent filter** | A declaration in `AndroidManifest.xml` that says "this Activity can be launched by intents matching X." |
| **JSON (JavaScript Object Notation)** | A lightweight text format for structured data, the lingua franca of web APIs. |
| **Layout** | An XML file describing the visual structure of a screen. |
| **Lifecycle** | The sequence of states an Android component goes through (`CREATED`, `STARTED`, `RESUMED`, `PAUSED`, `STOPPED`, `DESTROYED`). |
| **LifecycleOwner** | Any class (like an Activity) that has a lifecycle LiveData can subscribe to. |
| **LiveData** | An observable, lifecycle-aware data holder that notifies subscribers when its value changes. |
| **Manifest** | Short for `AndroidManifest.xml`. |
| **Memory leak** | When an object can't be garbage-collected because something is still holding a reference to it. |
| **Model** | A class describing the shape of some data (e.g., `Question`). |
| **MutableLiveData** | The writable variant of LiveData; usually kept private inside repositories/ViewModels. |
| **MVVM (Model-View-ViewModel)** | An architecture pattern that splits an app into three layers: data (Model), screen (View), and a coordinator that exposes UI state (ViewModel). |
| **Observer** | A callback subscribed to a LiveData; fires whenever the LiveData's value changes. |
| **PHP** | A server-side scripting language; used here for the backend. |
| **RadioGroup / RadioButton** | A set of buttons where only one can be selected at a time. |
| **Repository** | A class that abstracts data sources (network, database, cache) behind one API. |
| **Retrofit** | A library that turns annotated Java interfaces into a working HTTP client. |
| **Separation of concerns** | The design principle of giving each module exactly one responsibility. |
| **Serialization** | The process of converting a Java object into a transportable format (here, JSON). |
| **Single source of truth** | The principle that there should be exactly one place in your code that owns a given piece of data. |
| **Singleton** | An object of which only one instance exists app-wide. |
| **Static field** | A class-level field (not per-instance); used in this app to share `result` and `totalQuestions` between Activities. |
| **Toast** | A short pop-up message that appears briefly and dismisses itself. |
| **View** | Any UI element (TextView, Button, RadioButton, …). |
| **ViewModel** | A lifecycle-aware class that holds UI state and survives Activity recreation (like rotation). |
| **ViewModelProvider** | The factory that creates or retrieves ViewModels scoped to a given Activity/Fragment. |
| **XML** | Extensible Markup Language — the format used for Android layouts and manifests. |

---

## 7. Suggested Enhancements

Each suggestion lists **what it adds, files that change, and concepts to learn.**

### 🟢 Beginner additions

#### Pass score via Intent extras instead of static fields
- **What it adds:** Removes a code smell; teaches the idiomatic way to pass data between Activities.
- **Files that change:** `MainActivity.java`, `ResultsActivity.java`.
- **What you'll learn:** `Intent.putExtra` / `getIntExtra`, Activity-to-Activity communication.
- **How:** In `MainActivity.DisplayNextQuestions`, replace the `static` fields with:
  ```java
  Intent i = new Intent(this, ResultsActivity.class);
  i.putExtra("score", result);
  i.putExtra("total", questionList.size());
  startActivity(i);
  ```
  Then in `ResultsActivity.onCreate`, read with `getIntent().getIntExtra("score", 0)`.

#### Fix the PHP typos
- **What it adds:** The backend will actually run.
- **Files that change:** `myquizapi.php` only.
- **What you'll learn:** Reading PHP error logs, the `mysqli` API.
- **How:** Apply the three fixes from §4.4.

#### Add a loading spinner
- **What it adds:** The user knows the app is working while questions are being fetched.
- **Files that change:** `activity_main.xml` (add a `ProgressBar`), `MainActivity.java`.
- **What you'll learn:** Conditional view visibility, UX feedback patterns.
- **How:** Show the spinner on launch; hide it inside the `onChanged` observer.

#### Handle the empty `onFailure` in QuizRepository
- **What it adds:** The app no longer silently hangs if the server is down.
- **Files that change:** `QuizRepository.java`, `MainActivity.java`.
- **What you'll learn:** Error states, sealed result types.
- **How:** Add a `MutableLiveData<String> errorLiveData` to the Repository, push an error message on `onFailure`, observe it in the Activity and show a Toast.

### 🟡 Intermediate additions

#### Move quiz state (current index, score) into the ViewModel
- **What it adds:** The quiz survives rotation. Currently, rotating mid-quiz restarts you at question 1.
- **Files that change:** `QuizViewModel.java`, `MainActivity.java`.
- **What you'll learn:** Why ViewModel exists in the first place; how to model UI state.
- **How:** Move `i`, `result`, `totalQuestions` into `QuizViewModel` as fields. Expose them via methods (or LiveData). The Activity becomes a thin renderer.

#### Add Room for offline caching
- **What it adds:** Cached questions when offline; faster startup.
- **Files that change:** New `QuestionEntity`, `QuestionDao`, `QuizDatabase`; update `QuizRepository`.
- **What you'll learn:** Room ORM, `@Entity`, `@Dao`, single-source-of-truth caching pattern.
- **How:** Repository writes API responses to Room, reads from Room as the LiveData source.

#### Migrate from `Call` to coroutines (and to Kotlin)
- **What it adds:** Cleaner code, no callback pyramid, structured concurrency.
- **Files that change:** Almost everything.
- **What you'll learn:** Kotlin, coroutines, `suspend` functions, `viewModelScope`.
- **How:** Change `QuestionsAPI.getQuestions()` to `suspend fun getQuestions(): QuestionList`; use `viewModelScope.launch` in the ViewModel.

#### Replace radio-button layout with a RecyclerView of question cards
- **What it adds:** Smoother UX, scrollable history of answered questions.
- **Files that change:** `activity_main.xml`, new `item_question.xml`, new `QuestionAdapter`, `MainActivity`.
- **What you'll learn:** RecyclerView, ViewHolder pattern, ListAdapter + DiffUtil.

### 🔴 Advanced additions

#### Migrate to Jetpack Compose
- **What it adds:** Modern declarative UI; less boilerplate; better state management.
- **Files that change:** Everything in `res/layout/` deleted; new `@Composable` functions; `MainActivity` becomes a thin `ComponentActivity`.
- **What you'll learn:** Compose, `remember`, `collectAsState`, recomposition.

#### Add Hilt for dependency injection
- **What it adds:** `QuizRepository` and `QuestionsAPI` are *injected* instead of constructed; classes become trivially unit-testable.
- **Files that change:** `build.gradle.kts` (Hilt plugin/deps), new `@Module` classes, every file that does `new SomeClass()`.
- **What you'll learn:** What DI is (the "menu vs. cook from scratch" analogy: with DI you order from a menu of pre-built objects; without it, every class cooks its own dependencies from scratch), `@Inject`, `@Provides`, scoping.

#### Multi-module architecture
- **What it adds:** Faster builds; enforced layer boundaries (the `:data` module physically cannot import from `:ui`).
- **Files that change:** Project structure splits into `app/`, `:data`, `:domain`, `:ui` modules.
- **What you'll learn:** Gradle modules, clean architecture, `api` vs `implementation` dependencies.

#### Add HTTPS + a real domain in production
- **What it adds:** Encrypted traffic, future-proof against Android's HTTP restrictions.
- **Files that change:** `network_security_config.xml`, `RetrofitInstance`, server setup (Let's Encrypt cert).
- **What you'll learn:** TLS, certificate pinning, environment-specific build configs (`buildConfigField`).

---

## 8. Further Reading

### Official docs

- **Android Architecture overview** — https://developer.android.com/topic/architecture
- **Guide to app architecture** (the canonical MVVM guide) — https://developer.android.com/topic/architecture/recommendations
- **ViewModel** — https://developer.android.com/topic/libraries/architecture/viewmodel
- **LiveData** — https://developer.android.com/topic/libraries/architecture/livedata
- **Data Binding library** — https://developer.android.com/topic/libraries/data-binding
- **Retrofit** — https://square.github.io/retrofit/
- **Gson user guide** — https://github.com/google/gson/blob/main/UserGuide.md
- **Network security configuration** — https://developer.android.com/training/articles/security-config

### Recommended tutorials & videos

- **Philipp Lackner's MVVM Android playlist** (YouTube) — clear, beginner-friendly walkthroughs in Kotlin.
- **Android Basics with Compose** (free Google course) — when you're ready to leave XML behind.
- **CodingInFlow's Retrofit tutorials** (YouTube) — Java-based, matches this app's style.

### Open-source apps with similar architecture

- **Sunflower** (Google) — https://github.com/android/sunflower — official sample showcasing modern Architecture Components.
- **iosched** (Google I/O app) — https://github.com/google/iosched — production-grade architecture reference.
- **NowInAndroid** — https://github.com/android/nowinandroid — Google's current "best practices" showcase (Compose + multi-module).

---

📝 *Last updated: 4th June 2026