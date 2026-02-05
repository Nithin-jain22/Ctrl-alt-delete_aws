# Design Document

## Overview

SkillForge AI is designed as a cloud-native, serverless AI-powered learning and productivity platform built on AWS. The system leverages a microservices architecture with distinct service boundaries for Learn Mode and Build Mode, unified by shared user management and AI services. The platform emphasizes adaptive learning through AI-driven diagnostics, personalized path generation, and intelligent content delivery.

The architecture prioritizes cost-efficiency through serverless computing, automatic scaling based on demand, and managed services that minimize operational overhead. The system is designed to be demo-ready for hackathon presentation while maintaining production-grade scalability and security patterns.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
    end

    subgraph "API Gateway Layer"
        APIGW[API Gateway]
    end

    subgraph "Authentication"
        COGNITO[Amazon Cognito]
    end

    subgraph "Core Services"
        AUTH[Auth Service]
        USER[User Service]
        COURSE[Course Service]
        DIAG[Diagnostic Service]
        PATH[Learning Path Service]
        EVAL[Evaluation Service]
        BUILD[Build Mode Service]
    end

    subgraph "AI/ML Layer"
        BEDROCK[Amazon Bedrock]
        LAMBDA_AI[AI Processing Functions]
    end

    subgraph "Data Layer"
        DYNAMO[DynamoDB Tables]
        S3[S3 Storage]
    end

    subgraph "External Services"
        VIDEOS[Video Content APIs]
        DOCS[Documentation APIs]
    end

    WEB --> APIGW
    MOBILE --> APIGW
    APIGW --> AUTH
    APIGW --> USER
    APIGW --> COURSE
    APIGW --> DIAG
    APIGW --> PATH
    APIGW --> EVAL
    APIGW --> BUILD

    AUTH --> COGNITO

    DIAG --> LAMBDA_AI
    PATH --> LAMBDA_AI
    EVAL --> LAMBDA_AI
    BUILD --> LAMBDA_AI

    LAMBDA_AI --> BEDROCK

    USER --> DYNAMO
    COURSE --> DYNAMO
    DIAG --> DYNAMO
    PATH --> DYNAMO
    EVAL --> DYNAMO
    BUILD --> DYNAMO

    COURSE --> S3
    BUILD --> S3

    COURSE --> VIDEOS
    COURSE --> DOCS
```

### AWS Serverless Architecture

```mermaid
graph TB
    subgraph "Frontend"
        CF[CloudFront CDN]
        S3WEB[S3 Static Website]
    end

    subgraph "API Layer"
        APIGW[API Gateway REST API]
        LAMBDA[Lambda Functions]
    end

    subgraph "Authentication & Authorization"
        COGNITO[Cognito User Pool]
        COGNITOID[Cognito Identity Pool]
    end

    subgraph "AI/ML Services"
        BEDROCK[Amazon Bedrock]
        subgraph "Bedrock Models"
            CLAUDE[Claude 3]
            TITAN[Amazon Titan]
        end
    end

    subgraph "Data Storage"
        DYNAMODB[DynamoDB Tables]
        S3DATA[S3 Data Buckets]
        subgraph "DynamoDB Tables"
            USERS[Users Table]
            COURSES[Courses Table]
            PROGRESS[Progress Table]
            ASSESSMENTS[Assessments Table]
            CERTIFICATES[Certificates Table]
        end
    end

    subgraph "Monitoring & Logging"
        CLOUDWATCH[CloudWatch]
        XRAY[X-Ray Tracing]
    end

    CF --> S3WEB
    S3WEB --> APIGW
    APIGW --> LAMBDA
    LAMBDA --> COGNITO
    LAMBDA --> BEDROCK
    BEDROCK --> CLAUDE
    BEDROCK --> TITAN
    LAMBDA --> DYNAMODB
    LAMBDA --> S3DATA
    LAMBDA --> CLOUDWATCH
    LAMBDA --> XRAY
