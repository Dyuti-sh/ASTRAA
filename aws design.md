# Design Document: Astraa Safety App

## Overview

The Astraa Safety App is a cross-platform mobile emergency safety application built with Flutter that provides rapid emergency response capabilities. The system architecture follows a client-server model with robust offline-first design, ensuring critical safety features function without internet connectivity. The mobile application handles emergency detection, audio recording, location tracking, and local data persistence, while the Node.js backend manages emergency contact notifications, automated call orchestration, and authority escalation.

The design prioritizes reliability, speed, and user safety above all else. Emergency mode activation must be instantaneous, data must be preserved even in adverse conditions, and the system must gracefully handle network failures while queuing operations for later execution.

## Architecture

### System Components

The Astraa Safety App consists of the following major components:

1. **Flutter Mobile Application** (Client)
   - Emergency trigger detection (UI button and hardware button)
   - Audio recording and local storage
   - GPS location tracking
   - Local SQLite database for offline operation
   - Emergency contact management UI
   - Biometric/PIN authentication

2. **Node.js Backend Server**
   - REST API for data synchronization
   - Emergency notification service
   - Automated call orchestration
   - Authority notification service
   - Redis for real-time data caching and job queuing

3. **Data Storage**
   - SQLite (client-side): Evidence storage, emergency contacts, queued operations
   - PostgreSQL (server-side): User accounts, emergency logs, synchronized evidence
   - Redis (server-side): Real-time session data, notification queues, call state management

### Architecture Diagram

```mermaid
graph TB
    subgraph "Mobile App (Flutter)"
        UI[User Interface]
        ETD[Emergency Trigger Detector]
        AR[Audio Recorder]
        LT[Location Tracker]
        DB[(SQLite Database)]
        SQ[Sync Queue Manager]
        AUTH[Authentication Module]
    end
    
    subgraph "Backend (Node.js)"
        API[REST API Gateway]
        NS[Notification Service]
        ACS[Automated Call System]
        AN[Authority Notifier]
        REDIS[(Redis Cache/Queue)]
        PG[(PostgreSQL)]
    end
    
    UI --> ETD
    ETD --> AR
    ETD --> LT
    AR --> DB
    LT --> DB
    SQ --> DB
    AUTH --> DB
    
    SQ --> API
    API --> NS
    API --> ACS
    API --> AN
    NS --> REDIS
    ACS --> REDIS
    AN --> REDIS
    API --> PG
    
    NS -.->|SMS/Push| EC[Emergency Contacts]
    ACS -.->|Phone Call| USER[User]
    AN -.->|Alert| AUTH_SYS[Legal Authorities]
```

### Communication Flow

**Emergency Activation Flow (Online):**
1. User triggers emergency (red button or power button x3)
2. Mobile app activates emergency mode locally
3. Audio recording and location tracking start immediately
4. Mobile app sends emergency activation request to backend API
5. Backend creates emergency session in Redis
6. Notification service sends alerts to emergency contacts
7. Automated call system initiates call to user
8. Based on call outcome, authority notifier may contact legal authorities

**Emergency Activation Flow (Offline):**
1. User triggers emergency (red button or power button x3)
2. Mobile app activates emergency mode locally
3. Audio recording and location tracking start immediately
4. All data stored in local SQLite database
5. Notification and API calls queued in sync queue
6. When connectivity restored, sync queue processes all pending operations
7. Backend receives emergency data and executes notification/call flow

## Components and Interfaces

### 1. Emergency Trigger Detector

**Responsibility:** Detect emergency activation signals from UI or hardware buttons

**Interface:**
```dart
abstract class EmergencyTriggerDetector {
  Stream<EmergencyTriggerEvent> get triggerStream;
  Future<void> initialize();
  Future<void> dispose();
}

class EmergencyTriggerEvent {
  final TriggerType type; // RED_BUTTON or POWER_BUTTON
  final DateTime timestamp;
}

enum TriggerType {
  RED_BUTTON,
  POWER_BUTTON
}
```

**Implementation Details:**
- Red button trigger: Simple tap handler on prominent UI button
- Power button trigger: Platform-specific implementation using Flutter platform channels
  - Android: Broadcast receiver for ACTION_SCREEN_OFF events, count within 2-second window
  - iOS: Volume button monitoring (power button not accessible, use volume down as alternative)
