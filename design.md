# Design Document: Nivasa AI - Living Infrastructure Intelligence

## Overview

Nivasa AI is a distributed, offline-first system designed to monitor rural infrastructure health through multiple input channels (voice, SMS, mobile app) and provide actionable maintenance recommendations. The architecture prioritizes accessibility for low-connectivity environments, multi-lingual support, and community empowerment through local stewardship.

The system consists of three primary layers:
1. **Input Layer**: Multi-channel data collection (voice calls, SMS, mobile app)
2. **Processing Layer**: AI-powered analysis, failure prediction, and recommendation generation
3. **Output Layer**: Alerts, reports, and repair guidance delivery

Key design principles:
- **Offline-first**: Core functionality works without internet connectivity
- **Voice-first**: Primary interface is voice calls in local languages
- **Community-centric**: Empowers local stewards rather than relying on external contractors
- **Lightweight**: Runs on basic smartphones and feature phones
- **Privacy-preserving**: Anonymizes user data while maintaining infrastructure insights

## Architecture

### System Components

```mermaid
graph TB
    subgraph "Input Channels"
        A[Voice Call System]
        B[SMS Gateway]
        C[Mobile App]
    end
    
    subgraph "Edge Layer - Local Sync Nodes"
        D[Voice Processor]
        E[Message Parser]
        F[Offline Cache]
    end
    
    subgraph "Core Processing Layer"
        G[NLU Engine]
        H[Failure Detection Service]
        I[Prediction Model]
        J[Recommendation Engine]
        K[Usage Analytics]
    end
    
    subgraph "Data Layer"
        L[Asset Database]
        M[Signal History]
        N[User Profiles]
        O[Repair Knowledge Base]
    end
    
    subgraph "Output Layer"
        P[Alert Service]
        Q[Report Generator]
        R[Notification Dispatcher]
    end
    
    A --> D
    B --> E
    C --> F
    
    D --> G
    E --> G
    F --> G
    
    G --> H
    H --> I
    H --> J
    I --> J
    
    H --> L
    H --> M
    J --> O
    K --> M
    
    J --> P
    K --> Q
    P --> R
    Q --> R
    
    R --> A
    R --> B
    R --> C
```

### Deployment Architecture

The system uses a hub-and-spoke model optimized for rural connectivity:

- **Central Hub**: Cloud-based processing and analytics (hosted in India for data sovereignty)
- **District Nodes**: Edge servers at district headquarters for regional coordination
- **Village Sync Points**: Lightweight sync nodes at panchayat offices or community centers
- **Mobile Clients**: Apps on steward and administrator devices with offline capabilities

### Technology Stack Considerations

**Voice Processing:**
- Speech-to-text engines with Indic language support (Hindi, Tamil, Telugu, Bengali, Marathi)
- Acoustic models trained on rural accents and background noise
- Telephony integration via IVR systems compatible with Indian telecom networks

**Mobile Platform:**
- Progressive Web App (PWA) for broad device compatibility
- Native apps for Android (primary) with minimal SDK requirements (Android 5.0+)
- Offline-first architecture using local storage and background sync

**Backend Services:**
- Microservices architecture for scalability
- Message queues for asynchronous processing
- Time-series database for usage patterns
- Document store for unstructured reports

**AI/ML Components:**
- Lightweight models deployable to edge devices
- Federated learning for privacy-preserving model updates
- Rule-based systems combined with ML for interpretability

## Components and Interfaces

### 1. Voice Call System

**Purpose**: Primary input channel for users to report infrastructure issues via phone calls.

**Interface**:
```
VoiceCallSystem:
  + receiveCall(phoneNumber: String, language: String): CallSession
  + recordAudio(session: CallSession): AudioRecording
  + playPrompt(session: CallSession, promptId: String): void
  + confirmInput(session: CallSession, summary: String): Boolean
  + endCall(session: CallSession): void
```

**Behavior**:
- Accepts incoming calls on designated toll-free or local numbers
- Detects caller language through initial prompt or automatic detection
- Records user voice input with noise filtering
- Plays back confirmation summaries
- Handles call drops gracefully with callback options

### 2. Voice Processor

**Purpose**: Converts voice recordings to structured data about infrastructure issues.

