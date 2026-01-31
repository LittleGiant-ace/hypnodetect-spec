# HypnoDetect System Design

## Overview

HypnoDetect is an AI text analysis system designed to assess whether AI-generated content deserves closer human scrutiny. The system combines machine learning classification with rule-based pattern detection to generate risk scores and explanations, helping users identify potentially problematic content without making absolute truth claims.

The system follows a modular architecture with clear separation of concerns: input processing, risk analysis (ML + pattern-based), score aggregation, and result presentation. This design ensures scalability, maintainability, and transparency while respecting user privacy.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    A[Text Input] --> B[Input Processor]
    B --> C[Risk Analyzer]
    C --> D[ML Classifier]
    C --> E[Pattern Detector]
    D --> F[Score Aggregator]
    E --> F
    F --> G[Risk Level Classifier]
    F --> H[Explanation Generator]
    G --> I[Result Formatter]
    H --> I
    I --> J[Analysis Result]
```

### Component Architecture

The system is organized into distinct layers:

1. **Input Layer**: Handles text validation, preprocessing, and security
2. **Analysis Layer**: Core risk assessment using ML and pattern detection
3. **Aggregation Layer**: Combines signals and generates final scores
4. **Output Layer**: Formats results and generates explanations

### Data Flow

1. User submits AI-generated text through the Input Processor
2. Text is validated and preprocessed for analysis
3. Risk Analyzer coordinates parallel analysis by ML Classifier and Pattern Detector
4. Score Aggregator combines signals using weighted algorithms
5. Risk Level Classifier applies thresholds to determine Low/High classification
6. Explanation Generator creates human-readable descriptions of detected signals
7. Result Formatter packages the complete analysis for user consumption

## Components and Interfaces

### Input Processor

**Purpose**: Validates, sanitizes, and preprocesses input text

**Interface**:
```typescript
interface InputProcessor {
  validateInput(text: string): ValidationResult
  preprocessText(text: string): ProcessedText
  checkLength(text: string): boolean
}

interface ValidationResult {
  isValid: boolean
  errors: string[]
}

interface ProcessedText {
  originalText: string
  cleanedText: string
  metadata: TextMetadata
}
```

**Responsibilities**:
- Input validation and error handling
- Text length and format checking
- Basic preprocessing (normalization, encoding)
- Privacy-preserving text handling

### Risk Analyzer

**Purpose**: Orchestrates the core risk assessment process

**Interface**:
```typescript
interface RiskAnalyzer {
  analyzeText(text: ProcessedText): Promise<RiskAnalysis>
}

interface RiskAnalysis {
  mlSignals: MLSignal[]
  patternSignals: PatternSignal[]
  combinedScore: number
  confidence: number
}
```

**Responsibilities**:
- Coordinates ML and pattern-based analysis
- Manages parallel processing of analysis components
- Ensures consistent analysis across identical inputs

### ML Classifier

**Purpose**: Generates risk signals using machine learning models

**Interface**:
```typescript
interface MLClassifier {
  classifyText(text: string): Promise<MLSignal[]>
  loadModel(): Promise<void>
}

interface MLSignal {
  type: string
  confidence: number
  description: string
  weight: number
}
```

**Responsibilities**:
- Text feature extraction and vectorization
- ML model inference for risk signal detection
- Confidence scoring for detected patterns
- Offline operation without external dependencies

### Pattern Detector

**Purpose**: Identifies predefined misconception and risk patterns

**Interface**:
```typescript
interface PatternDetector {
  detectPatterns(text: string): PatternSignal[]
  loadPatterns(): Promise<void>
  addPattern(pattern: MisconceptionPattern): void
}

interface PatternSignal {
  patternId: string
  patternName: string
  matches: PatternMatch[]
  severity: number
}

interface MisconceptionPattern {
  id: string
  name: string
  description: string
  regex: RegExp[]
  keywords: string[]
  severity: number
}
```

**Responsibilities**:
- Pattern matching against known misconception templates
- Configurable pattern database management
- Specific pattern match reporting
- Rule-based signal generation

### Score Aggregator

**Purpose**: Combines ML and pattern signals into final risk scores

**Interface**:
```typescript
interface ScoreAggregator {
  aggregateSignals(mlSignals: MLSignal[], patternSignals: PatternSignal[]): AggregatedScore
}

