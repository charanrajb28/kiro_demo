# Design Document: CloudMentor AI

## Overview

CloudMentor AI is a comprehensive AI-powered platform that transforms how developers learn and improve their AWS cloud engineering skills. The system analyzes real-world repositories to understand complex AWS architectures, identifies improvement opportunities, and provides hands-on learning experiences through safe sandbox environments.

The platform follows a microservices architecture built entirely on AWS services, leveraging serverless computing, managed AI services, and event-driven orchestration to deliver scalable, cost-effective operations. The core workflow involves repository ingestion, AI-powered analysis, skill assessment, micro-project generation, sandbox provisioning, and intelligent PR reviews.

## Architecture

### High-Level System Architecture

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Web App<br/>AWS Amplify]
    end
    
    subgraph "API Layer"
        GW[API Gateway]
        AS[AppSync GraphQL]
    end
    
    subgraph "Authentication"
        COG[Amazon Cognito]
    end
    
    subgraph "Compute Layer"
        SF[Step Functions<br/>Orchestration]
        L1[Repository Analyzer<br/>Lambda]
        L2[Architecture Reasoner<br/>Lambda]
        L3[Skill Intelligence<br/>Lambda]
        L4[Micro-Project Generator<br/>Lambda]
        L5[Sandbox Manager<br/>Lambda]
        L6[PR Reviewer<br/>Lambda]
    end
    
    subgraph "AI Services"
        BR[Amazon Bedrock<br/>Claude/Titan]
    end
    
    subgraph "Data Layer"
        DDB[DynamoDB<br/>Skills & Metadata]
        OS[OpenSearch<br/>Code Embeddings]
        S3[S3<br/>Artifacts & Reports]
    end
    
    subgraph "Event & Integration"
        EB[EventBridge<br/>Webhooks & Events]
        GH[GitHub API]
        AWS[AWS APIs<br/>CDK/CloudFormation]
    end
    
    UI --> GW
    UI --> AS
    GW --> COG
    AS --> COG
    
    GW --> L1
    GW --> L2
    GW --> L3
    GW --> L4
    GW --> L5
    GW --> L6
    
    SF --> L1
    SF --> L2
    SF --> L3
    SF --> L4
    SF --> L5
    SF --> L6
    
    L1 --> BR
    L2 --> BR
    L3 --> BR
    L4 --> BR
    L6 --> BR
    
    L1 --> DDB
    L1 --> OS
    L1 --> S3
    L2 --> DDB
    L2 --> S3
    L3 --> DDB
    L4 --> S3
    L5 --> DDB
    L5 --> AWS
    L6 --> DDB
    L6 --> S3
    
    L1 --> GH
    L6 --> GH
    
    EB --> SF
    EB --> L5
    GH --> EB
```

### Event-Driven Architecture Flow

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant API
    participant StepFunctions
    participant RepoAnalyzer
    participant ArchReasoner
    participant SkillIntel
    participant MicroGen
    participant SandboxMgr
    participant PRReviewer
    participant GitHub
    participant Bedrock
    
    User->>UI: Connect Repository
    UI->>API: POST /repositories
    API->>StepFunctions: Start Analysis Workflow
    
    StepFunctions->>RepoAnalyzer: Ingest Repository
    RepoAnalyzer->>GitHub: Fetch Code & IaC
    RepoAnalyzer->>Bedrock: Generate Code Embeddings
    RepoAnalyzer->>StepFunctions: Analysis Complete
    
    StepFunctions->>ArchReasoner: Analyze Architecture
    ArchReasoner->>Bedrock: Detect Issues & Patterns
    ArchReasoner->>StepFunctions: Issues Identified
    
    StepFunctions->>SkillIntel: Update Skills
    SkillIntel->>StepFunctions: Skills Updated
    
    StepFunctions->>MicroGen: Generate Projects
    MicroGen->>Bedrock: Create Improvement Tasks
    MicroGen->>StepFunctions: Projects Generated
    
    User->>UI: Request Sandbox
    UI->>API: POST /sandbox
    API->>SandboxMgr: Provision Environment
    SandboxMgr->>StepFunctions: Schedule Teardown
    
    User->>GitHub: Submit PR
    GitHub->>PRReviewer: Webhook Event
    PRReviewer->>Bedrock: Analyze Changes
    PRReviewer->>GitHub: Post Review Comments
```