- Trigger validation: Ensure 3 presses within 2 seconds for hardware trigger
- Haptic and audio feedback using Flutter's HapticFeedback and AudioPlayer

### 2. Audio Recorder

**Responsibility:** Record audio during emergency mode and store to local database

**Interface:**
```dart
abstract class AudioRecorder {
  Future<void> startRecording(String emergencyId);
  Future<void> stopRecording();
  Future<AudioRecording> getCurrentRecording();
  bool get isRecording;
}

class AudioRecording {
  final String id;
  final String emergencyId;
  final String filePath;
  final DateTime startTime;
  final DateTime? endTime;
  final int durationSeconds;
  final bool isEncrypted;
}
```

**Implementation Details:**
- Use `flutter_sound` or `record` package for audio recording
- Audio format: AAC or Opus for compression (reduce storage)
- Continuous recording with periodic file chunking (every 5 minutes) to prevent data loss
- Immediate write to SQLite database with file path reference
- AES-256 encryption using `encrypt` package before storage
- Encryption key derived from user's biometric/PIN authentication
- Background recording support using Flutter background services

### 3. Location Tracker

**Responsibility:** Track GPS coordinates during emergency mode

**Interface:**
```dart
abstract class LocationTracker {
  Future<void> startTracking(String emergencyId);
  Future<void> stopTracking();
  Stream<LocationPoint> get locationStream;
  Future<LocationPoint?> getCurrentLocation();
}

class LocationPoint {
  final String id;
  final String emergencyId;
  final double latitude;
  final double longitude;
  final double? accuracy;
  final DateTime timestamp;
  final LocationSource source; // GPS, NETWORK, or FALLBACK
}

enum LocationSource {
  GPS,
  NETWORK,
  FALLBACK
}
```

**Implementation Details:**
- Use `geolocator` package for location services
- Update frequency: Every 5 seconds during emergency mode
- Location accuracy: Request highest accuracy available
- Fallback strategy: GPS → Network location → Last known location
- Store each location point to SQLite with timestamp
- Encrypt location data using AES-256
- Background location tracking with proper permissions

### 4. Evidence Storage (SQLite)

**Responsibility:** Local database for offline-first data persistence

**Schema:**
```sql
CREATE TABLE emergencies (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  trigger_type TEXT NOT NULL,
  start_time INTEGER NOT NULL,
  end_time INTEGER,
  status TEXT NOT NULL, -- ACTIVE, DEACTIVATED, SYNCED
  is_synced INTEGER DEFAULT 0
);

CREATE TABLE audio_recordings (
  id TEXT PRIMARY KEY,
  emergency_id TEXT NOT NULL,
  file_path TEXT NOT NULL,
  start_time INTEGER NOT NULL,
  end_time INTEGER,
  duration_seconds INTEGER,
  is_encrypted INTEGER DEFAULT 1,
  is_synced INTEGER DEFAULT 0,
  FOREIGN KEY (emergency_id) REFERENCES emergencies(id)
);

CREATE TABLE location_points (
  id TEXT PRIMARY KEY,
  emergency_id TEXT NOT NULL,
  latitude REAL NOT NULL,
  longitude REAL NOT NULL,
  accuracy REAL,
  timestamp INTEGER NOT NULL,
  source TEXT NOT NULL,
  is_synced INTEGER DEFAULT 0,
  FOREIGN KEY (emergency_id) REFERENCES emergencies(id)
);

CREATE TABLE emergency_contacts (
  id TEXT PRIMARY KEY,
  user_id TEXT NOT NULL,
  name TEXT NOT NULL,
  phone_number TEXT NOT NULL,
  created_at INTEGER NOT NULL
);

CREATE TABLE sync_queue (
  id TEXT PRIMARY KEY,
  operation_type TEXT NOT NULL, -- EMERGENCY_START, NOTIFICATION, LOCATION_UPDATE, etc.
  payload TEXT NOT NULL, -- JSON payload
  created_at INTEGER NOT NULL,
  retry_count INTEGER DEFAULT 0,
  status TEXT DEFAULT 'PENDING' -- PENDING, IN_PROGRESS, COMPLETED, FAILED
);
```

**Implementation Details:**
- Use `sqflite` package for SQLite access
- Database encryption using `sqlcipher_flutter_libs`
- Automatic migration support for schema updates
- Indexed queries for fast emergency data retrieval
- Cascade delete for emergency-related data

