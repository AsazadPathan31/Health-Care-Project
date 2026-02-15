# Design Document: Healthcare AI Assistant System

## Overview

The Healthcare AI Assistant System is a comprehensive web-based platform that provides AI-powered clinical decision support, drug interaction analysis, and unified patient health record management. The system operates through a Streamlit-based interface with two distinct modes: General Mode for patient-oriented healthcare guidance and Doctor Mode for clinical decision support.

The architecture follows a modular design with clear separation between the user interface, business logic, and data access layers. The system integrates with multiple external APIs including FDA OpenFDA, RxNorm, DrugBank, and India's ABHA (Ayushman Bharat Health Account) infrastructure for comprehensive healthcare data access.

## Architecture

The system follows a three-tier architecture:

```mermaid
graph TB
    subgraph "Presentation Layer"
        UI[Streamlit Web Interface]
        GM[General Mode UI]
        DM[Doctor Mode UI]
    end
    
    subgraph "Business Logic Layer"
        DIC[Drug Interaction Checker]
        CDE[Clinical Decision Engine]
        PRE[Patient Record Engine]
        NLP[NLP Engine]
        PCM[Procedure Code Manager]
    end
    
    subgraph "Data Access Layer"
        API[API Gateway]
        CACHE[Data Cache]
        EXT[External APIs]
    end
    
    subgraph "External Services"
        FDA[OpenFDA API]
        RX[RxNorm API]
        DB[DrugBank API]
        ABHA[ABHA API]
        MED[Medical Databases]
    end
    
    UI --> GM
    UI --> DM
    GM --> DIC
    GM --> CDE
    DM --> DIC
    DM --> CDE
    DM --> PRE
    DIC --> API
    CDE --> API
    PRE --> NLP
    PRE --> API
    PCM --> API
    API --> CACHE
    API --> EXT
    EXT --> FDA
    EXT --> RX
    EXT --> DB
    EXT --> ABHA
    EXT --> MED
```

### Key Architectural Principles

1. **Separation of Concerns**: Clear boundaries between UI, business logic, and data access
2. **API-First Design**: All external integrations through standardized APIs
3. **Caching Strategy**: Intelligent caching for frequently accessed medical data
4. **Error Resilience**: Graceful degradation when external services are unavailable
5. **Security by Design**: HIPAA-compliant data handling and secure API communications

## Components and Interfaces

### 1. Streamlit Web Interface

**Purpose**: Primary user interface providing mode selection and feature access

**Key Features**:
- Mode switching between General and Doctor modes
- Session state management
- Responsive design for various screen sizes
- Real-time updates and interactive elements

**Interface**:
```python
class StreamlitInterface:
    def render_mode_selector() -> str
    def render_general_mode() -> None
    def render_doctor_mode() -> None
    def manage_session_state() -> None
    def handle_mode_transition(new_mode: str) -> None
```

### 2. Drug Interaction Checker

**Purpose**: Analyzes medication combinations for potential adverse interactions

**Key Features**:
- Multi-drug interaction analysis
- Severity classification (Minor, Moderate, Major, Contraindicated)
- Alternative medication suggestions
- Integration with RxNorm and DrugBank APIs

**Interface**:
```python
class DrugInteractionChecker:
    def analyze_interactions(medications: List[str]) -> InteractionResult
    def validate_medication_names(medications: List[str]) -> ValidationResult
    def get_severity_classification(interaction: Interaction) -> SeverityLevel
    def suggest_alternatives(problematic_drug: str) -> List[Alternative]
```

### 3. Clinical Decision Engine

**Purpose**: Provides AI-powered clinical recommendations and decision support

**Key Features**:
- Symptom-based diagnostic suggestions
- Test recommendations based on clinical presentation
- Prescription guidance with dosage information
- Evidence-based rationales for recommendations