interface AggregatedScore {
  finalScore: number
  mlContribution: number
  patternContribution: number
  signalBreakdown: SignalContribution[]
}
```

**Responsibilities**:
- Weighted combination of different signal types
- Score normalization to 0-100 range
- Signal contribution tracking for explanations
- Consistent scoring algorithms

### Risk Level Classifier

**Purpose**: Converts numerical scores to categorical risk levels

**Interface**:
```typescript
interface RiskLevelClassifier {
  classifyRisk(score: number): RiskLevel
  getThreshold(): number
}

enum RiskLevel {
  LOW = "Low",
  HIGH = "High"
}
```

**Responsibilities**:
- Threshold-based risk classification
- Consistent classification logic
- Configurable threshold management

### Explanation Generator

**Purpose**: Creates human-readable explanations of risk assessments

**Interface**:
```typescript
interface ExplanationGenerator {
  generateExplanation(analysis: RiskAnalysis, score: AggregatedScore): RiskExplanation
}

interface RiskExplanation {
  summary: string
  detectedSignals: string[]
  reasoning: string
  limitations: string
}
```

**Responsibilities**:
- Natural language explanation generation
- Signal prioritization for user communication
- Limitation and disclaimer inclusion
- Accessible language formatting

## Data Models

### Core Data Structures

```typescript
// Input and Processing
interface TextInput {
  content: string
  timestamp: Date
  sessionId?: string
}

interface TextMetadata {
  length: number
  wordCount: number
  sentenceCount: number
  language?: string
}

// Analysis Results
interface AnalysisResult {
  riskScore: number
  riskLevel: RiskLevel
  explanation: RiskExplanation
  processingTime: number
  version: string
}

// Configuration
interface SystemConfig {
  riskThreshold: number
  mlModelPath: string
  patternDatabasePath: string
  maxTextLength: number
  timeoutMs: number
}
```

### Pattern Database Schema

```typescript
interface PatternDatabase {
  version: string
  patterns: MisconceptionPattern[]
  categories: PatternCategory[]
}

