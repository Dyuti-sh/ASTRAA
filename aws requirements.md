# Requirements Document: Astraa Safety App

## Introduction

The Astraa Safety App is an emergency safety application designed to protect individuals in dangerous situations. The system enables users to quickly trigger emergency mode through multiple activation methods, automatically records audio evidence, notifies emergency contacts, initiates automated safety checks, and alerts legal authorities when necessary. The application maintains continuous location tracking during emergencies and operates reliably even without internet connectivity.

## Glossary

- **User**: The person who has installed the Astraa Safety App and may need emergency assistance
- **Emergency_Mode**: The activated state of the application when the User triggers an emergency alert
- **Emergency_Contact**: A pre-configured contact person who receives notifications when Emergency_Mode is activated
- **Audio_Recorder**: The system component that captures and stores audio during Emergency_Mode
- **Location_Tracker**: The system component that monitors and records the User's GPS coordinates
- **Automated_Call_System**: The system component that initiates phone calls to check on the User
- **Authority_Notifier**: The system component that contacts legal authorities when danger is confirmed
- **Offline_Mode**: The operational state where the application functions without internet connectivity
- **Evidence_Storage**: The local database system that stores audio recordings and location data
- **Red_Button**: The primary in-app emergency trigger interface element
- **Power_Button_Trigger**: The hardware-based emergency activation method using three consecutive power button presses

## Requirements

### Requirement 1: Emergency Mode Activation

**User Story:** As a user in danger, I want multiple ways to quickly activate emergency mode, so that I can get help even in situations where I cannot easily access my phone screen.

#### Acceptance Criteria

1. WHEN the User presses the Red_Button, THE Emergency_Mode SHALL activate within 500 milliseconds
2. WHEN the User presses the Power_Button_Trigger three times within 2 seconds, THE Emergency_Mode SHALL activate within 500 milliseconds
3. WHEN Emergency_Mode is activated, THE System SHALL provide haptic and audio feedback to confirm activation
4. WHILE Offline_Mode is active, THE Emergency_Mode SHALL activate using either trigger method

### Requirement 2: Audio Recording and Evidence Storage

**User Story:** As a user in danger, I want the app to automatically record audio when emergency mode is activated, so that evidence is captured without requiring any additional action from me.

#### Acceptance Criteria

1. WHEN Emergency_Mode is activated, THE Audio_Recorder SHALL begin recording within 1 second
2. WHILE Emergency_Mode is active, THE Audio_Recorder SHALL continuously record audio until Emergency_Mode is deactivated
3. WHEN audio recording begins, THE Audio_Recorder SHALL store the recording to Evidence_Storage immediately and continuously
4. WHEN audio is recorded, THE System SHALL timestamp each recording with the activation time
5. WHILE Offline_Mode is active, THE Audio_Recorder SHALL store recordings locally in Evidence_Storage
6. WHEN internet connectivity is restored, THE System SHALL synchronize locally stored recordings to the backend server

### Requirement 3: Emergency Contact Notification

**User Story:** As a user in danger, I want all my emergency contacts to be notified immediately when I activate emergency mode, so that people who care about me know I need help.

#### Acceptance Criteria

1. WHEN Emergency_Mode is activated, THE System SHALL send notifications to all configured Emergency_Contacts within 5 seconds
2. WHEN sending notifications, THE System SHALL include the User's current location and timestamp
3. WHILE Offline_Mode is active, THE System SHALL queue notifications for delivery when connectivity is restored
4. WHEN notifications are queued, THE System SHALL deliver them within 10 seconds of connectivity restoration
5. IF an Emergency_Contact notification fails to deliver, THEN THE System SHALL retry delivery up to 3 times with 30-second intervals

### Requirement 4: Automated Safety Check Call

**User Story:** As a user in danger, I want the system to call me automatically to assess my situation, so that the severity of the emergency can be determined and appropriate action taken.

#### Acceptance Criteria

1. WHEN Emergency_Mode is activated, THE Automated_Call_System SHALL initiate a call to the User within 30 seconds
2. WHEN the call is answered, THE Automated_Call_System SHALL play the recorded audio to the responder
3. WHEN the call is answered, THE Automated_Call_System SHALL provide options for the User to indicate their safety status
4. IF the User indicates danger OR does not respond within 60 seconds, THEN THE System SHALL escalate to authority notification
5. WHEN the call cannot be completed, THE Automated_Call_System SHALL retry up to 2 times with 15-second intervals

