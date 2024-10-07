Welcome to the colab-team4 wiki!

# Event Planner App

Welcome to the Event Planner App! This application helps users efficiently plan and manage events, including guest invitations, scheduling, and analytics.

## Features
- User registration and login
- Event creation and management
- Participant invitations and RSVP tracking
- Calendar integration
- Data analytics dashboard

For more detailed information, check the sections below!

# Usage

## User Guide

### Login and Registration
- **Steps to create an account**:
  1. Navigate to the registration page.
  2. Fill in the required fields (username, email, password).
  3. Click the "Register" button to create your account.

- **Steps to log in**:
  1. Go to the login page.
  2. Enter your username and password.
  3. Click the "Login" button to access your account.

### Creating an Event
- **How to create a new event**:
  1. Click on the "Create Event" button on the dashboard.
  2. Fill in the required fields:
     - **Title**: Enter the name of the event.
     - **Description**: Provide a brief description of the event.
     - **Date**: Select the event date from the calendar.
     - **Time**: Specify the start time and end time.
     - **Location**: Enter the event location.
     - **Participant Count**: Indicate the number of expected participants.
  3. Click "Save" to create the event.

### Managing Events
- **Instructions on editing and deleting events**:
  - **Editing an event**:
    1. Navigate to the list of your events.
    2. Select the event you want to edit.
    3. Click the "Edit" button.
    4. Make the necessary changes and click "Save" to update the event.
  
  - **Deleting an event**:
    1. Go to the list of your events.
    2. Find the event you wish to delete.
    3. Click the "Delete" button and confirm the deletion.

### Inviting Participants
- **Guide on how to add participants and manage RSVPs**:
  1. Open the event you want to invite participants to.
  2. Enter participants' email addresses or usernames in the designated field.
  3. Click the "Send Invitation" button to notify participants.
  4. Monitor RSVPs to see who has confirmed or declined the invitation.


# API Documentation

## Endpoints

Overview of the API endpoints used in the application, including:

### Authentication
- **Login**
  - **Endpoint**: `/api/auth/login`
  - **Method**: POST
  - **Description**: Authenticates a user and returns a JWT token.
  
- **Register**
  - **Endpoint**: `/api/auth/register`
  - **Method**: POST
  - **Description**: Registers a new user and returns a success message.

### Events
- **Get All Events**
  - **Endpoint**: `/api/events`
  - **Method**: GET
  - **Description**: Retrieves a list of all events.

- **Get Event by ID**
  - **Endpoint**: `/api/events/:id`
  - **Method**: GET
  - **Description**: Retrieves details of a specific event by its ID.

- **Create Event**
  - **Endpoint**: `/api/events`
  - **Method**: POST
  - **Description**: Creates a new event.
  
- **Update Event**
  - **Endpoint**: `/api/events/:id`
  - **Method**: PUT
  - **Description**: Updates an existing event by its ID.
  
- **Delete Event**
  - **Endpoint**: `/api/events/:id`
  - **Method**: DELETE
  - **Description**: Deletes an event by its ID.

### Participants
- **Get Participants for an Event**
  - **Endpoint**: `/api/events/:id/participants`
  - **Method**: GET
  - **Description**: Retrieves a list of participants for a specific event.

- **Add Participants**
  - **Endpoint**: `/api/events/:id/participants`
  - **Method**: POST
  - **Description**: Adds participants to a specific event.

# Project Roadmap

## Future Features
- **Feature 1: Event Reminders**
  - **Description**: Implement automated reminders for upcoming events.
  - **Deadline**: Week 5
  - **Assigned to**: Team Member A

- **Feature 2: Enhanced Analytics Dashboard**
  - **Description**: Improve the analytics dashboard with more visualizations and insights.
  - **Deadline**: Week 6
  - **Assigned to**: Team Member B

- **Feature 3: Mobile App Development**
  - **Description**: Create a mobile version of the app for iOS and Android.
  - **Deadline**: Month 3
  - **Assigned to**: Team Member C

- **Feature 4: File Sharing Enhancements**
  - **Description**: Allow users to share files in different formats and sizes.
  - **Deadline**: Month 2
  - **Assigned to**: Team Member D

## Current Status
- **Completed Tasks**:
  - User authentication implemented and tested.
  - Basic event management functionality is live.
  - Initial participant management features are working.

- **Upcoming Milestones**:
  - Finalize participant invitations by the end of Week 4.
  - Launch beta testing for selected users by the end of Month 1.
  - Complete analytics dashboard enhancements by Month 2.

# Contributing

## Contribution Guidelines
To contribute to this project, please follow these guidelines:

1. **Coding Standards**: 
   - Follow the established coding standards for JavaScript and TypeScript.
   - Ensure your code is well-documented and adheres to the project's style guide.

2. **Pull Request Process**:
   - Fork the repository and create your feature branch.
   - Ensure your code passes all tests and adheres to the coding standards.
   - Submit a pull request describing your changes and why they are necessary.

3. **Issue Tracking**:
   - Use the issue tracker to report bugs or suggest features.
   - When creating an issue, provide as much detail as possible to help us understand the problem.