**Interface**:
```
VoiceProcessor:
  + transcribe(audio: AudioRecording, language: String): Transcript
  + extractEntities(transcript: Transcript): ExtractedData
  + classifyIssue(data: ExtractedData): IssueClassification
  + calculateConfidence(data: ExtractedData): Float
```

**Data Structures**:
```
ExtractedData:
  - assetType: String (e.g., "water_point", "toilet", "road")
  - location: Location (village, landmark, GPS if available)
  - issueDescription: String
  - severity: String (user-indicated or inferred)
  - timestamp: DateTime

IssueClassification:
  - category: String (e.g., "broken", "leaking", "blocked")
  - confidence: Float (0.0 to 1.0)
  - suggestedAssetId: String (if matched to known asset)
```

**Behavior**:
- Transcribes audio using language-specific models
- Extracts key entities (asset type, location, problem description)
- Maps colloquial terms to standard categories
- Returns confidence scores for validation

### 3. SMS Gateway

**Purpose**: Processes text-based status updates and simple commands.

**Interface**:
```
SMSGateway:
  + receiveMessage(phoneNumber: String, content: String): SMSMessage
  + parseCommand(message: SMSMessage): Command
  + sendResponse(phoneNumber: String, message: String): void
```

**Command Format**:
```
SMS Command Structure:
  <FACILITY_CODE> <STATUS_KEYWORD> [OPTIONAL_DETAILS]
  
Examples:
  "WP123 BROKEN pump not working"
  "TOILET45 OK cleaned today"
  "ROAD12 DAMAGED pothole near school"
```

**Behavior**:
- Parses structured SMS commands
- Validates facility codes against asset database
- Sends confirmation messages with tracking IDs
- Handles malformed messages with help text

### 4. Mobile App (Offline-First)

**Purpose**: Rich interface for stewards and administrators with offline capabilities.

**Interface**:
```
MobileApp:
  + submitReport(report: Report): TrackingId
  + viewAssets(filters: AssetFilters): List<Asset>
  + acceptTask(taskId: String): Task
  + updateTaskStatus(taskId: String, status: TaskStatus, photos: List<Photo>): void
  + syncData(): SyncResult
```

**Offline Storage**:
- Asset database snapshot (updated weekly or on-demand)
- Repair knowledge base (guides, videos, diagrams)
- Pending submissions queue
- User's assigned area data

**Behavior**:
- Operates fully offline for core functions
- Queues submissions when offline
- Syncs automatically when connectivity detected
- Shows sync status and last update time

### 5. NLU Engine (Natural Language Understanding)

**Purpose**: Processes natural language inputs to extract structured information.

**Interface**:
```
NLUEngine:
  + processInput(text: String, language: String, context: Context): Intent
  + extractSlots(text: String, intent: Intent): Map<String, Value>
  + disambiguate(candidates: List<Entity>, context: Context): Entity
```

**Supported Intents**:
- ReportFailure
- RequestStatus
- ConfirmRepair
- AskForHelp
- ProvideUpdate

**Behavior**:
- Identifies user intent from natural language
- Extracts slot values (asset type, location, problem)
- Handles ambiguity through context and clarification
- Supports code-mixing (e.g., Hindi-English)

### 6. Failure Detection Service

**Purpose**: Identifies infrastructure failures from signals and usage patterns.

**Interface**:
```
FailureDetectionService:
  + analyzeSignal(signal: HumanSignal): FailureEvent?
  + detectUsageAnomaly(assetId: String, window: TimeWindow): Anomaly?
  + correlateSignals(signals: List<HumanSignal>): List<FailureEvent>
  + calculateFunctionalityScore(assetId: String): Float
```

**Detection Rules**:
```
Rule 1: Multiple Reports
  IF count(signals for asset within 48h) >= 3
  THEN create FailureEvent with HIGH confidence

Rule 2: Usage Drop
  IF current_usage < (avg_usage * 0.5) for 7 days
  THEN create FailureEvent with MEDIUM confidence

Rule 3: Zero Usage
  IF usage == 0 for 14 consecutive days
  THEN flag for investigation

Rule 4: Functionality Score
  IF functionality_score < 40
  THEN create CRITICAL alert
```

**Behavior**:
- Continuously monitors incoming signals
- Analyzes usage pattern deviations
- Correlates multiple signals about same asset
- Calculates real-time functionality scores