## Components and Interfaces

### Repository Analyzer

**Purpose**: Ingests GitHub repositories and parses application code and infrastructure-as-code files to reconstruct AWS system topology.

**Key Functions**:
- `ingestRepository(repoUrl, credentials)`: Authenticates and clones repository contents
- `parseInfrastructure(files)`: Extracts AWS resources from CDK, Terraform, CloudFormation
- `buildTopology(resources)`: Constructs service dependency graph
- `generateEmbeddings(codeFiles)`: Creates vector embeddings for code similarity search

**Interfaces**:
- Input: GitHub repository URL, authentication credentials
- Output: Architectural model (JSON), code embeddings (vectors), dependency graph
- External APIs: GitHub API, Amazon Bedrock (embeddings)
- Data Stores: S3 (raw artifacts), OpenSearch (embeddings), DynamoDB (metadata)

### Architecture Reasoner

**Purpose**: Uses LLMs to analyze system design, detect architectural risks, and generate improvement recommendations.

**Key Functions**:
- `analyzeArchitecture(topology, codebase)`: Identifies architectural patterns and anti-patterns
- `detectRisks(architecture)`: Finds reliability, security, scalability, cost issues
- `generateRecommendations(risks)`: Creates specific improvement suggestions
- `classifyIssues(findings)`: Categorizes issues by severity and impact

**Interfaces**:
- Input: Architectural model, code analysis results
- Output: Risk assessment report, improvement recommendations, issue classifications
- External APIs: Amazon Bedrock (Claude/Titan)
- Data Stores: S3 (analysis reports), DynamoDB (issue tracking)

### Skill Intelligence

**Purpose**: Maintains per-user AWS skill graphs and updates proficiency based on architectural changes and contributions.

**Key Functions**:
- `initializeSkillGraph(userId)`: Creates initial skill assessment
- `updateSkillsFromChanges(userId, changes)`: Adjusts skills based on code modifications
- `assessPRContribution(userId, prContent)`: Evaluates skill demonstration in pull requests
- `generateLearningPath(userId, currentSkills)`: Suggests next learning objectives

**Interfaces**:
- Input: User ID, code changes, PR content, architectural modifications
- Output: Updated skill scores, learning recommendations, competency assessments
- External APIs: Amazon Bedrock (skill assessment)
- Data Stores: DynamoDB (user skills, learning history)

### Micro-Project Generator

**Purpose**: Creates repository-embedded improvement tasks with acceptance criteria and validation checks.

**Key Functions**:
- `generateProjects(risks, repository)`: Creates improvement tasks from identified issues
- `createAcceptanceCriteria(project)`: Defines success conditions for each task
- `embedInRepository(project, repoStructure)`: Integrates tasks into existing codebase
- `validateProjectFeasibility(project, userSkills)`: Ensures tasks match user capabilities

**Interfaces**:
- Input: Risk assessment, repository structure, user skill level
- Output: Micro-projects with acceptance criteria, implementation guidance
- External APIs: Amazon Bedrock (task generation), GitHub API (repository integration)
- Data Stores: S3 (project templates), DynamoDB (project tracking)

### Sandbox Manager

**Purpose**: Provisions and manages isolated, time-bound AWS environments for safe experimentation.

**Key Functions**:
- `provisionSandbox(template, userId)`: Creates isolated AWS stack
- `applyCostLimits(environment)`: Implements spending controls and resource quotas
- `scheduleDestruction(environmentId, timeLimit)`: Sets up automatic cleanup
- `monitorResources(environmentId)`: Tracks resource usage and costs