interface PatternCategory {
  id: string
  name: string
  description: string
  weight: number
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Based on the prework analysis, I'll now create properties that eliminate redundancy and focus on the most valuable correctness guarantees:

**Property Reflection:**
- Properties 2.1 and 3.1 both test output format constraints - can be combined into a comprehensive output validation property
- Properties 3.2 and 3.3 test threshold logic - can be combined into a single threshold classification property  
- Properties 5.1 and 5.2 both test ML component integration - can be combined
- Properties 6.2 and 6.3 both test pattern detection - can be combined
- Properties 7.1 and 7.2 both test explanation generation - can be combined

### Property 1: Input Processing Validation
*For any* text input, the system should either accept and process valid inputs or reject invalid inputs with appropriate error messages, while preserving the structure of accepted text during processing.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4**

### Property 2: Risk Score Output Format
*For any* valid text input, the system should generate a risk score between 0-100 and classify it as either "Low" or "High" risk level.
**Validates: Requirements 2.1, 3.1**

### Property 3: Score Consistency and Determinism  
*For any* identical text input, running the analysis multiple times should produce identical risk scores and classifications.
**Validates: Requirements 2.5, 3.4**

### Property 4: Component Integration
*For any* text analysis, both ML classifier and pattern detector components should contribute signals that are integrated into the final risk score.
**Validates: Requirements 2.3, 5.1, 5.2**

### Property 5: Threshold Classification Logic
*For any* generated risk score, scores at or above the threshold should be classified as "High" risk, and scores below the threshold should be classified as "Low" risk.
**Validates: Requirements 3.2, 3.3**

### Property 6: Pattern Detection and Signal Generation
*For any* text containing known misconception patterns, the pattern detector should identify the patterns and generate appropriate risk signals with pattern identification information.
**Validates: Requirements 6.2, 6.3, 6.5**

### Property 7: Signal Aggregation
*For any* text with multiple detected risk signals, the system should aggregate them into a single coherent risk score.
**Validates: Requirements 2.4, 4.4**

### Property 8: Explanation Generation
*For any* risk assessment, the system should generate a human-readable explanation that describes the detected risk signals and highlights the most significant factors.
**Validates: Requirements 7.1, 7.2, 7.4**

### Property 9: System Disclaimers
*For any* analysis result, the system should include appropriate disclaimers about its limitations and purpose.
**Validates: Requirements 8.2**

### Property 10: Performance Requirements
*For any* typical text input, the system should complete analysis within reasonable time limits and handle processing failures with clear user feedback.
**Validates: Requirements 9.1, 9.5**

### Property 11: Offline Operation
*For any* analysis request, the ML classifier should operate without requiring external network connections.
**Validates: Requirements 5.5**

### Property 12: Concurrent Processing
*For any* set of concurrent analysis requests, the system should handle them without significant performance degradation.
**Validates: Requirements 9.2**

## Error Handling

### Input Validation Errors
- **Empty Input**: Return clear error message indicating text is required
- **Oversized Input**: Return error with maximum length information and suggestion to truncate
- **Invalid Format**: Return error describing expected input format
- **Encoding Issues**: Handle gracefully with fallback processing or clear error message

### Processing Errors
- **ML Model Failure**: Fallback to pattern-based analysis only, with explanation in results
- **Pattern Database Unavailable**: Continue with ML analysis only, note limitation in results
- **Memory Constraints**: Return error with suggestion to reduce input size
- **Timeout**: Return partial results if available, or timeout error with retry suggestion

### System Errors
- **Configuration Issues**: Log error and return system unavailable message
- **Resource Exhaustion**: Queue request or return retry-later message
- **Unexpected Exceptions**: Log for debugging, return generic error to user

### Error Response Format
```typescript
interface ErrorResponse {
  success: false
  error: {
    code: string
    message: string
    details?: string
    suggestions?: string[]
  }
}
```

## Testing Strategy

### Dual Testing Approach

The system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of known misconception patterns
- Edge cases like empty input, maximum length input, malformed text
- Integration points between components
- Error conditions and exception handling
- Specific threshold boundary values

**Property-Based Tests** focus on:
- Universal properties that hold for all valid inputs
- Comprehensive input coverage through randomization
- Invariant preservation across different input types
- Consistency guarantees across multiple runs
- Component integration behavior across diverse inputs

### Property-Based Testing Configuration

- **Testing Library**: Use Hypothesis (Python) or fast-check (TypeScript) for property-based testing
- **Test Iterations**: Minimum 100 iterations per property test to ensure statistical confidence
- **Test Tagging**: Each property test must reference its design document property
- **Tag Format**: `# Feature: hypno-detect, Property {number}: {property_text}`

### Test Categories

**Input Processing Tests**:
- Property tests for input validation across diverse text samples
- Unit tests for specific edge cases (empty, oversized, malformed)
- Integration tests for preprocessing pipeline

**Risk Analysis Tests**:
- Property tests for score generation consistency and bounds
- Unit tests for specific pattern detection examples
- Integration tests for ML and pattern detector coordination

**Output Generation Tests**:
- Property tests for explanation generation completeness
- Unit tests for specific explanation formatting
- Integration tests for result packaging

**Performance Tests**:
- Property tests for processing time bounds across input sizes
- Unit tests for concurrent request handling
- Load tests for system scalability (separate from unit/property tests)

### Test Data Strategy

**Synthetic Data Generation**:
- Generate diverse text samples for property testing
- Include edge cases: very short, very long, special characters
- Create samples with known patterns for validation

**Pattern Test Cases**:
- Maintain test cases for each misconception pattern
- Include positive and negative examples
- Test pattern variations and edge cases

**ML Model Testing**:
- Use holdout test set for model validation
- Generate adversarial examples for robustness testing
- Test model behavior on out-of-distribution inputs

This comprehensive testing strategy ensures both specific correctness (unit tests) and general correctness (property tests) while maintaining reasonable test execution times and clear traceability to requirements.