**Interface**:
```python
class ClinicalDecisionEngine:
    def generate_diagnostic_suggestions(symptoms: List[str]) -> List[Diagnosis]
    def recommend_tests(symptoms: List[str], patient_context: PatientContext) -> List[Test]
    def suggest_prescriptions(condition: str, patient_context: PatientContext) -> List[Prescription]
    def provide_rationale(recommendation: Recommendation) -> str
    def flag_specialist_referral(case: ClinicalCase) -> bool
```

### 4. Patient Record Engine

**Purpose**: Manages unified patient health records from multiple sources

**Key Features**:
- ABHA ID integration for patient identification
- Multi-source data consolidation
- Longitudinal health record generation
- Real-time data availability

**Interface**:
```python
class PatientRecordEngine:
    def retrieve_patient_by_abha(abha_id: str) -> Patient
    def consolidate_health_records(patient_id: str) -> LongitudinalRecord
    def generate_summary(patient_records: List[HealthRecord]) -> PatientSummary
    def update_patient_data(patient_id: str, new_data: HealthData) -> bool
```

### 5. NLP Engine

**Purpose**: Extracts structured data from unstructured medical documents

**Key Features**:
- Medical document parsing
- Entity extraction (medications, conditions, procedures)
- Standardization to medical coding systems
- Text-to-structured data conversion

**Interface**:
```python
class NLPEngine:
    def extract_entities(medical_text: str) -> List[MedicalEntity]
    def standardize_terminology(entities: List[MedicalEntity]) -> List[StandardizedEntity]
    def parse_prescription(prescription_text: str) -> PrescriptionData
    def extract_lab_results(lab_report: str) -> LabResults
```

### 6. API Gateway

**Purpose**: Centralized access point for all external API integrations

**Key Features**:
- Request routing and load balancing
- Authentication and rate limiting
- Response caching and error handling
- API versioning and compatibility management

**Interface**:
```python
class APIGateway:
    def call_external_api(service: str, endpoint: str, params: dict) -> APIResponse
    def handle_rate_limiting(service: str) -> bool
    def cache_response(key: str, response: APIResponse) -> None
    def get_cached_response(key: str) -> Optional[APIResponse]
```

## Data Models

### Core Data Structures

```python
@dataclass
class Patient:
    abha_id: str
    name: str
    age: int
    gender: str
    allergies: List[str]
    medical_history: List[MedicalCondition]
    current_medications: List[Medication]

@dataclass
class Medication:
    name: str
    dosage: str
    frequency: str
    rxnorm_code: Optional[str]
    ndc_code: Optional[str]

@dataclass
class Interaction:
    drug_a: Medication
    drug_b: Medication
    severity: SeverityLevel
    description: str
    mechanism: str
    management: str

@dataclass
class ClinicalRecommendation:
    type: RecommendationType  # DIAGNOSTIC, TEST, PRESCRIPTION
    content: str
    confidence_score: float
    evidence_level: str
    rationale: str
    requires_specialist: bool

@dataclass
class HealthRecord:
    patient_id: str
    record_type: RecordType  # LAB, PRESCRIPTION, DISCHARGE, IMAGING
    date: datetime
    source: str
    structured_data: dict
    raw_content: str
```

### Database Schema

The system uses a hybrid approach with both relational and document storage:

**Relational Tables** (for structured data):
- patients
- medications
- interactions
- clinical_recommendations

**Document Storage** (for unstructured data):
- medical_documents
- patient_records
- api_cache

## Error Handling

### Error Categories and Strategies

1. **External API Failures**
   - Implement circuit breaker pattern
   - Fallback to cached data when available
   - Graceful degradation with user notification

2. **Data Validation Errors**
   - Input sanitization and validation
   - Clear error messages for users
   - Logging for debugging and monitoring

3. **Authentication and Authorization**
   - Secure token management
   - Session timeout handling
   - Role-based access control

4. **Performance Issues**
   - Request timeout handling
   - Asynchronous processing for long operations
   - Progress indicators for users

### Error Response Format