### 7. Prediction Model

**Purpose**: Forecasts potential failures before they occur.

**Interface**:
```
PredictionModel:
  + predictNextFailure(assetId: String): Prediction
  + identifyRiskFactors(assetId: String): List<RiskFactor>
  + calculateRiskScore(assetId: String, timeHorizon: Duration): Float
  + updateModel(newData: TrainingData): void
```

**Prediction Approach**:
- Time-series analysis of historical failure patterns
- Seasonal factor incorporation (monsoon, summer)
- Asset age and maintenance history
- Similar asset comparison (clustering)

**Model Features**:
- Days since last failure
- Days since last maintenance
- Usage intensity
- Asset age
- Environmental factors (season, weather)
- Similar asset failure rates

**Behavior**:
- Generates failure probability for next 30/60/90 days
- Identifies contributing risk factors
- Updates predictions as new data arrives
- Provides confidence intervals

### 8. Recommendation Engine

**Purpose**: Generates practical, cost-effective repair recommendations.

**Interface**:
```
RecommendationEngine:
  + generateRecommendations(failure: FailureEvent): List<Recommendation>
  + rankByFeasibility(recommendations: List<Recommendation>, context: Context): List<Recommendation>
  + estimateCost(recommendation: Recommendation, location: Location): CostEstimate
  + getRepairGuide(recommendation: Recommendation, language: String): RepairGuide
```

**Recommendation Structure**:
```
Recommendation:
  - id: String
  - title: String
  - description: String
  - skillLevel: Enum (BASIC, INTERMEDIATE, EXPERT)
  - estimatedCost: CostEstimate
  - materials: List<Material>
  - tools: List<Tool>
  - estimatedTime: Duration
  - stepByStepGuide: RepairGuide
  - canStewardPerform: Boolean
  - priority: Enum (CRITICAL, HIGH, MEDIUM, LOW)

CostEstimate:
  - materials: Float
  - labor: Float
  - transportation: Float
  - total: Float
  - currency: String (INR)
  - confidence: Float
```

**Behavior**:
- Matches failure types to repair knowledge base
- Generates multiple repair options when available
- Ranks by cost-effectiveness and local feasibility
- Adjusts recommendations based on local material availability
- Provides detailed guides in local languages

### 9. Usage Analytics Service

**Purpose**: Analyzes infrastructure usage patterns over time.

**Interface**:
```
UsageAnalyticsService:
  + recordUsage(assetId: String, timestamp: DateTime, intensity: Float): void
  + calculateTrends(assetId: String, period: TimePeriod): Trends
  + compareAssets(assetIds: List<String>, metric: Metric): Comparison
  + detectSeasonality(assetId: String): SeasonalPattern?
  + generateUsageReport(filters: ReportFilters): Report
```

**Usage Metrics**:
- Daily/weekly/monthly usage counts
- Peak usage times
- Usage intensity (light, moderate, heavy)
- Utilization rate (actual vs. expected)
- Trend direction (increasing, stable, decreasing)

**Behavior**:
- Aggregates usage data at multiple time scales
- Identifies seasonal patterns
- Compares similar assets across locations
- Flags underutilized infrastructure
- Generates visualizations for reports

### 10. Alert Service

**Purpose**: Manages and dispatches prioritized alerts to stakeholders.

**Interface**:
```
AlertService:
  + createAlert(failure: FailureEvent, priority: Priority): Alert
  + prioritizeAlerts(alerts: List<Alert>): List<Alert>
  + dispatchAlert(alert: Alert, recipients: List<User>): void
  + escalateAlert(alertId: String): void
  + closeAlert(alertId: String, resolution: Resolution): void
```

**Priority Calculation**:
```
Priority Score = (Impact * Urgency * Population) / Time_Since_Failure

Impact Weights:
  - Water supply: 10
  - Sanitation: 9
  - Healthcare: 9
  - Roads: 6
  - Lighting: 4

Urgency Levels:
  - CRITICAL: Immediate health/safety risk
  - HIGH: Significant daily disruption
  - MEDIUM: Moderate inconvenience
  - LOW: Minor issue or cosmetic
```