### 5. Sync Queue Manager

**Responsibility:** Manage offline operations and synchronize when connectivity restored

**Interface:**
```dart
abstract class SyncQueueManager {
  Future<void> enqueue(SyncOperation operation);
  Future<void> processQueue();
  Stream<SyncStatus> get syncStatusStream;
  Future<bool> isOnline();
}

class SyncOperation {
  final String id;
  final OperationType type;
  final Map<String, dynamic> payload;
  final DateTime createdAt;
  final int retryCount;
}

enum OperationType {
  EMERGENCY_START,
  EMERGENCY_END,
  NOTIFICATION,
  LOCATION_UPDATE,
  AUDIO_UPLOAD,
  AUTHORITY_ALERT
}

class SyncStatus {
  final bool isOnline;
  final int pendingOperations;
  final int failedOperations;
}
```

**Implementation Details:**
- Monitor connectivity using `connectivity_plus` package
- Process queue automatically when connectivity detected
- Retry failed operations with exponential backoff (max 3 retries)
- Priority queue: Emergency operations first, then notifications, then data sync
- Batch operations where possible to reduce API calls
- Handle partial failures gracefully

### 6. Backend REST API

**Responsibility:** Handle emergency data synchronization and orchestrate emergency response

**Endpoints:**
```
POST   /api/v1/emergencies/start
POST   /api/v1/emergencies/:id/end
POST   /api/v1/emergencies/:id/locations
POST   /api/v1/emergencies/:id/audio
GET    /api/v1/emergencies/:id
POST   /api/v1/contacts
GET    /api/v1/contacts
PUT    /api/v1/contacts/:id
DELETE /api/v1/contacts/:id
POST   /api/v1/auth/login
POST   /api/v1/auth/register
```

**Implementation Details:**
- Express.js framework for REST API
- JWT authentication for API requests
- Request validation using Joi or Zod
- Rate limiting to prevent abuse
- Multipart upload support for audio files
- WebSocket support for real-time emergency status updates

### 7. Notification Service

**Responsibility:** Send notifications to emergency contacts

**Interface:**
```typescript
interface NotificationService {
  sendEmergencyAlert(
    emergencyId: string,
    contacts: EmergencyContact[],
    location: LocationPoint,
    timestamp: Date
  ): Promise<NotificationResult[]>;
  
  sendSafeNotification(
    emergencyId: string,
    contacts: EmergencyContact[]
  ): Promise<NotificationResult[]>;
}

interface NotificationResult {
  contactId: string;
  success: boolean;
  deliveryTime?: Date;
  error?: string;
}
```

**Implementation Details:**
- Use Twilio or AWS SNS for SMS notifications
- Use Firebase Cloud Messaging (FCM) for push notifications
- Retry logic: 3 attempts with 30-second intervals
- Store notification status in Redis for tracking
- Queue notifications in Redis for batch processing
- Template-based messages with location links (Google Maps)

### 8. Automated Call System

**Responsibility:** Initiate automated calls to assess user safety

**Interface:**
```typescript
interface AutomatedCallSystem {
  initiateCall(
    emergencyId: string,
    userPhoneNumber: string,
    audioRecordingUrl: string
  ): Promise<CallResult>;
  
  handleCallResponse(
    callId: string,
    response: UserResponse
  ): Promise<void>;
}

enum UserResponse {
  SAFE,
  DANGER,
  NO_RESPONSE
}

interface CallResult {
  callId: string;
  status: CallStatus;
  response?: UserResponse;
  timestamp: Date;
}
```

**Implementation Details:**
- Use Twilio Voice API for automated calls
- Interactive Voice Response (IVR) system:
  - Play recorded audio to responder
  - Prompt: "Press 1 if you are safe, Press 2 if you need help"
  - 60-second timeout for response
- Store call state in Redis
- Retry logic: 2 attempts with 15-second intervals
- Escalate to authority notification on DANGER or NO_RESPONSE

### 9. Authority Notifier

**Responsibility:** Contact legal authorities when danger confirmed

**Interface:**
```typescript
interface AuthorityNotifier {
  notifyAuthorities(
    emergencyId: string,
    userLocation: LocationPoint,
    audioRecordingUrl: string,
    emergencyDetails: EmergencyDetails
  ): Promise<AuthorityNotificationResult>;
}

interface AuthorityNotificationResult {
  notificationId: string;
  success: boolean;
  authorityContactTime?: Date;
  caseNumber?: string;
  error?: string;
}
```