**Interfaces**:
- Input: Infrastructure template, user ID, time/cost limits
- Output: Sandbox environment details, access credentials, monitoring data
- External APIs: AWS CDK/CloudFormation, AWS Cost Explorer, EventBridge
- Data Stores: DynamoDB (environment metadata), S3 (infrastructure templates)

### PR Reviewer

**Purpose**: Reviews pull requests with full architectural context to identify design and operational issues.

**Key Functions**:
- `analyzePRChanges(prContent, architecture)`: Evaluates changes against system context
- `identifyArchitecturalImpacts(changes)`: Assesses effects on system design
- `generateReviewComments(impacts)`: Creates specific feedback and suggestions
- `updateSkillAssessment(userId, prAnalysis)`: Adjusts user skills based on contributions

**Interfaces**:
- Input: PR content, architectural model, change diff
- Output: Review comments, architectural impact assessment, skill updates
- External APIs: GitHub API (PR comments), Amazon Bedrock (code analysis)
- Data Stores: DynamoDB (review history), S3 (analysis artifacts)

## Data Models

### User Profile
```typescript
interface UserProfile {
  userId: string;
  email: string;
  githubUsername: string;
  createdAt: Date;
  lastActive: Date;
  preferences: {
    learningPace: 'beginner' | 'intermediate' | 'advanced';
    focusAreas: string[];
    notificationSettings: NotificationPreferences;
  };
}
```

### Repository Model
```typescript
interface Repository {
  repositoryId: string;
  userId: string;
  githubUrl: string;
  name: string;
  description: string;
  lastAnalyzed: Date;
  analysisStatus: 'pending' | 'analyzing' | 'complete' | 'failed';
  architecturalModel: ArchitecturalTopology;
  detectedServices: AWSService[];
  riskScore: number;
}
```

### Architectural Topology
```typescript
interface ArchitecturalTopology {
  services: AWSService[];
  dependencies: ServiceDependency[];
  dataFlows: DataFlow[];
  securityBoundaries: SecurityBoundary[];
  deploymentRegions: string[];
}

interface AWSService {
  serviceId: string;
  serviceType: string; // 'lambda', 'dynamodb', 'apigateway', etc.
  configuration: Record<string, any>;
  resourceArn?: string;
  tags: Record<string, string>;
}

interface ServiceDependency {
  fromService: string;
  toService: string;
  dependencyType: 'synchronous' | 'asynchronous' | 'data';
  protocol?: string;
}
```

### Skill Graph
```typescript
interface SkillGraph {
  userId: string;
  lastUpdated: Date;
  overallScore: number;
  skillCategories: {
    compute: SkillCategory;
    storage: SkillCategory;
    networking: SkillCategory;
    security: SkillCategory;
    monitoring: SkillCategory;
    infrastructure: SkillCategory;
  };
}

interface SkillCategory {
  categoryScore: number;
  skills: {
    [skillName: string]: {
      proficiency: number; // 0-100
      lastDemonstrated: Date;
      evidenceCount: number;
    };
  };
}
```

### Risk Assessment
```typescript
interface RiskAssessment {
  repositoryId: string;
  assessmentId: string;
  createdAt: Date;
  overallRiskScore: number;
  riskCategories: {
    reliability: RiskCategory;
    security: RiskCategory;
    scalability: RiskCategory;
    cost: RiskCategory;
  };
  detectedIssues: ArchitecturalIssue[];
}

interface ArchitecturalIssue {
  issueId: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
  category: 'reliability' | 'security' | 'scalability' | 'cost';
  title: string;
  description: string;
  affectedServices: string[];
  recommendation: string;
  estimatedEffort: 'low' | 'medium' | 'high';
}
```

### Micro-Project
```typescript
interface MicroProject {
  projectId: string;
  repositoryId: string;
  userId: string;
  title: string;
  description: string;
  difficulty: 'beginner' | 'intermediate' | 'advanced';
  estimatedTime: number; // minutes
  targetIssues: string[]; // issueIds from RiskAssessment
  acceptanceCriteria: AcceptanceCriterion[];
  implementationGuide: ImplementationStep[];
  status: 'generated' | 'in_progress' | 'completed' | 'abandoned';
  createdAt: Date;
  completedAt?: Date;
}

interface AcceptanceCriterion {
  criterionId: string;
  description: string;
  validationMethod: 'automated_test' | 'manual_review' | 'metric_check';
  validationScript?: string;
}
```