**Behavior**:
- Creates alerts from failure events
- Calculates priority scores
- Routes alerts to appropriate stakeholders
- Escalates unaddressed alerts after 24 hours
- Tracks alert lifecycle (created, assigned, resolved)

### 11. Asset Database

**Purpose**: Central repository for all infrastructure asset information.

**Schema**:
```
Asset:
  - id: String (unique identifier)
  - type: Enum (WATER_POINT, TOILET, ROAD, DRAINAGE, SOLAR_LIGHT, etc.)
  - location: Location (GPS, village, landmark)
  - installationDate: Date
  - lastMaintenanceDate: Date
  - status: Enum (FUNCTIONAL, DEGRADED, NON_FUNCTIONAL, UNKNOWN)
  - functionalityScore: Float (0-100)
  - assignedSteward: String (steward ID)
  - usageHistory: List<UsageRecord>
  - failureHistory: List<FailureEvent>
  - maintenanceHistory: List<MaintenanceRecord>
  - metadata: Map<String, String>

Location:
  - gps: Coordinates (optional)
  - village: String
  - district: String
  - state: String
  - landmark: String
  - directions: String
```

**Behavior**:
- Stores comprehensive asset information
- Maintains historical records
- Supports spatial queries (nearby assets)
- Tracks asset lifecycle
- Enables asset comparison and analytics

### 12. Repair Knowledge Base

**Purpose**: Repository of repair procedures, guides, and best practices.

**Structure**:
```
RepairGuide:
  - id: String
  - assetType: String
  - issueType: String
  - title: String
  - description: String
  - steps: List<RepairStep>
  - materials: List<Material>
  - tools: List<Tool>
  - skillLevel: Enum
  - estimatedDuration: Duration
  - safetyWarnings: List<String>
  - mediaAssets: List<MediaAsset> (images, videos)
  - translations: Map<Language, TranslatedContent>

RepairStep:
  - stepNumber: Int
  - instruction: String
  - image: String (URL or local path)
  - video: String (optional)
  - tips: List<String>
  - commonMistakes: List<String>
```

**Behavior**:
- Provides searchable repair procedures
- Supports multiple languages
- Includes visual aids (photos, diagrams, videos)
- Downloadable for offline access
- Community-contributed improvements

## Data Models

### Core Entities

**HumanSignal**:
```
HumanSignal:
  - id: String
  - userId: String (anonymized)
  - assetId: String
  - signalType: Enum (VOICE, SMS, APP, USAGE)
  - timestamp: DateTime
  - content: SignalContent
  - location: Location
  - confidence: Float
  - processed: Boolean
  - relatedFailureEvent: String (optional)

SignalContent:
  - rawData: String (transcript, SMS text, etc.)
  - extractedData: ExtractedData
  - audioRecording: String (URL, if applicable)
```

**FailureEvent**:
```
FailureEvent:
  - id: String
  - assetId: String
  - detectedAt: DateTime
  - detectionMethod: Enum (SIGNAL_CORRELATION, USAGE_ANOMALY, PREDICTION)
  - severity: Enum (CRITICAL, HIGH, MEDIUM, LOW)
  - confidence: Float
  - description: String
  - affectedPopulation: Int
  - relatedSignals: List<String> (signal IDs)
  - status: Enum (OPEN, ASSIGNED, IN_PROGRESS, RESOLVED, CLOSED)
  - assignedTo: String (steward ID, optional)
  - resolution: Resolution (optional)
```

**Recommendation**:
```
Recommendation:
  - id: String
  - failureEventId: String
  - title: String
  - description: String
  - repairGuideId: String
  - skillLevel: Enum (BASIC, INTERMEDIATE, EXPERT)
  - costEstimate: CostEstimate
  - feasibilityScore: Float
  - priority: Int
  - canStewardPerform: Boolean
  - estimatedDuration: Duration
```

**Task**:
```
Task:
  - id: String
  - failureEventId: String
  - recommendationId: String
  - assignedTo: String (steward ID)
  - assignedAt: DateTime
  - status: Enum (ASSIGNED, ACCEPTED, IN_PROGRESS, COMPLETED, VERIFIED)
  - acceptedAt: DateTime (optional)
  - completedAt: DateTime (optional)
  - actualCost: Float (optional)
  - beforePhotos: List<String>
  - afterPhotos: List<String>
  - notes: String
  - verifiedBy: String (admin ID, optional)
```