### Requirement 5: Authority Notification and Escalation

**User Story:** As a user in danger, I want legal authorities to be automatically contacted when my situation is confirmed as dangerous, so that professional help arrives as quickly as possible.

#### Acceptance Criteria

1. WHEN the Automated_Call_System determines the situation is dangerous, THE Authority_Notifier SHALL contact legal authorities within 10 seconds
2. WHEN contacting authorities, THE Authority_Notifier SHALL provide the User's current location, audio recording, and emergency details
3. WHEN the User does not respond to the automated call, THE Authority_Notifier SHALL contact legal authorities within 10 seconds
4. WHILE Offline_Mode is active, THE System SHALL queue authority notifications for immediate delivery when connectivity is restored

### Requirement 6: Continuous Location Tracking

**User Story:** As a user in danger, I want my location to be tracked continuously during an emergency, so that help can find me even if I move or am moved to a different location.

#### Acceptance Criteria

1. WHEN Emergency_Mode is activated, THE Location_Tracker SHALL begin recording GPS coordinates immediately
2. WHILE Emergency_Mode is active, THE Location_Tracker SHALL update location data every 5 seconds
3. WHEN location data is captured, THE Location_Tracker SHALL store coordinates with timestamps to Evidence_Storage
4. WHEN location updates are sent to Emergency_Contacts, THE System SHALL include the most recent coordinates
5. WHILE Offline_Mode is active, THE Location_Tracker SHALL continue recording location data locally
6. WHEN GPS signal is unavailable, THE Location_Tracker SHALL use network-based location services as a fallback

### Requirement 7: Offline Operation

**User Story:** As a user in danger, I want the app to work even without internet connectivity, so that I can get help in areas with poor network coverage or when my data is disabled.

#### Acceptance Criteria

1. WHEN internet connectivity is unavailable, THE System SHALL activate Emergency_Mode using local processing
2. WHILE Offline_Mode is active, THE Audio_Recorder SHALL store recordings to local Evidence_Storage
3. WHILE Offline_Mode is active, THE Location_Tracker SHALL store location data to local Evidence_Storage
4. WHILE Offline_Mode is active, THE System SHALL queue all notifications and data synchronization tasks
5. WHEN connectivity is restored, THE System SHALL synchronize all queued data to the backend within 30 seconds
6. WHEN operating offline, THE System SHALL notify the User of offline status through visual indicators

### Requirement 8: Emergency Contact Management

**User Story:** As a user, I want to configure and manage my emergency contacts, so that the right people are notified when I need help.

#### Acceptance Criteria

1. THE System SHALL allow the User to add up to 10 Emergency_Contacts
2. WHEN adding an Emergency_Contact, THE System SHALL require a name and phone number
3. THE System SHALL allow the User to remove or modify Emergency_Contacts at any time
4. WHEN Emergency_Contacts are modified, THE System SHALL validate phone numbers before saving
5. THE System SHALL store Emergency_Contact information in local Evidence_Storage for offline access

### Requirement 9: Data Security and Privacy

**User Story:** As a user, I want my emergency recordings and location data to be stored securely, so that my sensitive information is protected from unauthorized access.

#### Acceptance Criteria

1. WHEN audio recordings are stored, THE Evidence_Storage SHALL encrypt the data using AES-256 encryption
2. WHEN location data is stored, THE Evidence_Storage SHALL encrypt the data using AES-256 encryption
3. WHEN data is transmitted to the backend, THE System SHALL use TLS 1.3 or higher for secure communication
4. THE System SHALL require biometric or PIN authentication to access stored evidence
5. WHEN the User deletes evidence, THE System SHALL permanently remove the data from all storage locations

### Requirement 10: Emergency Mode Deactivation

**User Story:** As a user, I want to be able to deactivate emergency mode when the danger has passed, so that I can stop recording and prevent unnecessary escalation.

#### Acceptance Criteria

1. WHILE Emergency_Mode is active, THE System SHALL provide a deactivation interface requiring authentication
2. WHEN the User deactivates Emergency_Mode, THE Audio_Recorder SHALL stop recording within 1 second
3. WHEN the User deactivates Emergency_Mode, THE Location_Tracker SHALL stop continuous tracking
4. WHEN Emergency_Mode is deactivated, THE System SHALL send a "safe" notification to all Emergency_Contacts
5. WHEN Emergency_Mode is deactivated, THE System SHALL save all recorded evidence to Evidence_Storage