```

## Components and Interfaces

### Frontend Components

**Web Application**

- React-based single-page application hosted on S3 with CloudFront distribution
- Responsive design supporting both Learn Mode and Build Mode interfaces
- Real-time progress tracking and adaptive UI based on user skill level
- Integrated code editor for Build Mode with syntax highlighting

**Authentication Interface**

- Cognito-hosted UI for sign-up, sign-in, and password management
- Social login integration (Google, GitHub) for developer-friendly onboarding
- JWT token management for secure API communication

### Backend Services

**Authentication Service (Lambda)**

- Handles user registration, login, and session management
- Integrates with Cognito User Pool for identity management
- Manages user roles and permissions for different platform features
- Interface: REST API endpoints for auth operations

**User Management Service (Lambda)**

- Manages user profiles, preferences, and learning history
- Tracks cross-course progress and skill development
- Handles user settings including learning style preferences
- Interface: GraphQL API for flexible user data queries

**Course Management Service (Lambda)**

- Manages course catalog, content metadata, and learning resources
- Integrates with external video and documentation APIs
- Handles content curation and quality scoring
- Interface: REST API for course operations and content delivery

**Diagnostic Assessment Service (Lambda)**

- Implements adaptive testing algorithms using Item Response Theory
- Generates personalized diagnostic questions based on course concepts
- Analyzes user responses to build knowledge maps
- Interface: WebSocket API for real-time adaptive questioning

**Learning Path Generation Service (Lambda)**

- Creates personalized learning sequences based on diagnostic results
- Implements dependency resolution for concept prerequisites
- Optimizes path length while ensuring comprehensive coverage
- Interface: REST API for path generation and modification

**AI Evaluation Service (Lambda)**

- Processes user responses to micro use cases and coding challenges
- Provides detailed feedback using natural language generation
- Implements rubric-based scoring with AI-enhanced explanations
- Interface: Async processing via SQS with callback notifications

**Build Mode Service (Lambda)**

- Analyzes uploaded code, errors, and technical requirements
- Provides contextual assistance based on user skill level
- Generates explanations and suggestions tailored to user experience
- Interface: REST API with file upload support and streaming responses

### AI/ML Components

**Amazon Bedrock Integration**

- Primary AI service for natural language processing and generation
- Uses Claude 3 for complex reasoning and code analysis
- Uses Amazon Titan for embeddings and content similarity
- Implements prompt engineering patterns for educational contexts

**Adaptive Assessment Engine**

- Implements Computerized Adaptive Testing (CAT) algorithms
- Uses Bayesian knowledge tracing for skill modeling
- Dynamically adjusts question difficulty based on response patterns
- Maintains question banks with difficulty and discrimination parameters

**Content Recommendation Engine**

- Analyzes user learning patterns and preferences
- Recommends optimal learning resources (videos vs. reading)
- Implements collaborative filtering for peer-based recommendations
- Uses content embeddings for semantic similarity matching

## Data Models

### User Data Model

```typescript
interface User {
  userId: string;
  email: string;
  profile: {
    name: string;
    learningPreferences: {
      preferredStyle: "video" | "reading" | "mixed";
      difficultyPreference: "gradual" | "challenging";
      sessionLength: number; // minutes
    };
    skillLevels: Record<string, number>; // course -> skill level
  };
  progress: {
    coursesEnrolled: string[];
    coursesCompleted: string[];
    totalLearningTime: number;
    certificatesEarned: string[];
  };
  createdAt: string;
  lastActiveAt: string;
}
```

### Course Data Model

```typescript
interface Course {
  courseId: string;
  title: string;
  description: string;
  technology: string; // 'HTML', 'Python', 'C', etc.
  concepts: Concept[];
  prerequisites: string[]; // other course IDs
  estimatedDuration: number; // hours
  difficultyLevel: "beginner" | "intermediate" | "advanced";
  createdAt: string;
  updatedAt: string;
}

interface Concept {
  conceptId: string;
  title: string;
  description: string;
  prerequisites: string[]; // other concept IDs
  learningResources: {
    videos: ExternalResource[];
    readings: ExternalResource[];
  };
  microUseCases: MicroUseCase[];
  assessmentQuestions: Question[];
}
```

### Assessment Data Model

```typescript
interface DiagnosticSession {
  sessionId: string;
  userId: string;
  courseId: string;
  questions: QuestionResponse[];
  knowledgeMap: Record<string, number>; // concept -> proficiency
  completedAt: string;
  duration: number; // seconds
}

interface QuestionResponse {
  questionId: string;
  conceptId: string;
  userAnswer: string;
  correctAnswer: string;
  isCorrect: boolean;
  responseTime: number; // seconds
  difficulty: number; // 0-1 scale
}
```

### Learning Path Data Model

```typescript
interface LearningPath {
  pathId: string;
  userId: string;
  courseId: string;
  concepts: PathConcept[];
  estimatedDuration: number;
  createdAt: string;
  status: "active" | "completed" | "paused";
}

