# Khuje Nao App Documentation

Welcome to the Khuje Nao App Documentation.

This wiki provides all the necessary information about the "Khuje Nao" lost-and-found app, including how to install, use, and contribute to the project.

## Table of Contents
1. Introduction
2. Features
3. Installation
4. API Documentation
5. Contribution Guidelines
6. License

# Introduction

"Khuje Nao" is a lost-and-found mobile application developed using Flutter (Dart) for the frontend and Python (Flask/FastAPI) for the backend. This app helps users report lost items, search for them, and communicate with others to retrieve them.

### Core Technologies:
- **Frontend**: Flutter (Dart)
- **Backend**: Python (Flask/FastAPI)
- **Database**: MongoDB

# Features

"Khuje Nao" offers the following features:

1. login/logout/signup (Maybe add OTP)
2. Lost item reporting (Inner feature - Includes image upload with GPS location with a small map)
3. Found item reporting (Inner feature - When item is retrieved, the person who reported the lost item is notified)
4. Search lost item (Search by location, name, type) including Item bookmarking (Users can bookmark lost items to keep track of them)
5. App notifications (Users get notified. Example: '2 items were lost today at NSU, check if you find them.') (twice a day at 12PM and 6PM)
6. Admin management (Review lost items, mark them as false information. Admin can block unnecessary users.)
7. Activity Feed (Display recent lost and found reports on a real-time feed.) including Item bookmarking (Users can bookmark lost items to keep track of them)
8. Social Sharing (Enable users to share lost item reports on social media to increase visibility.)
9. In-App communication through mobile number (Allow users to communicate directly about found items.)
10. English - Bangla language support
11. Server management (A server such as a PC will manage all data processing)

Each feature has been designed to create a seamless lost-and-found experience for users.

# Installation

Follow these steps to install and run the **Khuje Nao** app on your local machine.

## Prerequisites
- **Flutter SDK** (for frontend development)
- **Python 3.x** (for backend development)
- **SQLite** or another database for storage

### Frontend (Flutter)
1. Clone the repository:
   ```bash
   git clone https://github.com/YourRepo/khuje-nao.git
   cd khuje-nao/frontend
   ```
2. Install the Flutter dependencies:
   ```bash
   flutter pub get
   ```
3. Run the app:
   ```bash
   flutter run
   ```

### Backend (Python)