**Implementation Details:**
- Integration with local emergency services API (if available)
- Fallback: Automated call to emergency number (911, 112, etc.) with location
- Send comprehensive emergency packet: location, audio, user details
- Store notification result in PostgreSQL for legal records
- Compliance with local emergency services protocols
- Rate limiting to prevent false alarms

## Data Models

### Mobile App Models

```dart
class Emergency {
  final String id;
  final String userId;
  final TriggerType triggerType;
  final DateTime startTime;
  final DateTime? endTime;
  final EmergencyStatus status;
  final bool isSynced;
  
  Emergency({
    required this.id,
    required this.userId,
    required this.triggerType,
    required this.startTime,
    this.endTime,
    required this.status,
    this.isSynced = false,
  });
}

enum EmergencyStatus {
  ACTIVE,
  DEACTIVATED,
  SYNCED
}

class EmergencyContact {
  final String id;
  final String userId;
  final String name;
  final String phoneNumber;
  final DateTime createdAt;
  
  EmergencyContact({
    required this.id,
    required this.userId,
    required this.name,
    required this.phoneNumber,
    required this.createdAt,
  });
}

class User {
  final String id;
  final String phoneNumber;
  final String? email;
  final AuthMethod authMethod;
  final DateTime createdAt;
  
  User({
    required this.id,
    required this.phoneNumber,
    this.email,
    required this.authMethod,
    required this.createdAt,
  });
}

enum AuthMethod {
  BIOMETRIC,
  PIN
}
```

### Backend Models

```typescript
interface Emergency {
  id: string;
  userId: string;
  triggerType: 'RED_BUTTON' | 'POWER_BUTTON';
  startTime: Date;
  endTime?: Date;
  status: 'ACTIVE' | 'DEACTIVATED' | 'ESCALATED';
  callResult?: UserResponse;
  authorityNotified: boolean;
  createdAt: Date;
  updatedAt: Date;
}

interface EmergencyContact {
  id: string;
  userId: string;
  name: string;
  phoneNumber: string;
  notificationPreference: 'SMS' | 'PUSH' | 'BOTH';
  createdAt: Date;
}

interface LocationHistory {
  id: string;
  emergencyId: string;
  latitude: number;
  longitude: number;
  accuracy?: number;
  timestamp: Date;
  source: 'GPS' | 'NETWORK' | 'FALLBACK';
}

interface AudioEvidence {
  id: string;
  emergencyId: string;
  fileUrl: string;
  duration: number;
  uploadedAt: Date;
  isEncrypted: boolean;
}
```


## Correctness Properties

A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.

### Property 1: Emergency Trigger Activation

*For any* app state and any valid trigger method (red button or power button triple-press), activating the trigger should result in emergency mode being activated within 500 milliseconds.

**Validates: Requirements 1.1, 1.2**

### Property 2: Activation Feedback

*For any* emergency mode activation, the system should provide both haptic and audio feedback to confirm activation.

**Validates: Requirements 1.3**

### Property 3: Offline Emergency Activation

*For any* trigger method, emergency mode should activate successfully even when the device is in offline mode.

**Validates: Requirements 1.4**

### Property 4: Audio Recording Initiation

*For any* emergency mode activation, audio recording should begin within 1 second of activation.

**Validates: Requirements 2.1**

### Property 5: Continuous Recording

*For any* active emergency session, audio recording should continue uninterrupted until emergency mode is explicitly deactivated.

**Validates: Requirements 2.2**

### Property 6: Recording Persistence

*For any* audio recording in progress, the recorded data should be continuously written to Evidence_Storage.

**Validates: Requirements 2.3**

### Property 7: Recording Timestamps

*For any* audio recording, the recording should have a valid timestamp matching the emergency activation time.

**Validates: Requirements 2.4**

### Property 8: Offline Recording Storage

*For any* audio recording created while offline, the recording should be stored in local Evidence_Storage.

**Validates: Requirements 2.5**

### Property 9: Recording Synchronization

*For any* locally stored audio recording, when connectivity is restored, the recording should be synchronized to the backend server.

**Validates: Requirements 2.6**

### Property 10: Contact Notification Completeness

*For any* emergency activation with configured emergency contacts, all contacts should receive notifications within 5 seconds.

**Validates: Requirements 3.1**