**User**:
```
User:
  - id: String
  - phoneNumber: String (hashed)
  - role: Enum (COMMUNITY_MEMBER, STEWARD, ADMINISTRATOR, AGENCY)
  - name: String
  - assignedArea: Location (for stewards/admins)
  - preferredLanguage: String
  - registeredAt: DateTime
  - lastActive: DateTime
  - stats: UserStats (for stewards)

UserStats:
  - tasksCompleted: Int
  - successRate: Float
  - averageResponseTime: Duration
  - communityRating: Float
```

**Alert**:
```
Alert:
  - id: String
  - failureEventId: String
  - priority: Enum (CRITICAL, HIGH, MEDIUM, LOW)
  - priorityScore: Float
  - createdAt: DateTime
  - recipients: List<String> (user IDs)
  - dispatchedAt: DateTime
  - acknowledgedBy: List<String>
  - escalatedAt: DateTime (optional)
  - closedAt: DateTime (optional)
  - message: String
  - actionRequired: String
```

### Data Flow Examples

**Example 1: Voice Report Flow**
```
1. User calls system → VoiceCallSystem.receiveCall()
2. System records audio → VoiceCallSystem.recordAudio()
3. Audio transcribed → VoiceProcessor.transcribe()
4. Entities extracted → VoiceProcessor.extractEntities()
5. Issue classified → VoiceProcessor.classifyIssue()
6. HumanSignal created and stored
7. FailureDetectionService analyzes signal
8. If failure detected → FailureEvent created
9. RecommendationEngine generates recommendations
10. AlertService creates and dispatches alerts
11. User receives confirmation via voice playback
```

