# IT4409_project_12
BTL IT4409 - Group 12 – User Interaction Simulation System
Group 12 – User Interaction Simulation System

1. Project Overview

User Interaction Simulation System is a web-based application that allows users to record, design, manage, and automatically execute browser interaction scenarios.

The system enables users to create automated workflows that simulate real-world user activities on websites, such as:

Opening a specific URL.
Logging into a website.
Clicking buttons and navigating between pages.
Filling out forms and submitting data.
Uploading and downloading files.
Capturing screenshots during execution.

Users can manually execute scenarios by clicking the Run button or schedule them to run automatically at predefined times.

The project aims to simplify browser automation, reduce repetitive manual tasks, and provide an intuitive interface for managing automated user interactions.

2. Project Objectives

The main objectives of this project are:

Develop a web-based platform for designing and managing browser automation scenarios.
Support recording and configuring user interactions.
Automatically execute predefined workflows using browser automation tools.
Allow users to schedule automation tasks.
Monitor execution status and view execution results.
Store scenario configurations, execution history, and related data.
Provide a user-friendly interface for managing automation workflows.
3. Main Features
3.1. User Management
User registration and login.
Authentication and authorization.
Personal scenario management.
3.2. Scenario Management
Create new automation scenarios.
Edit and delete existing scenarios.
Configure sequences of browser actions.
Save and reuse automation workflows.
3.3. Browser Interaction Recording
Record user interactions on websites.
Capture actions such as clicks, text input, and navigation.
Convert recorded interactions into executable scenarios.
3.4. Automated Scenario Execution
Execute scenarios manually using the Run button.
Automatically perform predefined browser actions.
Support website navigation, form submission, file operations, and screenshots.
3.5. Task Scheduling
Schedule scenarios to execute at specific times.
Support automatic execution based on predefined schedules.
Manage scheduled tasks.
3.6. Execution Monitoring
Track scenario execution status.
Display execution logs and results.
Identify failed actions and execution errors.
Store screenshots and execution history.
4. Suggested Technologies
Component	Technology
Frontend	React.js / HTML / CSS / JavaScript
Backend	Node.js
Browser Automation	Playwright / Puppeteer
Database	PostgreSQL
Task Queue	Redis + BullMQ
API	RESTful API
Version Control	Git & GitHub

The technologies listed above are suggested technologies and may be adjusted during project development.

5. System Workflow

The general workflow of the system is as follows:

The user logs into the application.
The user creates a new automation scenario.
The user records browser interactions or manually configures actions.
The system saves the scenario configuration to the database.
The user chooses to run the scenario immediately or schedule it.
The backend receives the execution request and adds the task to the queue.
The automation engine executes the scenario using Playwright or Puppeteer.
The system collects execution logs, screenshots, and results.
The user views the execution status and results through the web interface.
6. System Architecture

The system consists of the following main components:

Frontend: Provides the user interface for creating, editing, scheduling, and monitoring automation scenarios.
Backend: Handles business logic, authentication, scenario management, and API requests.
Automation Engine: Executes browser interactions using Playwright or Puppeteer.
Task Queue: Manages automation jobs and supports background execution.
Database: Stores user information, scenarios, schedules, and execution history.
7. Reference System

The project is inspired by Selenium IDE, a browser automation tool that allows users to record and replay browser interactions.

Our system aims to develop similar automation capabilities with additional features such as task scheduling, execution monitoring, and centralized scenario management.

8. Team Members

Group 12

No.	Full Name
1	Vũ Khương Duy
2	Nguyễn Thị Len
3	Nguyễn Chí Nhân
9. Course Information
Course: Web Technology and Online Services
Project: User Interaction Simulation System
Group: 12
Academic Year: 2026–2027
10. Future Improvements

Potential improvements for future development include:

Support more browser automation actions.
Enable multiple scenarios to execute concurrently.
Provide detailed execution reports and analytics.
Support reusable scenario templates.
Add email or real-time notifications when tasks fail or complete.
Improve security and access control.
Support distributed automation execution.
11. License

This project is developed for educational purposes as part of the Web Technology and Online Services course.