### Property 11: Notification Content Completeness

*For any* emergency notification sent to contacts, the notification should include the user's current location and timestamp.

**Validates: Requirements 3.2**

### Property 12: Offline Notification Queuing

*For any* emergency activation while offline, notifications should be queued and delivered within 10 seconds of connectivity restoration.

**Validates: Requirements 3.3, 3.4**

### Property 13: Notification Retry Logic

*For any* failed notification delivery, the system should retry up to 3 times with 30-second intervals between attempts.

**Validates: Requirements 3.5**

### Property 14: Automated Call Initiation

*For any* emergency activation, an automated call to the user should be initiated within 30 seconds.

**Validates: Requirements 4.1**

### Property 15: Call Audio Playback

*For any* answered automated call, the recorded audio should be played to the responder.

**Validates: Requirements 4.2**

### Property 16: Call Response Options

*For any* answered automated call, the system should provide options for the user to indicate their safety status.

**Validates: Requirements 4.3**

### Property 17: Call Escalation Logic

*For any* automated call where the user indicates danger or does not respond within 60 seconds, the system should escalate to authority notification.

**Validates: Requirements 4.4**

### Property 18: Call Retry Logic

*For any* failed call attempt, the system should retry up to 2 times with 15-second intervals.

**Validates: Requirements 4.5**

### Property 19: Authority Notification Timing

*For any* situation determined to be dangerous (user indicates danger or no response), legal authorities should be contacted within 10 seconds.

**Validates: Requirements 5.1, 5.3**

### Property 20: Authority Notification Content

*For any* authority notification, the notification should include the user's current location, audio recording, and emergency details.

**Validates: Requirements 5.2**

### Property 21: Offline Authority Notification Queuing

*For any* authority notification triggered while offline, the notification should be queued for immediate delivery when connectivity is restored.

**Validates: Requirements 5.4**

### Property 22: Location Tracking Initiation

*For any* emergency mode activation, GPS location tracking should begin immediately.

**Validates: Requirements 6.1**

### Property 23: Location Update Frequency

*For any* active emergency session, location data should be updated and stored every 5 seconds.

**Validates: Requirements 6.2**

### Property 24: Location Data Persistence

*For any* captured location point, the coordinates should be stored with a timestamp in Evidence_Storage.

**Validates: Requirements 6.3**

### Property 25: Current Location in Notifications

*For any* notification sent to emergency contacts, the notification should include the most recent location coordinates.

**Validates: Requirements 6.4**

### Property 26: Offline Location Tracking

*For any* emergency session while offline, location data should continue to be recorded and stored locally.

**Validates: Requirements 6.5**

### Property 27: Location Fallback Strategy

*For any* location tracking attempt when GPS is unavailable, the system should fall back to network-based location services.

**Validates: Requirements 6.6**

### Property 28: Offline Emergency Processing

*For any* emergency activation when internet connectivity is unavailable, emergency mode should activate using local processing only.

**Validates: Requirements 7.1**

### Property 29: Offline Operation Queuing

*For any* operation performed while offline (notifications, data sync, authority alerts), the operation should be queued for execution when connectivity is restored.

**Validates: Requirements 7.4**

### Property 30: Synchronization Timing

*For any* queued operations, when connectivity is restored, all operations should be synchronized to the backend within 30 seconds.

**Validates: Requirements 7.5**

### Property 31: Offline Status Indication

*For any* offline state, the system should display visual indicators to inform the user of offline status.

**Validates: Requirements 7.6**

### Property 32: Contact Capacity Limit

*For any* user attempting to add emergency contacts, the system should enforce a maximum limit of 10 contacts.

**Validates: Requirements 8.1**

### Property 33: Contact Required Fields

*For any* attempt to add an emergency contact without a name or phone number, the system should reject the addition.

**Validates: Requirements 8.2**

### Property 34: Contact Modification

*For any* existing emergency contact, the user should be able to modify or remove the contact successfully.

**Validates: Requirements 8.3**

### Property 35: Phone Number Validation

*For any* emergency contact modification, the system should validate the phone number format before saving.

**Validates: Requirements 8.4**

### Property 36: Contact Offline Storage

*For any* emergency contact added or modified, the contact information should be stored in local Evidence_Storage for offline access.

**Validates: Requirements 8.5**

### Property 37: Evidence Encryption