**Example 2: Steward Task Completion Flow**
```
1. Steward receives alert → AlertService.dispatchAlert()
2. Steward views task details → MobileApp.viewTask()
3. Steward accepts task → MobileApp.acceptTask()
4. Steward accesses repair guide (offline)
5. Steward performs repair
6. Steward uploads photos → MobileApp.updateTaskStatus()
7. Task marked complete → Task.status = COMPLETED
8. FailureEvent updated → FailureEvent.status = RESOLVED
9. Alert closed → AlertService.closeAlert()
10. Asset status updated → Asset.status = FUNCTIONAL
11. Steward stats updated → UserStats incremented
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Property 1: Report Data Completeness

*For any* user report submitted through voice, SMS, or mobile app, the system should capture and store all required fields (asset identifier, location, issue description, timestamp, and user contact).

**Validates: Requirements 1.1, 1.2, 1.3**

### Property 2: Tracking ID Uniqueness

*For any* set of submitted reports, all assigned tracking IDs must be unique across the entire system.

**Validates: Requirements 1.5**

### Property 3: Usage Decline Detection

*For any* Infrastructure_Asset with usage data, if the current 7-day average usage is less than 50% of the previous 7-day average, the system should flag the asset as potentially non-functional.

**Validates: Requirements 2.1**

### Property 4: Signal Correlation for Failure Detection

*For any* Infrastructure_Asset that receives 3 or more Human_Signals within a 48-hour window, the system should create a FailureEvent.

**Validates: Requirements 2.2**

### Property 5: Functionality Score Alerting

*For any* Infrastructure_Asset with a Functionality_Score below 40, the system should generate a CRITICAL priority Alert.

**Validates: Requirements 2.4**

### Property 6: Recommendation Generation

*For any* FailureEvent created in the system, at least one Repair_Recommendation must be generated with all required fields (cost estimate, materials list, skill level, and repair guide reference).

**Validates: Requirements 3.1, 3.2**

### Property 7: Recommendation Ranking

*For any* FailureEvent with multiple Repair_Recommendations, the recommendations should be ordered by feasibility score (descending), such that more cost-effective and locally feasible options appear first.

**Validates: Requirements 3.3**

### Property 8: Steward Capability Indication

*For any* Repair_Recommendation, the canStewardPerform field should be true if and only if the skillLevel is BASIC or INTERMEDIATE.

**Validates: Requirements 3.4**

### Property 9: Repair Guide Completeness

*For any* Repair_Recommendation, the associated RepairGuide must contain at least one step, a materials list, and content in at least one supported language.

**Validates: Requirements 3.5**

### Property 10: Geographic Alert Routing

*For any* FailureEvent occurring at a location, all Community_Stewards whose assigned area includes that location should receive an Alert.

**Validates: Requirements 4.1, 7.1**

### Property 11: Task Acceptance Data Access

*For any* Task accepted by a Community_Steward, the steward should have access to the complete RepairGuide including steps, materials, tools, and visual aids.

**Validates: Requirements 4.2**

### Property 12: Task Completion Updates Asset Status

*For any* Task marked as COMPLETED, the associated Infrastructure_Asset status should be updated to FUNCTIONAL and the related FailureEvent should be marked as RESOLVED.

**Validates: Requirements 4.3, 7.5**

### Property 13: Steward Statistics Accuracy

*For any* Community_Steward, their displayed statistics (tasks completed, success rate, average response time) should match the calculated values from their complete task history.

**Validates: Requirements 4.4**

### Property 14: Usage Trend Calculation

*For any* Infrastructure_Asset with usage history, the system should calculate and provide daily, weekly, and monthly usage trends based on the recorded usage data.

**Validates: Requirements 5.1**

### Property 15: Consecutive Zero-Usage Flagging

*For any* Infrastructure_Asset with zero recorded usage for 14 or more consecutive days, the system should flag it for investigation.

**Validates: Requirements 5.2**

### Property 16: Performance Outlier Detection

*For any* set of similar Infrastructure_Assets (same type, similar location characteristics), assets with Functionality_Scores more than 2 standard deviations from the mean should be identified as outliers.

**Validates: Requirements 5.3**

### Property 17: SMS Command Parsing

*For any* valid SMS message following the format "<FACILITY_CODE> <STATUS_KEYWORD> [DETAILS]", the system should correctly parse the facility code, status keyword, and optional details.

**Validates: Requirements 6.2**

### Property 18: Language Consistency in Responses

*For any* user interaction, all system responses (voice, SMS, app notifications) should be in the same language as the user's selected or detected language preference.

**Validates: Requirements 6.4**

### Property 19: Offline Queue and Sync

*For any* user action performed while offline (report submission, task update, photo upload), the action should be queued locally and automatically synced when connectivity is restored, with critical updates (completed repairs, new failures) synced before non-critical data.

**Validates: Requirements 6.5, 9.2, 9.5**

### Property 20: Alert Priority Classification

*For any* FailureEvent, the generated Alert priority should be CRITICAL if the asset type is WATER_POINT or TOILET, HIGH if it affects more than 100 people, MEDIUM if it affects 20-100 people, and LOW otherwise.

**Validates: Requirements 7.2**

### Property 21: Alert Ranking

*For any* set of open Alerts, they should be ranked by priority score, where priority score is calculated as (impact_weight × urgency_factor × affected_population) / hours_since_failure.

**Validates: Requirements 7.3**

### Property 22: Alert Escalation

*For any* Alert that remains in OPEN or ASSIGNED status for more than 24 hours, the system should escalate it by notifying higher-level Administrators.

**Validates: Requirements 7.4**

### Property 23: Voice Recording Anonymization

*For any* stored voice recording, the associated user identifier should be anonymized (hashed or pseudonymized) such that the recording cannot be directly linked to a specific phone number or personal identity.

**Validates: Requirements 8.2**

### Property 24: Access Audit Logging

*For any* Administrator access to user reports or sensitive data, an audit log entry should be created containing the administrator ID, accessed resource ID, timestamp, and action type.

**Validates: Requirements 8.3**

### Property 25: Data Deletion with Retention

*For any* user data deletion request, all personally identifiable information should be removed from the system while infrastructure-related data (asset status, issue descriptions, repair outcomes) should be retained in anonymized form.

**Validates: Requirements 8.4**

### Property 26: Offline Data Display with Timestamp

*For any* Infrastructure_Asset viewed in offline mode, the displayed data should include a "last synced" timestamp indicating when the data was last updated from the server.

**Validates: Requirements 9.3**

### Property 27: Regional Report Aggregation

*For any* regional report request, the system should aggregate Functionality_Scores by grouping all Infrastructure_Assets by type and location, calculating mean, median, and distribution statistics for each group.

**Validates: Requirements 10.1**

### Property 28: Repair Effectiveness Metrics

*For any* set of completed repairs, the system should calculate average time-to-repair (time from FailureEvent creation to Task completion) and success rate (percentage of repairs where asset remains functional for 30+ days) grouped by asset type.

**Validates: Requirements 10.2**

### Property 29: Trend Comparison Across Periods

*For any* two time periods, the system should calculate and compare infrastructure health metrics (average Functionality_Score, failure rate, repair completion rate) showing the delta and percentage change between periods.

**Validates: Requirements 10.3**

### Property 30: Low-Confidence Clarification

*For any* Voice_Input processing result with confidence score below 0.7, the system should initiate a clarification workflow by asking the user to confirm or provide additional details.

**Validates: Requirements 11.4**

### Property 31: Voice Processing Confirmation

*For any* Voice_Input successfully processed with confidence above 0.7, the system should generate and play back a summary of the extracted information for user confirmation before creating a HumanSignal record.

**Validates: Requirements 11.5**

### Property 32: Cost Variance Calculation

*For any* completed Task with both estimated cost and actual cost recorded, the system should calculate the variance as (actual_cost - estimated_cost) / estimated_cost and flag variances exceeding ±30% for review.

**Validates: Requirements 12.2**

### Property 33: High-Cost Asset Identification

*For any* analysis period and asset type, the system should identify and rank assets by total maintenance cost, highlighting those in the top 20% as high-maintenance assets.

**Validates: Requirements 12.3**

### Property 34: Budget Threshold Alerting

*For any* region with a defined budget limit, when the sum of allocated repair costs reaches 80% of the budget limit, the system should generate an Alert to all Administrators responsible for that region.

**Validates: Requirements 12.4**

### Property 35: Cost Report Breakdown

*For any* cost report generated, expenses should be categorized and summed into three categories: materials, labor, and transportation, with each category's total and percentage of overall cost displayed.

**Validates: Requirements 12.5**

## Error Handling

### Error Categories

**1. Input Validation Errors**
- Invalid facility codes in SMS messages
- Malformed voice input or unintelligible audio
- Missing required fields in app submissions
- Out-of-range values (negative costs, future dates)

**Handling Strategy**:
- Return user-friendly error messages in the user's language
- Provide examples of correct format
- For voice: ask clarifying questions
- For SMS: send help text with command format
- For app: show inline validation with suggestions

**2. Data Processing Errors**
- NLU extraction confidence below threshold
- Asset not found for given facility code
- Ambiguous location references
- Conflicting signals for same asset

**Handling Strategy**:
- Log errors with context for debugging
- Initiate clarification workflows for ambiguous inputs
- Suggest similar assets for unmatched facility codes
- Use confidence scores to flag uncertain data for manual review

**3. System Errors**
- Database connection failures
- External service timeouts (SMS gateway, voice provider)
- Model inference failures
- Storage capacity issues

**Handling Strategy**:
- Implement retry logic with exponential backoff
- Queue operations for later processing when services unavailable
- Fallback to cached data for read operations
- Alert system administrators for critical failures
- Maintain system health dashboard

**4. Offline/Connectivity Errors**
- Network unavailable during sync
- Partial data transfer failures
- Sync conflicts (same asset updated offline and online)

**Handling Strategy**:
- Queue all operations locally with timestamps
- Implement conflict resolution (last-write-wins with manual review option)
- Retry sync automatically when connectivity detected
- Show clear offline indicators in UI
- Preserve user work even if sync fails

**5. Authorization/Security Errors**
- Unauthorized access attempts
- Invalid authentication tokens
- Attempts to access data outside assigned area
- Suspicious activity patterns

**Handling Strategy**:
- Log all security events with details
- Return generic error messages (avoid leaking information)
- Implement rate limiting for repeated failures
- Alert administrators for suspicious patterns
- Enforce principle of least privilege

### Error Recovery Patterns

**Graceful Degradation**:
- If prediction model fails, fall back to rule-based detection
- If voice processing fails, offer SMS or app alternatives
- If real-time alerts fail, batch notifications when service restored
- If recommendations unavailable, provide generic repair guides

**Data Consistency**:
- Use transactions for multi-step operations
- Implement idempotent operations for safe retries
- Maintain audit trail for all state changes
- Regular data integrity checks and reconciliation

**User Communication**:
- Clear error messages without technical jargon
- Actionable guidance on how to resolve issues
- Status updates for long-running operations
- Confirmation of successful recovery

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing as complementary approaches:

**Unit Tests**: Focus on specific examples, edge cases, and error conditions. These validate concrete scenarios and integration points between components.

**Property Tests**: Verify universal properties across all inputs through randomized testing. These catch edge cases that might not be considered in manual test case design.

Together, these approaches provide comprehensive coverage: unit tests catch concrete bugs in specific scenarios, while property tests verify general correctness across the input space.

### Property-Based Testing Configuration

**Framework Selection**:
- Python: Use Hypothesis library
- TypeScript/JavaScript: Use fast-check library
- Java: Use jqwik library

**Test Configuration**:
- Minimum 100 iterations per property test (due to randomization)
- Each property test must reference its design document property
- Tag format: `# Feature: nivasa-ai, Property {number}: {property_text}`

