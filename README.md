# Threat Model: Student Notes App

A small web app where students log in and save notes.

## Diagram


![Threat model diagram](_Diagram.png)



## System
- Users: Student, Admin
- Data: passwords, personal notes, user accounts
- External dependency: Email/OTP service
- Trust boundary 1: between users (internet) and the Web App
- Trust boundary 2: between the Web App and the Database

## Method
Threats were listed using STRIDE.
Score = Likelihood (1-5) x Impact (1-5).

## Top 3 risks
1. Users seeing other users' notes (20)
2. Password guessing (16)
3. SQL injection (15)

## Files
- [Risk register](risk-register.md)
- [Hardening checklist](hardening.md)

Note: This is a design exercise on an example app. No real system was tested.