*For any* evidence data (audio recordings or location data) stored in Evidence_Storage, the data should be encrypted using AES-256 encryption.

**Validates: Requirements 9.1, 9.2**

### Property 38: Transport Security

*For any* data transmission to the backend, the system should use TLS 1.3 or higher for secure communication.

**Validates: Requirements 9.3**

### Property 39: Evidence Access Control

*For any* attempt to access stored evidence, the system should require biometric or PIN authentication.

**Validates: Requirements 9.4**

### Property 40: Evidence Deletion Completeness

*For any* evidence deletion request, the system should permanently remove the data from all storage locations (local and remote).

**Validates: Requirements 9.5**

### Property 41: Deactivation Authentication

*For any* attempt to deactivate emergency mode, the system should require authentication before allowing deactivation.

**Validates: Requirements 10.1**

### Property 42: Recording Stop Timing

*For any* emergency mode deactivation, audio recording should stop within 1 second.

**Validates: Requirements 10.2**

### Property 43: Location Tracking Stop

*For any* emergency mode deactivation, continuous location tracking should stop immediately.

**Validates: Requirements 10.3**

### Property 44: Safe Notification

*For any* emergency mode deactivation, all emergency contacts should receive a "safe" notification.

**Validates: Requirements 10.4**

### Property 45: Evidence Preservation on Deactivation

*For any* emergency mode deactivation, all recorded evidence (audio and location data) should be saved to Evidence_Storage.

**Validates: Requirements 10.5**

## Error Handling

### Mobile App Error Handling

**Emergency Activation Errors:**
- If emergency mode fails to activate, retry activation immediately and log error
- Display error notification to user with manual retry option
- Ensure partial activation (e.g., recording starts but location fails) still provides core safety features

**Audio Recording Errors:**
- If microphone permission denied, prompt user immediately with explanation
- If storage full, delete oldest non-emergency recordings to make space
- If recording fails mid-emergency, attempt to restart recording and log error
- Ensure existing recorded audio is preserved even if recording fails

**Location Tracking Errors:**
- If location permission denied, prompt user with explanation of safety implications
- If GPS unavailable, fall back to network location, then last known location
- If all location methods fail, continue emergency mode with location marked as "unavailable"
- Log location failures for debugging

**Network Errors:**
- All network operations should have timeout handling (30 seconds max)
- Failed operations should be queued for retry when connectivity restored
- Display offline indicator to user when network unavailable
- Ensure core emergency features work without network

**Storage Errors:**
- If SQLite database corrupted, attempt recovery using backup
- If encryption fails, log error but continue with unencrypted storage (safety over security)
- If storage full, delete oldest synced data to make space
- Regular database integrity checks on app startup

**Authentication Errors:**
- If biometric authentication fails 3 times, fall back to PIN
- If PIN forgotten, provide account recovery through emergency contact verification
- During active emergency, allow deactivation with reduced authentication (safety priority)

### Backend Error Handling

**API Errors:**
- All endpoints should return consistent error format with error codes
- Rate limiting: 429 status with retry-after header
- Validation errors: 400 status with detailed field errors
- Authentication errors: 401 status with clear message
- Server errors: 500 status with error ID for tracking

**Notification Errors:**
- If SMS fails, retry with exponential backoff (3 attempts)
- If all SMS attempts fail, try push notification as fallback
- Log all notification failures for manual follow-up
- Store failed notifications in database for audit trail

**Call System Errors:**
- If Twilio API fails, retry with different provider if available
- If call cannot connect, log error and escalate to authority notification
- If IVR system fails, default to authority notification (safety first)
- Store all call attempts and outcomes for legal records

**Authority Notification Errors:**
- If primary authority contact fails, try backup contact methods
- If all automated methods fail, generate alert for manual intervention
- Never silently fail authority notifications - always escalate
- Log all authority notification attempts with timestamps

**Database Errors:**
- Use database transactions for critical operations
- Implement automatic retry for transient errors
- Regular database backups (every 6 hours)
- Database connection pooling with health checks

**Redis Errors:**
- If Redis unavailable, fall back to PostgreSQL for queuing
- Implement circuit breaker pattern for Redis connections
- Cache failures should not block critical operations
- Regular Redis persistence to disk

## Testing Strategy

### Dual Testing Approach

The Astraa Safety App requires comprehensive testing using both unit tests and property-based tests. These approaches are complementary and both are necessary for ensuring the safety-critical nature of the application.

