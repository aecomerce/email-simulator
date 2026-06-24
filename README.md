# 📧 Email Simulator

A simple object-oriented email simulation system built with Python.

This project demonstrates how email communication can be modeled using classes, objects, and basic application logic.

## ✨ Features

* Create users with personal inboxes
* Send emails between users
* Store received emails
* Display inbox messages
* Read full email content
* Mark emails as read automatically
* Delete emails from inbox
* Track email timestamps

## 🧠 Concepts Demonstrated

This project focuses on core Python and OOP principles:

* Classes and objects
* Object relationships
* Encapsulation
* Instance methods
* Custom string representation (`__str__`)
* Data management with lists
* Working with dates and timestamps

## 🏗️ Project Structure

```text
Email Simulation/
│
├── main.py
└── README.md
```

## 🚀 Example Usage

```python
arkady = User("Arkady")
vlad = User("Vlad")

arkady.send_email(
    vlad,
    "Hello",
    "Hi Vlad, just saying hello!"
)

vlad.check_inbox()

vlad.read_email(1)

vlad.delete_email(1)
```

## 📬 Example Output

```text
Arkady's Inbox:

Your Emails:
1. [Unread] From: Arkady | Subject: Hello | Time: 2026-06-23 12:30


--- Email ---
From: Arkady
To: Vlad
Subject: Hello
Received: 2026-06-23 12:30
Body: Hi Vlad, just saying hello!
------------
```

---

❤️ Inspired by [freeCodeCamp](https://www.freecodecamp.org/)
