# Chapter 001: Your Firebase Learning Map

Firebase is a collection of services that can help an app sign users in, save data, store files, send notifications, and run trusted server-side code. It is easier to learn when we first understand the map, then study one service at a time, and finally combine the services in a small app.

## What you will learn

By the end of this chapter, you will be able to:

- Explain the broad purpose of Firebase in your own words.
- Tell the difference between a Firebase project, a registered app, and a Firebase product.
- Choose a sensible order for learning the topics in this repository.
- Sketch a small app and identify which Firebase capabilities it might need.
- Practice safely by separating experiments from real user data.

## A simple picture

Imagine making a study-notes app. A learner opens the app, signs in, creates a note, attaches a picture, and later receives a reminder. These are different jobs:

| App need | Firebase area to explore | Beginner question |
| --- | --- | --- |
| Sign in and identify the learner | Authentication | Who is using the app? |
| Save note text and organize it | Firestore or Realtime Database | What data should be stored, and how will it be read? |
| Store a picture or other uploaded file | Cloud Storage | Which files may this user upload and download? |
| Run trusted work when data changes | Cloud Functions | What should happen on the server after an event? |
| Make a web app available | Hosting or App Hosting | How will users open the app? |
| Understand usage and failures | Analytics, Crashlytics, Performance Monitoring | What is working, and what needs attention? |

This is a map, not a rule that every app must use every product. A simple static page may need only Hosting. A mobile app may use Authentication and a database. Start with the smallest set of services that solves the problem.

## The learning path

The chapters are ordered so that each group gives you tools needed by the next group:

1. **Orientation and setup (Chapters 001–020):** projects, app registration, SDK setup, command-line tools, and local emulators.
2. **Identity and data (021–060):** Authentication, Firestore, Realtime Database, and Cloud Storage.
3. **Server-side work and delivery (061–085):** Cloud Functions, Hosting, App Hosting, App Distribution, and messaging.
4. **Measurement and app behavior (086–102):** Analytics, crash and performance tools, Remote Config, testing, App Check, SQL Connect, Extensions, AI, and link handling.
5. **Safety and putting it together (103–115):** security, privacy, cost, automation, troubleshooting, guided projects, practice, and review.

You do not need to memorize product names. For each topic, learn the problem it solves, the basic workflow, how access is protected, and how to test it.

## A repeatable study routine

For each chapter:

1. Read the goal and vocabulary before copying any code.
2. Type the examples yourself and change one value at a time.
3. Predict what will happen before running a command or changing a rule.
4. Complete the exercise before looking at its answer.
5. Try the challenge with a fresh example of your own.
6. Write down any error message and the exact step that caused it.

Use a development Firebase project for experiments. Never paste passwords, private keys, service-account JSON, or real users' personal data into examples or commits. Keep secrets out of source control and use the appropriate environment-specific configuration for the platform you study.

## Example: plan before choosing products

Suppose a class wants a page that shows a public timetable. Ask:

- Does a visitor need an account? If no, Authentication may not be needed.
- Does the timetable change often? If no, a static page could be enough.
- Must a teacher update it without changing the page code? If yes, a database or another content source may help.
- Is there a private teacher-only editing screen? If yes, identity and carefully tested access rules become important.

The answers determine the architecture. “Use every Firebase service” is not a design goal.

## Exercise 1: match the need

Choose the best first Firebase area to investigate for each need.

1. Let a learner sign in with an account.
2. Store short task records that can be queried by owner.
3. Upload a profile image.
4. Send a notification to a phone.
5. Publish a static help page.

### Answers

1. Firebase Authentication.
2. A database such as Cloud Firestore; model and security requirements decide whether it fits.
3. Cloud Storage for Firebase.
4. Firebase Cloud Messaging (FCM), with platform-specific setup and permission handling.
5. Firebase Hosting is one option for static web content.

## Exercise 2: identify the project pieces

You are building a web app and an Android app for the same service. You want both to use the same sign-in system and database. What should you investigate?

### Answer

Start with one Firebase project for the service, then register the web app and Android app with that project. Each app has its own platform-specific configuration, while products enabled in the project can provide shared backend capabilities. Check each product's setup instructions and security configuration; sharing a project does not automatically make data safe.

## Coding challenge: draw a small architecture

Design a **reading-list app**. A user can sign in, save a book title and reading status, and optionally add a cover image. Write a four-row plan containing: user action, Firebase area, data or event involved, and one safety check.

### One possible solution

| User action | Firebase area | Data or event | Safety check |
| --- | --- | --- | --- |
| Sign in | Authentication | User identity | Enable only the sign-in methods the app needs; handle sign-out and account errors. |
| Add a book | Firestore | Title, status, owner ID | Permit a user to read or change only records they are allowed to access. |
| Add a cover | Cloud Storage | Image object and metadata | Restrict upload path, size, and allowed file types; do not trust file names alone. |
| Change a book to “finished” | Database; optionally Analytics | Status update or event | Avoid sending private book notes or personal details as analytics parameters. |

This is a starting plan, not production-ready rules. Later chapters explain how to test rules and refine the design.

## Quick review

- Firebase is a set of related app-development services, not one database.
- A project groups resources for an application or environment; registered apps represent platform clients.
- Select products based on requirements, and secure each product separately.
- Learn the basics, practice in a safe development project, and test access behavior before using real data.

## Check your understanding

1. Must every Firebase app use Authentication? **No.** Public or static experiences may not need user accounts.
2. Does registering an app automatically make all database data private? **No.** Access must be designed and protected using the product's security mechanisms.
3. What is a good next step after reading this course map? **Learn what Firebase is and how projects, apps, and resources fit together in Chapters 002–004.**

## References

- [Firebase documentation](https://firebase.google.com/docs)