**Example Property Test Structure** (Python with Hypothesis):
```python
from hypothesis import given, strategies as st
import pytest

@given(
    asset_id=st.text(min_size=1),
    signals=st.lists(
        st.builds(HumanSignal, ...),
        min_size=3,
        max_size=10
    )
)
def test_signal_correlation_creates_failure_event(asset_id, signals):
    """
    Feature: nivasa-ai, Property 4: Signal Correlation for Failure Detection
    
    For any Infrastructure_Asset that receives 3 or more Human_Signals 
    within a 48-hour window, the system should create a FailureEvent.
    """
    # Arrange: Set all signals to same asset and within 48h window
    base_time = datetime.now()
    for i, signal in enumerate(signals):
        signal.assetId = asset_id
        signal.timestamp = base_time + timedelta(hours=i)
    
    # Act: Process signals
    failure_detection_service.process_signals(signals)
    
    # Assert: FailureEvent should exist for this asset
    failure_events = failure_detection_service.get_failure_events(asset_id)
    assert len(failure_events) >= 1
    assert failure_events[0].assetId == asset_id
```

### Unit Testing Strategy

**Component-Level Tests**:
- Voice Processor: Test transcription and entity extraction with sample audio/transcripts
- SMS Gateway: Test command parsing with valid and invalid formats
- Failure Detection: Test detection rules with specific usage patterns
- Recommendation Engine: Test recommendation generation and ranking
- Alert Service: Test priority calculation and routing logic