### Sandbox Environment
```typescript
interface SandboxEnvironment {
  environmentId: string;
  userId: string;
  projectId?: string;
  stackName: string;
  region: string;
  status: 'provisioning' | 'active' | 'destroying' | 'destroyed';
  createdAt: Date;
  scheduledDestruction: Date;
  costLimit: number; // USD
  currentCost: number;
  resourceCount: number;
  accessCredentials: {
    accessKeyId: string;
    secretAccessKey: string;
    sessionToken?: string;
    region: string;
  };
}
```

### PR Review
```typescript
interface PRReview {
  reviewId: string;
  repositoryId: string;
  prNumber: number;
  userId: string;
  reviewedAt: Date;
  architecturalImpacts: ArchitecturalImpact[];
  reviewComments: ReviewComment[];
  skillDemonstrations: SkillDemonstration[];
  overallAssessment: 'approved' | 'needs_changes' | 'blocked';
}

interface ArchitecturalImpact {
  impactType: 'positive' | 'negative' | 'neutral';
  category: 'reliability' | 'security' | 'scalability' | 'cost';
  description: string;
  affectedServices: string[];
  riskChange: number; // -100 to +100
}
```
## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Repository Analysis Completeness
*For any* valid GitHub repository with AWS infrastructure code, the Repository_Analyzer should successfully ingest all application code and IaC files, reconstruct the complete system topology, and store the architectural model for retrieval.
**Validates: Requirements 1.2, 1.3, 1.4**

### Property 2: Authentication and Access Control
*For any* repository access request, the system should only proceed with analysis when explicit user consent is provided and valid GitHub credentials are authenticated.
**Validates: Requirements 1.1, 1.5, 10.1**

### Property 3: Comprehensive Architecture Analysis
*For any* architectural model, the Architecture_Reasoner should detect issues across all categories (reliability, security, scalability, cost), classify them by severity, and generate specific improvement recommendations with technical rationale.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4, 2.5**

### Property 4: Skill Intelligence Consistency
*For any* user interaction (repository connection, architectural changes, PR merges), the Skill_Intelligence should maintain consistent skill graphs, update proficiency levels appropriately, and generate personalized learning recommendations.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

### Property 5: Micro-Project Generation Completeness
*For any* set of identified architectural issues, the Micro_Project_Generator should create at least one valid improvement task with clear acceptance criteria, implementation guidance, and proper targeting of the identified weaknesses.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 6: Sandbox Environment Lifecycle Management
*For any* sandbox provisioning request, the Sandbox_Manager should create an isolated environment with proper cost/time limits, ensure complete isolation from production, and automatically destroy the environment when limits are reached or failures occur.
**Validates: Requirements 5.1, 5.2, 5.3, 5.4, 5.5**

### Property 7: PR Review Comprehensiveness
*For any* pull request submission, the PR_Reviewer should analyze changes with full architectural context, identify impacts on system reliability/security/scalability, assess cross-service dependencies, and provide specific feedback with improvement suggestions.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 8: User Interface Functionality
*For any* user interaction with the platform, the system should provide a React-based interface with clear presentation of analysis results, accurate skill radar visualization, project progress tracking, and secure Cognito-based authentication.
**Validates: Requirements 7.1, 7.2, 7.3, 7.4, 7.5**

### Property 9: Data Storage Implementation Consistency
*For any* data operation, the system should use the appropriate AWS service (DynamoDB for skills, OpenSearch for embeddings, S3 for artifacts, EventBridge for events) with proper configuration for scale requirements.
**Validates: Requirements 8.1, 8.2, 8.3, 8.4, 8.5**

