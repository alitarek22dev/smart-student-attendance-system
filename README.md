# Smart Student Attendance System with Face Recognition

A Flutter app for taking and tracking student attendance, where the student's face is the proof of presence.

The mobile source code is private. This repository documents the project and shows what it does.

## What it does

Manual attendance costs class time and leaves a record that is easy to get wrong or hand to someone else. This app moves the check-in onto the phone and confirms it with a face recognition backend.

It has two sides:

- **Admin:** manage students, run attendance, read dashboards and reports.
- **Student:** sign in, enrol their face once, and follow their own attendance.

## My role

I built the Flutter mobile client end to end: the admin and student interfaces, both dashboards, the attendance flows (face scan, plus a student ID and PIN fallback for when the scan fails), and the daily and monthly reports with Excel and PDF export. The face recognition backend is a separate component that the app reaches over HTTP.

## How it works

1. The student signs in with Firebase Authentication.
2. The student enrols their face once; that image goes to the face recognition backend.
3. To mark attendance the app captures a face image and posts it to the backend over HTTP.
4. The backend returns a match result, which the app records in Cloud Firestore.
5. Admins see attendance and reports update in real time through StreamBuilder.

## Tech stack

| Layer | What was used |
| --- | --- |
| Mobile | Flutter, Dart |
| Authentication | Firebase Authentication |
| Database | Cloud Firestore (real-time updates via StreamBuilder) |
| Storage | Firebase Storage (student photos) |
| Backend integration | REST APIs, HTTP, JSON |
| Architecture | MVVM, setState for local UI state |
| Tooling | Git, GitHub, Android Studio, VS Code |

## Screenshots

Twelve screens from the app are collected in the project sheet: [Ali Tarek Abo Ghanima - Graduation Project.pdf](Ali%20Tarek%20Abo%20Ghanima%20-%20Graduation%20Project.pdf)

## About

Built as a graduation project for a Bachelor of Computer Science at Misr Higher Institute for Engineering and Technology.

**Ali Tarek Abo Ghanima**

- GitHub: https://github.com/alitarek22dev
- LinkedIn: https://www.linkedin.com/in/ali-tarek-abo-ghanima-314813378