interface PathConcept {
  conceptId: string;
  order: number;
  status: "not_started" | "in_progress" | "completed" | "skipped";
  selectedLearningStyle: "video" | "reading";
  timeSpent: number; // minutes
  microUseCaseResults: MicroUseCaseResult[];
}
```

### Build Mode Data Model

```typescript
interface BuildSession {
  sessionId: string;
  userId: string;
  context: {
    codeFiles: CodeFile[];
    errorMessages: string[];
    requirements: string;
    projectType: string;
  };
  interactions: BuildInteraction[];
  userSkillLevel: number; // inferred from code analysis
  createdAt: string;
  lastUpdatedAt: string;
}

interface BuildInteraction {
  interactionId: string;
  userQuery: string;
  aiResponse: string;
  codeAnalysis: {
    complexity: number;
    bestPractices: string[];
    improvements: string[];
  };
  timestamp: string;
}
```

## Correctness Properties

_A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees._

Now I need to use the prework tool to analyze the acceptance criteria before writing the correctness properties.

### Authentication and Security Properties

**Property 1: Secure Authentication and Session Management**
_For any_ user attempting to access the platform, authentication should be required for protected resources, sessions should persist across mode switches, and logout should completely terminate access to protected resources.
**Validates: Requirements 1.1, 1.4, 1.5**

**Property 2: Comprehensive Data Security**
_For any_ user data (including code, responses, and personal information), the system should encrypt data in transit and at rest, ensure complete isolation between users, and implement proper access controls preventing unauthorized access.
**Validates: Requirements 13.1, 13.3, 13.4**

### Learning Path and Diagnostic Properties

**Property 3: Adaptive Diagnostic Assessment**
_For any_ diagnostic test session, the system should adjust question difficulty based on user responses and generate a knowledge map upon completion that accurately reflects demonstrated proficiency levels.
**Validates: Requirements 3.2, 3.4**

**Property 4: Personalized Learning Path Generation**
_For any_ completed diagnostic assessment, the generated learning path should skip concepts where proficiency was demonstrated, prioritize weak areas, and sequence all concepts in proper dependency order.
**Validates: Requirements 4.2, 4.3, 4.4**

**Property 5: Learning Workflow Progression**
_For any_ user progressing through a course, diagnostic assessment must be completed before accessing content, micro use cases should be presented after concept completion, and grand tests should initiate only after all concepts are completed.
**Validates: Requirements 2.5, 6.1, 8.1**

### Content Delivery and Adaptation Properties

**Property 6: Adaptive Content Delivery**
_For any_ concept learning session, both video-based and reading-based options should be offered, and the selected style should deliver relevant content while tracking preferences for future recommendations.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4**

**Property 7: Skill-Adaptive Communication**
_For any_ explanation, feedback, or assistance provided to users, the complexity and terminology should match the user's demonstrated skill level, with progressive detail available upon request.
**Validates: Requirements 7.4, 11.1, 11.2, 11.5**

### Assessment and Feedback Properties

**Property 8: Comprehensive AI Evaluation and Feedback**
_For any_ user response to micro use cases or assessments, the system should analyze both correctness and approach quality, provide explanations for determinations, include specific improvement suggestions, and incorporate relevant examples and best practices.
**Validates: Requirements 7.1, 7.2, 7.3, 7.5**

**Property 9: Adaptive Remediation**
_For any_ inadequate user performance (failed micro use cases or grand test scores below 90%), the system should provide additional learning resources, allow retries, offer specific remediation recommendations, and redirect to relevant learning paths when appropriate.
**Validates: Requirements 6.5, 8.3, 9.5**

### Certification and Progress Properties

**Property 10: Certificate Generation and Verification**
_For any_ user achieving 90% or higher performance, an AI certificate should be awarded that includes both completion and skill verification indicators, provides detailed skill breakdowns, and maintains tamper-proof verifiability.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4**

**Property 11: Progress Tracking and Restoration**
_For any_ user enrolled in multiple courses, progress should be tracked across all courses simultaneously, and returning to any course should restore the exact checkpoint where the user left off.
**Validates: Requirements 2.3, 2.4**

### Build Mode Properties

**Property 12: Build Mode Context Analysis and Persistence**
_For any_ Build Mode session, the system should accept various file types (code, errors, repositories, requirements), assess user skill level from uploaded content, maintain context across multiple interactions, and update understanding when new content is uploaded.
**Validates: Requirements 10.1, 10.2, 10.4, 10.5**

**Property 13: Comprehensive Build Mode Assistance**
_For any_ Build Mode assistance request, the system should provide both immediate solutions and educational context, include best practices and improvement recommendations, and adapt all assistance to the user's demonstrated skill level.
**Validates: Requirements 11.3, 11.4**

### System Performance Properties

**Property 14: Performance and Scalability**
_For any_ system load condition, response times should remain under 3 seconds for all user interactions, and the system should scale automatically without service degradation as user load increases.
**Validates: Requirements 12.2, 12.3**

**Property 15: Data Lifecycle Management**
_For any_ user account deletion, all associated data should be securely and completely removed from the system, and cold start times for serverless functions should be minimized to maintain responsiveness.
**Validates: Requirements 13.5, 14.5**

## Error Handling

### Authentication Errors

- Invalid credentials should return clear error messages without revealing system details
- Session timeouts should gracefully redirect to login with context preservation
- Rate limiting should prevent brute force attacks with exponential backoff

### Learning Path Errors

- Diagnostic assessment failures should allow retry with different question sets
- Missing prerequisite concepts should be automatically added to learning paths
- Content delivery failures should fallback to alternative resources

### AI Processing Errors

- Bedrock API failures should gracefully degrade to cached responses or simplified feedback
- Evaluation timeouts should provide partial feedback and allow resubmission
- Context analysis failures should request additional information rather than failing silently

### Data Consistency Errors

- Progress tracking conflicts should resolve in favor of most recent valid state
- Certificate generation failures should queue for retry with user notification
- Cross-service data synchronization issues should trigger reconciliation processes

## Testing Strategy

### Dual Testing Approach

The testing strategy employs both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Testing Focus:**

- Specific examples demonstrating correct behavior for each feature
- Edge cases and boundary conditions (empty inputs, maximum values, invalid data)
- Integration points between services (API contracts, data transformations)
- Error conditions and recovery scenarios
- Authentication and authorization workflows

**Property-Based Testing Focus:**

- Universal properties that hold across all valid inputs
- Comprehensive input coverage through randomization
- Invariant preservation across system operations
- Round-trip properties for data serialization and API operations
- Adaptive behavior consistency across different user profiles

### Property-Based Testing Configuration

**Testing Framework:** Use fast-check for JavaScript/TypeScript property-based testing
**Test Iterations:** Minimum 100 iterations per property test to ensure statistical confidence
**Test Tagging:** Each property test must reference its design document property using the format:

- **Feature: skillforge-ai, Property {number}: {property_text}**

**Example Property Test Structure:**

```typescript
// Feature: skillforge-ai, Property 3: Adaptive Diagnostic Assessment
test("diagnostic assessment adapts difficulty and generates knowledge map", () => {
  fc.assert(
    fc.property(
      fc.record({
        userId: fc.string(),
        courseId: fc.string(),
        responses: fc.array(
          fc.record({
            questionId: fc.string(),
            isCorrect: fc.boolean(),
            responseTime: fc.nat(),
          }),
        ),
      }),
      (testData) => {
        const session = runDiagnosticAssessment(testData);

        // Verify difficulty adaptation
        expect(session.questions).toHaveAdaptiveDifficulty();

        // Verify knowledge map generation
        expect(session.knowledgeMap).toBeDefined();
        expect(Object.keys(session.knowledgeMap).length).toBeGreaterThan(0);
      },
    ),
  );
});
```

### Integration Testing Strategy

**API Contract Testing:**

- Verify all REST and GraphQL endpoints conform to OpenAPI specifications
- Test authentication flows with Cognito integration
- Validate data transformations between services

**AI Service Testing:**

- Mock Bedrock responses for consistent testing
- Test prompt engineering patterns with known inputs/outputs
- Verify fallback behavior when AI services are unavailable

**Data Consistency Testing:**

- Test eventual consistency scenarios in DynamoDB
- Verify cross-table relationships and referential integrity
- Test data migration and schema evolution scenarios

### Performance Testing

**Load Testing:**

- Simulate concurrent users across Learn Mode and Build Mode
- Test auto-scaling behavior under varying loads
- Measure cold start times for Lambda functions

**Stress Testing:**

- Test system behavior at maximum capacity
- Verify graceful degradation under resource constraints
- Test recovery after system overload

### Security Testing

**Authentication Testing:**

- Test JWT token validation and expiration
- Verify proper session management and logout
- Test rate limiting and brute force protection

**Data Protection Testing:**

- Verify encryption in transit and at rest
- Test data isolation between users
- Validate secure data deletion processes

This comprehensive testing strategy ensures that SkillForge AI maintains high quality, security, and performance standards while providing reliable adaptive learning experiences.