### Property 10: AWS Service Integration Compliance
*For any* system operation requiring AWS services, the platform should use Step Functions for orchestration, API Gateway/AppSync for endpoints, Lambda with Java for compute, Bedrock for AI processing, and CDK/CloudFormation for infrastructure deployment.
**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5**

### Property 11: Security and Encryption Implementation
*For any* data handling operation, the system should implement encryption in transit and at rest, use least-privilege IAM policies, enforce secure session management through Cognito, and ensure complete network isolation for sandbox environments.
**Validates: Requirements 10.2, 10.3, 10.4, 10.5**

## Error Handling

### Repository Analysis Errors
- **Invalid Credentials**: Return clear authentication failure messages without exposing sensitive details
- **Repository Access Denied**: Provide user-friendly consent requirement explanations
- **Parsing Failures**: Log detailed errors for debugging while returning actionable user feedback
- **Incomplete Infrastructure**: Gracefully handle repositories with partial or missing IaC files

### AI Processing Errors
- **Bedrock Service Limits**: Implement exponential backoff and queue requests during high load
- **Model Response Failures**: Provide fallback analysis methods and clear error communication
- **Context Size Limits**: Implement intelligent chunking and summarization for large codebases
- **Hallucination Detection**: Validate AI outputs against known architectural patterns

### Sandbox Environment Errors
- **Provisioning Failures**: Clean up partial resources and provide detailed failure reasons
- **Cost Limit Exceeded**: Immediately halt resource creation and notify users
- **Permission Errors**: Provide clear IAM requirement explanations and remediation steps
- **Resource Conflicts**: Implement unique naming strategies and conflict resolution

### Data Consistency Errors
- **DynamoDB Throttling**: Implement retry logic with exponential backoff
- **S3 Upload Failures**: Provide retry mechanisms and progress tracking
- **OpenSearch Indexing Errors**: Queue failed operations for retry and maintain search consistency
- **Cross-Service Synchronization**: Implement eventual consistency patterns with conflict resolution

## Testing Strategy

### Dual Testing Approach
The CloudMentor AI platform requires both unit testing and property-based testing to ensure comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of repository structures and expected parsing results
- Edge cases in authentication flows and error conditions
- Integration points between AWS services
- Concrete examples of skill assessment scenarios
- Specific architectural patterns and their expected analysis results

**Property-Based Tests** focus on:
- Universal properties that hold across all repository types and structures
- Comprehensive input coverage through randomized test data generation
- Invariants that must be maintained across all system operations
- Round-trip properties for data serialization and persistence
- Cross-component consistency guarantees

### Property-Based Testing Configuration
- **Testing Library**: Use QuickCheck for Java (for Lambda functions) and fast-check for TypeScript (for frontend components)
- **Test Iterations**: Minimum 100 iterations per property test to ensure statistical confidence
- **Test Tagging**: Each property test must reference its design document property using the format:
  - **Feature: cloudmentor-ai, Property {number}: {property_text}**
- **Property Implementation**: Each correctness property must be implemented by exactly one property-based test
- **Data Generation**: Implement custom generators for:
  - GitHub repository structures with varying IaC configurations
  - AWS architectural topologies with different service combinations
  - User skill graphs with diverse proficiency distributions
  - Pull request content with various architectural impacts

### Integration Testing Strategy
- **End-to-End Workflows**: Test complete user journeys from repository connection through sandbox deployment
- **AWS Service Integration**: Validate interactions with all AWS services using localstack for development
- **GitHub API Integration**: Test webhook handling and PR review posting with mock GitHub environments
- **Cross-Component Communication**: Verify Step Functions orchestration and EventBridge event handling
- **Performance Testing**: Validate system behavior under load with multiple concurrent repository analyses

### Security Testing Requirements
- **Authentication Testing**: Verify Cognito integration and session management
- **Authorization Testing**: Ensure proper IAM policy enforcement and least-privilege access
- **Data Encryption Testing**: Validate encryption in transit and at rest across all data stores
- **Sandbox Isolation Testing**: Verify complete network and resource isolation between environments
- **Input Validation Testing**: Test against malicious repository content and injection attacks