**Integration Tests**:
- End-to-end flow: Voice report → Failure detection → Recommendation → Alert
- Offline sync: Submit offline → Verify queue → Restore connectivity → Verify sync
- Multi-language: Submit in each supported language → Verify correct processing
- Steward workflow: Accept task → Complete repair → Verify status updates

**Edge Cases and Error Conditions**:
- Empty or whitespace-only inputs
- Extremely long text inputs (SMS, voice transcripts)
- Invalid facility codes
- Assets with no usage history
- Simultaneous updates to same asset
- Network failures during critical operations
- Malformed data in database

**Performance Tests**:
- Response time for report submission (< 30 seconds)
- Recommendation generation time (< 2 minutes)
- Alert dispatch time (< 5 minutes for assigned stewards)
- Sync performance with large offline queues
- Concurrent user load testing

### Test Data Generation

**Synthetic Data**:
- Generate realistic asset distributions across villages
- Create usage patterns with seasonal variations
- Simulate failure events with various severities
- Generate multi-language voice transcripts

**Anonymized Real Data**:
- Use anonymized production data for model validation
- Test with actual voice recordings (consent obtained)
- Validate against real usage patterns
- Benchmark prediction accuracy with historical failures

### Continuous Testing

**Automated Test Execution**:
- Run all unit tests on every commit
- Run property tests nightly (due to longer execution time)
- Run integration tests before deployment
- Monitor test coverage (target: >80% for critical paths)

**Production Monitoring**:
- Track actual vs. predicted failure rates
- Monitor recommendation acceptance rates
- Measure alert response times
- Collect user feedback on accuracy

**Model Validation**:
- Regular evaluation of NLU extraction accuracy
- Prediction model performance tracking
- A/B testing for recommendation ranking algorithms
- Continuous retraining with new data