**Unit Tests:**
- Specific examples demonstrating correct behavior
- Edge cases and error conditions
- Integration points between components
- Platform-specific behavior (Android vs iOS)
- UI interaction flows

**Property-Based Tests:**
- Universal properties that hold for all inputs
- Comprehensive input coverage through randomization
- Invariants that must be maintained across all states
- Round-trip properties for data serialization
- Idempotent operations

### Property-Based Testing Configuration

**Framework Selection:**
- **Flutter/Dart**: Use `faker` for data generation and custom property test framework
- **Node.js/TypeScript**: Use `fast-check` library for property-based testing

**Test Configuration:**
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `Feature: astraa-safety-app, Property {number}: {property_text}`
- Each correctness property must be implemented by a single property-based test

### Testing Priorities

**Critical Path Testing (Highest Priority):**
1. Emergency activation (Properties 1-3)
2. Audio recording (Properties 4-9)
3. Location tracking (Properties 22-27)
4. Offline operation (Properties 28-31)
5. Contact notification (Properties 10-13)

**Secondary Testing:**
1. Automated call system (Properties 14-18)
2. Authority notification (Properties 19-21)
3. Data security (Properties 37-40)
4. Emergency deactivation (Properties 41-45)

**Tertiary Testing:**
1. Contact management (Properties 32-36)
2. UI/UX validation
3. Performance testing
4. Battery usage optimization

### Mobile App Testing

**Unit Test Coverage:**
- Emergency trigger detection (red button and power button)
- Audio recording start/stop
- Location tracking start/stop
- SQLite database operations
- Encryption/decryption operations
- Sync queue management
- Authentication flows
- UI component rendering

**Property Test Coverage:**
- All 45 correctness properties from design document
- Focus on state transitions and invariants
- Test offline/online mode transitions
- Test data persistence and synchronization

**Integration Testing:**
- End-to-end emergency flow (activation → recording → notification → deactivation)
- Offline mode with connectivity restoration
- Background service operation
- Platform-specific features (Android power button, iOS volume button)

**UI Testing:**
- Use Flutter integration tests for critical user flows
- Test emergency activation UI
- Test contact management UI
- Test settings and authentication UI

### Backend Testing

**Unit Test Coverage:**
- API endpoint handlers
- Notification service logic
- Automated call system logic
- Authority notifier logic
- Database models and queries
- Authentication and authorization

**Property Test Coverage:**
- API request/response validation
- Notification retry logic
- Call escalation logic
- Data synchronization logic

**Integration Testing:**
- Full emergency flow from API call to authority notification
- Twilio integration for SMS and calls
- Database transactions and rollbacks
- Redis queue processing

**Load Testing:**
- Simulate multiple concurrent emergencies
- Test notification service under load
- Test database performance with large datasets
- Test Redis queue performance

### Test Data Generation

**For Property-Based Tests:**
- Generate random emergency IDs, user IDs, timestamps
- Generate random location coordinates (valid lat/long ranges)
- Generate random phone numbers (valid formats)
- Generate random audio file metadata
- Generate random app states (online/offline, authenticated/unauthenticated)
- Generate random contact lists (0-10 contacts)

**Edge Cases to Include:**
- Empty contact lists
- Maximum contact lists (10 contacts)
- Extremely long audio recordings
- Rapid emergency activation/deactivation cycles
- Network connectivity flapping
- GPS signal loss and recovery
- Storage near capacity
- Battery low scenarios

### Continuous Integration

**CI Pipeline:**
1. Run all unit tests on every commit
2. Run property-based tests on every pull request
3. Run integration tests on staging environment
4. Run load tests weekly
5. Generate code coverage reports (target: 80%+ for critical paths)

**Automated Checks:**
- Linting and code formatting
- Security vulnerability scanning
- Dependency updates
- Performance regression detection
- Battery usage monitoring

### Manual Testing

**Safety-Critical Scenarios:**
- Real-world emergency simulation with test users
- Test in various network conditions (WiFi, 4G, 3G, offline)
- Test in various locations (urban, rural, indoor, outdoor)
- Test with different device models and OS versions
- Test battery drain during extended emergency sessions
- Test with accessibility features enabled

**Compliance Testing:**
- Verify emergency services integration
- Test data privacy and encryption
- Verify legal requirements for evidence storage
- Test GDPR compliance for data deletion