```python
@dataclass
class ErrorResponse:
    error_code: str
    message: str
    details: Optional[dict]
    timestamp: datetime
    request_id: str
```

## Testing Strategy

The testing approach combines unit testing for individual components with property-based testing for universal correctness properties. This dual approach ensures both specific functionality and general system behavior are validated.

### Unit Testing Focus Areas

- **Component Integration**: Test interactions between UI components and business logic
- **API Error Handling**: Verify graceful handling of external service failures  
- **Data Validation**: Test input sanitization and validation logic
- **Edge Cases**: Specific scenarios like empty inputs, malformed data, network timeouts

### Property-Based Testing Configuration

- **Testing Library**: Hypothesis (Python) for property-based test generation
- **Test Iterations**: Minimum 100 iterations per property test
- **Test Tagging**: Each property test tagged with format: **Feature: health-care, Property {number}: {property_text}**
- **Coverage**: Universal properties that must hold across all valid inputs

### Test Environment Setup

- **Mock External APIs**: Use mock services for consistent testing
- **Test Data Generation**: Automated generation of valid medical test data
- **Performance Testing**: Load testing for concurrent user scenarios
- **Security Testing**: Validation of data privacy and access controls

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Mode Selection and Configuration
*For any* user accessing the system, the system should display mode selection options, and when any mode is selected, the interface should be configured appropriately for that mode's functionality
**Validates: Requirements 1.2, 1.3, 1.4**

### Property 2: Mode Switching Preservation
*For any* operational mode and user session data, switching to another mode should preserve session state and user preferences while allowing the mode transition
**Validates: Requirements 1.5, 1.6**

### Property 3: Drug Interaction Analysis Completeness
*For any* set of multiple medications, the system should analyze all possible drug combinations, classify any detected interactions by severity level, and provide detailed explanations of potential risks
**Validates: Requirements 2.1, 2.2, 2.3**

### Property 4: Medication Validation and Suggestions
*For any* medication input, the system should validate the medication name against standard databases, and for invalid names, provide spelling corrections or alternatives
**Validates: Requirements 2.4, 2.5**

### Property 5: Safety Recommendations for Dangerous Interactions
*For any* detected dangerous drug interaction, the system should provide recommendations for safer medication alternatives
**Validates: Requirements 2.6**

### Property 6: Clinical Recommendation Generation
*For any* patient symptoms or conditions provided to the Clinical Decision Engine, the system should generate relevant diagnostic suggestions, appropriate test recommendations (in Doctor Mode), and prescription options with dosage guidelines when medication is needed, all with evidence-based rationales
**Validates: Requirements 3.1, 3.2, 3.3, 3.5**

### Property 7: Patient-Aware Clinical Decisions
*For any* clinical recommendation generated, the system should consider patient contraindications and allergies in the recommendation logic
**Validates: Requirements 3.4**

### Property 8: Specialist Referral Flagging
*For any* clinical case that requires specialist consultation or immediate attention, the system should flag the recommendation appropriately
**Validates: Requirements 3.6**

### Property 9: External Service Resilience
*For any* external API that becomes unavailable, the system should gracefully handle the service interruption without system failure
**Validates: Requirements 4.3**

### Property 10: Data Caching and Validation
*For any* frequently accessed medical data, the system should cache the data for improved response times, validate data integrity from external sources before presentation, and update cached data according to established refresh schedules
**Validates: Requirements 4.4, 4.5, 4.6**

### Property 11: Patient Record Consolidation and Processing
*For any* patient data from prescriptions, lab reports, discharge summaries, and imaging reports, the Patient Record Engine should consolidate the data, extract structured information from unstructured documents, and generate longitudinal patient history summaries automatically
**Validates: Requirements 5.1, 5.2, 5.3**

### Property 12: ABHA ID Patient Retrieval
*For any* valid ABHA_ID used for patient identification, the system should retrieve and display complete medical history with real-time data availability
**Validates: Requirements 5.4, 5.6**