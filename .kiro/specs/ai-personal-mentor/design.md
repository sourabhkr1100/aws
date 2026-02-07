# Design Document: AI Personal Mentor

## Overview

The AI Personal Mentor is a cloud-native, serverless web application built entirely on AWS infrastructure. The system leverages Amazon Bedrock's foundation models to provide intelligent mentoring, code analysis, study planning, career guidance, and interview preparation. The architecture follows AWS best practices for serverless applications, emphasizing scalability, security, cost-efficiency, and maintainability.

### Core Design Principles

1. **Serverless-First**: All compute operations use AWS Lambda for automatic scaling and pay-per-use pricing
2. **AI-Powered**: Amazon Bedrock provides the intelligence layer for all mentoring features
3. **Event-Driven**: Asynchronous processing for long-running operations like document summarization
4. **Security by Design**: AWS Cognito for authentication, IAM for authorization, encryption everywhere
5. **Cost-Optimized**: On-demand pricing, caching strategies, and resource right-sizing
6. **Observable**: Comprehensive logging and monitoring with CloudWatch

### Technology Stack

- **Frontend**: React.js with TypeScript, hosted on AWS Amplify
- **Backend**: Node.js Lambda functions (TypeScript)
- **AI/ML**: Amazon Bedrock (Claude 3 Sonnet for conversational AI, Claude 3 Haiku for quick responses)
- **Database**: Amazon DynamoDB (NoSQL)
- **File Storage**: Amazon S3
- **Authentication**: Amazon Cognito
- **API Layer**: Amazon API Gateway (REST API)
- **Monitoring**: Amazon CloudWatch
- **Infrastructure**: AWS CloudFormation for IaC

## Architecture

### High-Level System Architecture


```
┌─────────────────────────────────────────────────────────────────────┐
│                            USER BROWSER                              │
│                     (Desktop/Tablet/Mobile)                          │
└────────────────────────────┬────────────────────────────────────────┘
                             │ HTTPS
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                        AWS AMPLIFY                                   │
│              (Frontend Hosting + CDN + CI/CD)                        │
│                  React.js Application                                │
└────────────────────────────┬────────────────────────────────────────┘
                             │ HTTPS/REST
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      AMAZON COGNITO                                  │
│              (User Authentication & Authorization)                   │
│                    JWT Token Validation                              │
└────────────────────────────┬────────────────────────────────────────┘
                             │ Authenticated Requests
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    AMAZON API GATEWAY                                │
│         (REST API + Request Validation + Throttling)                 │
│                                                                       │
│  Endpoints:                                                           │
│  POST /auth/login          POST /chat/send                           │
│  POST /auth/register       GET  /chat/history                        │
│  POST /auth/reset          POST /code/analyze                        │
│  GET  /dashboard           POST /study/generate                      │
│  POST /upload              POST /career/roadmap                      │
│  POST /summarize           POST /interview/start                     │
└────────────────────────────┬────────────────────────────────────────┘
                             │ Invokes
                             ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      AWS LAMBDA FUNCTIONS                            │
│                    (Serverless Compute Layer)                        │
│                                                                       │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Auth Handler │  │ Chat Handler │  │ Code Analyzer│              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │Study Planner │  │Career Guide  │  │Interview Mgr │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │ Summarizer   │  │Upload Handler│  │Dashboard Svc │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└──────┬────────────────────┬────────────────────┬────────────────────┘
       │                    │                    │
       │ Reads/Writes       │ AI Inference       │ Store/Retrieve
       ▼                    ▼                    ▼
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│   AMAZON     │    │   AMAZON     │    │   AMAZON     │
│  DYNAMODB    │    │   BEDROCK    │    │      S3      │
│              │    │              │    │              │
│ Tables:      │    │ Models:      │    │ Buckets:     │
│ - Users      │    │ - Claude 3   │    │ - Documents  │
│ - ChatSess   │    │   Sonnet     │    │ - Uploads    │
│ - StudyPlans │    │ - Claude 3   │    │ - Summaries  │
│ - Careers    │    │   Haiku      │    │              │
│ - Interviews │    │              │    │              │
└──────────────┘    └──────────────┘    └──────────────┘
       │                                        │
       │                                        │
       └────────────────┬───────────────────────┘
                        │ Logs & Metrics
                        ▼
              ┌──────────────────┐
              │  AMAZON          │
              │  CLOUDWATCH      │
              │                  │
              │ - Logs           │
              │ - Metrics        │
              │ - Alarms         │
              │ - Dashboards     │
              └──────────────────┘
```

### Architecture Flow Description

1. **User Access Layer**: Users access the application through web browsers. The frontend is a React.js single-page application hosted on AWS Amplify with global CDN distribution for low-latency access.

2. **Authentication Layer**: Amazon Cognito manages user registration, login, password reset, and session management. It issues JWT tokens that are validated by API Gateway for all protected endpoints.

3. **API Layer**: Amazon API Gateway serves as the single entry point for all backend operations. It handles request routing, authentication validation, request throttling (1000 req/min per user), CORS configuration, and request/response transformation.

4. **Compute Layer**: AWS Lambda functions implement all business logic. Each function is specialized for specific operations (chat, code analysis, study planning, etc.). Functions are stateless, auto-scaling, and execute only when invoked.

5. **AI Layer**: Amazon Bedrock provides foundation model access. Claude 3 Sonnet handles complex reasoning tasks (code analysis, career guidance, interview evaluation), while Claude 3 Haiku handles quick responses (simple queries, summaries).

6. **Data Layer**: 
   - DynamoDB stores structured data (user profiles, chat history, study plans, career roadmaps, interview logs)
   - S3 stores unstructured data (uploaded documents, PDFs, generated summaries)

7. **Observability Layer**: CloudWatch collects logs from all Lambda functions, tracks custom metrics (API calls, AI invocations, error rates), triggers alarms for anomalies, and provides dashboards for system health monitoring.

### Data Flow Examples

**Example 1: AI Chat Interaction**
```
User → Amplify → API Gateway → Lambda (Chat Handler) → Bedrock (Claude) → Lambda → DynamoDB (save) → Lambda → API Gateway → Amplify → User
```

**Example 2: Document Summarization**
```
User uploads PDF → Amplify → API Gateway → Lambda (Upload) → S3 (store) → Lambda (Summarizer) → Extract text → Bedrock (summarize) → DynamoDB (save metadata) → Return summary → User
```

**Example 3: Code Analysis**
```
User submits code → API Gateway → Lambda (Code Analyzer) → Bedrock (analyze with prompt) → Parse errors/suggestions → DynamoDB (save history) → Return results → User
```


## Components and Interfaces

### Frontend Components (React.js)

#### 1. Authentication Module
- **LoginPage**: User login form with email/password, "Forgot Password" link
- **RegisterPage**: New user registration with validation
- **PasswordResetPage**: Password reset flow with verification code
- **AuthContext**: React context managing authentication state and tokens

**Interface with Backend**:
```typescript
interface AuthAPI {
  login(email: string, password: string): Promise<AuthResponse>;
  register(email: string, password: string, name: string): Promise<AuthResponse>;
  resetPassword(email: string): Promise<void>;
  confirmReset(email: string, code: string, newPassword: string): Promise<void>;
  logout(): void;
}

interface AuthResponse {
  accessToken: string;
  refreshToken: string;
  expiresIn: number;
  user: UserProfile;
}
```

#### 2. Dashboard Module
- **DashboardPage**: Main landing page after login
- **StatsWidget**: Display learning statistics (chats, analyses, plans)
- **ProgressWidget**: Show study plan and career roadmap progress
- **RecentActivityWidget**: List recent chat sessions and activities
- **QuickActionsWidget**: Buttons for quick access to features

**Interface with Backend**:
```typescript
interface DashboardAPI {
  getDashboardData(userId: string): Promise<DashboardData>;
}

interface DashboardData {
  stats: {
    totalChats: number;
    codeAnalyses: number;
    studyPlanCompletion: number;
    interviewAttempts: number;
  };
  recentActivities: Activity[];
  activeStudyPlans: StudyPlan[];
  careerProgress: CareerRoadmap;
  recommendations: string[];
}
```

#### 3. AI Chat Module
- **ChatPage**: Main chat interface with message history
- **MessageList**: Scrollable list of chat messages
- **MessageInput**: Text input with send button and code formatting
- **CodeBlock**: Syntax-highlighted code display component

**Interface with Backend**:
```typescript
interface ChatAPI {
  sendMessage(sessionId: string, message: string): Promise<ChatResponse>;
  getChatHistory(userId: string, limit?: number): Promise<ChatSession[]>;
  createSession(): Promise<string>;
}

interface ChatResponse {
  messageId: string;
  response: string;
  timestamp: number;
}

interface ChatSession {
  sessionId: string;
  messages: Message[];
  createdAt: number;
  updatedAt: number;
}
```

#### 4. Code Analyzer Module
- **CodeAnalyzerPage**: Code input area with language selector
- **CodeEditor**: Monaco editor for code input
- **AnalysisResults**: Display errors, warnings, and suggestions
- **FixSuggestions**: Actionable fix recommendations

**Interface with Backend**:
```typescript
interface CodeAnalyzerAPI {
  analyzeCode(code: string, language: string): Promise<AnalysisResult>;
  getAnalysisHistory(userId: string): Promise<AnalysisResult[]>;
}

interface AnalysisResult {
  analysisId: string;
  errors: CodeIssue[];
  warnings: CodeIssue[];
  suggestions: string[];
  optimizations: string[];
  timestamp: number;
}

interface CodeIssue {
  line: number;
  column: number;
  severity: 'error' | 'warning' | 'info';
  message: string;
  fix?: string;
}
```

#### 5. Study Planner Module
- **StudyPlannerPage**: Form for creating study plans
- **PlanForm**: Input fields for goals, timeline, skill level
- **PlanView**: Display generated study plan with milestones
- **ProgressTracker**: Visual progress indicators and checkboxes

**Interface with Backend**:
```typescript
interface StudyPlannerAPI {
  generatePlan(request: StudyPlanRequest): Promise<StudyPlan>;
  updateProgress(planId: string, milestoneId: string, completed: boolean): Promise<void>;
  getPlans(userId: string): Promise<StudyPlan[]>;
}

interface StudyPlanRequest {
  goal: string;
  currentLevel: string;
  timelineWeeks: number;
  hoursPerWeek: number;
}

interface StudyPlan {
  planId: string;
  goal: string;
  milestones: Milestone[];
  progress: number;
  createdAt: number;
}

interface Milestone {
  milestoneId: string;
  week: number;
  topics: string[];
  resources: string[];
  exercises: string[];
  estimatedHours: number;
  completed: boolean;
}
```

#### 6. Career Guidance Module
- **CareerGuidancePage**: Form for career goals and current skills
- **RoadmapView**: Visual career progression path
- **SkillGapAnalysis**: Display missing skills and recommendations
- **MilestoneTracker**: Track career milestone completion

**Interface with Backend**:
```typescript
interface CareerAPI {
  generateRoadmap(request: CareerRequest): Promise<CareerRoadmap>;
  updateSkills(roadmapId: string, skills: string[]): Promise<CareerRoadmap>;
  getRoadmaps(userId: string): Promise<CareerRoadmap[]>;
}

interface CareerRequest {
  targetRole: string;
  currentSkills: string[];
  experience: string;
}

interface CareerRoadmap {
  roadmapId: string;
  targetRole: string;
  stages: CareerStage[];
  skillGaps: string[];
  recommendations: string[];
  progress: number;
}

interface CareerStage {
  stageId: string;
  name: string;
  requiredSkills: string[];
  courses: string[];
  certifications: string[];
  projects: string[];
  timelineMonths: number;
  completed: boolean;
}
```

#### 7. Mock Interview Module
- **InterviewPage**: Interview session interface
- **QuestionDisplay**: Show current interview question
- **AnswerInput**: Text/code input for answers
- **FeedbackDisplay**: Show AI feedback and scores
- **PerformanceReport**: Summary of interview performance

**Interface with Backend**:
```typescript
interface InterviewAPI {
  startInterview(type: InterviewType, difficulty: string): Promise<InterviewSession>;
  submitAnswer(sessionId: string, questionId: string, answer: string): Promise<Feedback>;
  endInterview(sessionId: string): Promise<PerformanceReport>;
  getInterviewHistory(userId: string): Promise<InterviewSession[]>;
}

type InterviewType = 'coding' | 'system-design' | 'behavioral';

interface InterviewSession {
  sessionId: string;
  type: InterviewType;
  questions: Question[];
  currentQuestionIndex: number;
  startedAt: number;
}

interface Question {
  questionId: string;
  text: string;
  difficulty: string;
  expectedAnswer?: string;
}

interface Feedback {
  score: number;
  strengths: string[];
  weaknesses: string[];
  suggestions: string[];
}

interface PerformanceReport {
  overallScore: number;
  questionScores: { questionId: string; score: number }[];
  strengths: string[];
  weaknesses: string[];
  recommendations: string[];
  comparedToAverage: number;
}
```

#### 8. Document Summarizer Module
- **SummarizerPage**: File upload interface
- **FileUploader**: Drag-and-drop file upload component
- **SummaryDisplay**: Show generated summary
- **SummaryHistory**: List of previously summarized documents

**Interface with Backend**:
```typescript
interface SummarizerAPI {
  uploadDocument(file: File): Promise<UploadResponse>;
  summarizeDocument(documentId: string, detailLevel: 'brief' | 'moderate' | 'detailed'): Promise<Summary>;
  getSummaries(userId: string): Promise<Summary[]>;
  deleteDocument(documentId: string): Promise<void>;
}

interface UploadResponse {
  documentId: string;
  filename: string;
  size: number;
  uploadedAt: number;
}

interface Summary {
  summaryId: string;
  documentId: string;
  filename: string;
  summary: string;
  keyPoints: string[];
  topics: string[];
  detailLevel: string;
  createdAt: number;
}
```

### Backend Components (AWS Lambda Functions)

#### 1. Authentication Handler (`auth-handler`)
**Responsibility**: Manage user authentication operations via Cognito

**Functions**:
- `handleLogin(email, password)`: Authenticate user and return JWT tokens
- `handleRegister(email, password, name)`: Create new Cognito user
- `handlePasswordReset(email)`: Initiate password reset flow
- `handlePasswordConfirm(email, code, newPassword)`: Complete password reset

**AWS Services Used**: Cognito User Pool, CloudWatch Logs

**Environment Variables**:
- `COGNITO_USER_POOL_ID`
- `COGNITO_CLIENT_ID`

#### 2. Chat Handler (`chat-handler`)
**Responsibility**: Manage AI chat conversations

**Functions**:
- `sendMessage(userId, sessionId, message)`: Send message to Bedrock and return response
- `getChatHistory(userId, limit)`: Retrieve chat history from DynamoDB
- `createSession(userId)`: Create new chat session

**AWS Services Used**: Bedrock (Claude 3 Sonnet), DynamoDB (ChatSessions table), CloudWatch

**Bedrock Prompt Template**:
```
You are an AI mentor helping students and developers learn coding and advance their careers.
Be encouraging, clear, and provide practical examples.

Conversation History:
{conversation_history}

User Question: {user_message}

Provide a helpful, detailed response:
```

**DynamoDB Schema (ChatSessions)**:
```typescript
{
  PK: "USER#${userId}",
  SK: "SESSION#${sessionId}",
  sessionId: string,
  messages: [
    { role: 'user' | 'assistant', content: string, timestamp: number }
  ],
  createdAt: number,
  updatedAt: number
}
```

#### 3. Code Analyzer Handler (`code-analyzer-handler`)
**Responsibility**: Analyze code for errors and provide suggestions

**Functions**:
- `analyzeCode(userId, code, language)`: Send code to Bedrock for analysis
- `getAnalysisHistory(userId)`: Retrieve past analyses

**AWS Services Used**: Bedrock (Claude 3 Sonnet), DynamoDB (CodeAnalyses table)

**Bedrock Prompt Template**:
```
You are an expert code reviewer. Analyze the following {language} code for:
1. Syntax errors
2. Logical errors
3. Performance issues
4. Best practice violations
5. Security vulnerabilities

Code:
```{language}
{code}
```

Provide analysis in JSON format:
{
  "errors": [{"line": number, "message": string, "fix": string}],
  "warnings": [{"line": number, "message": string}],
  "suggestions": [string],
  "optimizations": [string]
}
```

#### 4. Study Planner Handler (`study-planner-handler`)
**Responsibility**: Generate personalized study plans

**Functions**:
- `generatePlan(userId, goal, currentLevel, timelineWeeks, hoursPerWeek)`: Create study plan
- `updateProgress(userId, planId, milestoneId, completed)`: Update milestone status
- `getPlans(userId)`: Retrieve user's study plans

**AWS Services Used**: Bedrock (Claude 3 Sonnet), DynamoDB (StudyPlans table)

**Bedrock Prompt Template**:
```
Create a detailed {timelineWeeks}-week study plan for learning {goal}.
Current skill level: {currentLevel}
Available time: {hoursPerWeek} hours per week

Generate a structured plan with:
- Weekly milestones
- Specific topics to cover each week
- Recommended resources (courses, books, tutorials)
- Practice exercises
- Time estimates for each activity

Format as JSON with this structure:
{
  "milestones": [
    {
      "week": number,
      "topics": [string],
      "resources": [string],
      "exercises": [string],
      "estimatedHours": number
    }
  ]
}
```

#### 5. Career Guidance Handler (`career-handler`)
**Responsibility**: Generate career roadmaps and guidance

**Functions**:
- `generateRoadmap(userId, targetRole, currentSkills, experience)`: Create career roadmap
- `updateSkills(userId, roadmapId, newSkills)`: Update skill set and recalculate
- `getRoadmaps(userId)`: Retrieve career roadmaps

**AWS Services Used**: Bedrock (Claude 3 Sonnet), DynamoDB (CareerRoadmaps table)

**Bedrock Prompt Template**:
```
Create a career roadmap for transitioning to {targetRole}.
Current skills: {currentSkills}
Experience level: {experience}

Provide:
1. Skill gap analysis
2. 3-4 career progression stages
3. Required skills for each stage
4. Recommended courses and certifications
5. Project ideas to build portfolio
6. Timeline estimates

Format as JSON.
```

#### 6. Interview Handler (`interview-handler`)
**Responsibility**: Manage mock interview sessions

**Functions**:
- `startInterview(userId, type, difficulty)`: Generate interview questions
- `submitAnswer(userId, sessionId, questionId, answer)`: Evaluate answer
- `endInterview(userId, sessionId)`: Generate performance report
- `getInterviewHistory(userId)`: Retrieve past interviews

**AWS Services Used**: Bedrock (Claude 3 Sonnet), DynamoDB (InterviewSessions table)

**Bedrock Prompt Templates**:

*Question Generation*:
```
Generate {count} {type} interview questions for {difficulty} level.
Type: {coding|system-design|behavioral}

Return JSON array of questions with difficulty ratings.
```

*Answer Evaluation*:
```
Evaluate this interview answer:
Question: {question}
Answer: {answer}

Provide:
- Score (0-100)
- Strengths
- Weaknesses
- Improvement suggestions

Format as JSON.
```

#### 7. Document Summarizer Handler (`summarizer-handler`)
**Responsibility**: Process and summarize uploaded documents

**Functions**:
- `uploadDocument(userId, file)`: Store file in S3 and extract text
- `summarizeDocument(userId, documentId, detailLevel)`: Generate summary
- `getSummaries(userId)`: Retrieve summaries
- `deleteDocument(userId, documentId)`: Remove document and summary

**AWS Services Used**: S3 (document storage), Bedrock (Claude 3 Haiku for summaries), DynamoDB (Summaries table)

**Text Extraction**: Use AWS Textract for PDFs or simple text extraction for TXT/DOCX

**Bedrock Prompt Template**:
```
Summarize the following educational content at {detailLevel} detail level.

Content:
{extracted_text}

Provide:
1. Main summary (2-3 paragraphs for brief, 5-7 for moderate, 10+ for detailed)
2. Key points (bullet list)
3. Important topics covered
4. Key formulas or definitions (if applicable)

Format as JSON.
```

#### 8. Dashboard Handler (`dashboard-handler`)
**Responsibility**: Aggregate data for dashboard display

**Functions**:
- `getDashboardData(userId)`: Query multiple DynamoDB tables and aggregate statistics

**AWS Services Used**: DynamoDB (multiple tables), CloudWatch (for metrics)

**Data Aggregation**:
- Count chat sessions from ChatSessions table
- Count code analyses from CodeAnalyses table
- Calculate study plan completion from StudyPlans table
- Retrieve recent activities across all tables
- Generate personalized recommendations based on activity patterns


## Data Models

### DynamoDB Table Schemas

#### 1. Users Table
**Purpose**: Store user profile information

**Primary Key**: 
- Partition Key: `userId` (String)

**Attributes**:
```typescript
{
  userId: string;           // UUID
  email: string;
  name: string;
  cognitoSub: string;       // Cognito user identifier
  createdAt: number;        // Unix timestamp
  lastLoginAt: number;
  preferences: {
    theme: 'light' | 'dark';
    notifications: boolean;
    language: string;
  };
  stats: {
    totalChats: number;
    codeAnalyses: number;
    studyPlans: number;
    interviews: number;
  };
}
```

**Indexes**: None required (simple key-value lookups)

#### 2. ChatSessions Table
**Purpose**: Store chat conversation history

**Primary Key**:
- Partition Key: `userId` (String)
- Sort Key: `sessionId` (String)

**Attributes**:
```typescript
{
  userId: string;
  sessionId: string;        // Format: "SESSION#${timestamp}#${uuid}"
  messages: Array<{
    messageId: string;
    role: 'user' | 'assistant';
    content: string;
    timestamp: number;
  }>;
  createdAt: number;
  updatedAt: number;
  messageCount: number;
}
```

**Global Secondary Index (GSI)**:
- GSI Name: `SessionsByDate`
- Partition Key: `userId`
- Sort Key: `createdAt`
- Purpose: Query recent sessions efficiently

**Access Patterns**:
- Get all sessions for a user: Query by `userId`
- Get specific session: Get by `userId` and `sessionId`
- Get recent sessions: Query GSI by `userId` with `createdAt` descending

#### 3. CodeAnalyses Table
**Purpose**: Store code analysis history

**Primary Key**:
- Partition Key: `userId` (String)
- Sort Key: `analysisId` (String)

**Attributes**:
```typescript
{
  userId: string;
  analysisId: string;       // Format: "ANALYSIS#${timestamp}#${uuid}"
  code: string;
  language: string;
  errors: Array<{
    line: number;
    column: number;
    severity: 'error' | 'warning' | 'info';
    message: string;
    fix?: string;
  }>;
  warnings: Array<CodeIssue>;
  suggestions: string[];
  optimizations: string[];
  createdAt: number;
}
```

**Access Patterns**:
- Get all analyses for a user: Query by `userId`
- Get specific analysis: Get by `userId` and `analysisId`
- Get recent analyses: Query by `userId` with `analysisId` descending (sort key contains timestamp)

#### 4. StudyPlans Table
**Purpose**: Store generated study plans and progress

**Primary Key**:
- Partition Key: `userId` (String)
- Sort Key: `planId` (String)

**Attributes**:
```typescript
{
  userId: string;
  planId: string;           // Format: "PLAN#${timestamp}#${uuid}"
  goal: string;
  currentLevel: string;
  timelineWeeks: number;
  hoursPerWeek: number;
  milestones: Array<{
    milestoneId: string;
    week: number;
    topics: string[];
    resources: string[];
    exercises: string[];
    estimatedHours: number;
    completed: boolean;
    completedAt?: number;
  }>;
  progress: number;         // 0-100 percentage
  status: 'active' | 'completed' | 'abandoned';
  createdAt: number;
  updatedAt: number;
}
```

**Global Secondary Index (GSI)**:
- GSI Name: `ActivePlans`
- Partition Key: `userId`
- Sort Key: `status`
- Purpose: Query active plans efficiently

**Access Patterns**:
- Get all plans for a user: Query by `userId`
- Get active plans: Query GSI by `userId` where `status = 'active'`
- Update milestone: Update item with milestone array modification

#### 5. CareerRoadmaps Table
**Purpose**: Store career guidance roadmaps

**Primary Key**:
- Partition Key: `userId` (String)
- Sort Key: `roadmapId` (String)

**Attributes**:
```typescript
{
  userId: string;
  roadmapId: string;        // Format: "ROADMAP#${timestamp}#${uuid}"
  targetRole: string;
  currentSkills: string[];
  experience: string;
  stages: Array<{
    stageId: string;
    name: string;
    requiredSkills: string[];
    courses: string[];
    certifications: string[];
    projects: string[];
    timelineMonths: number;
    completed: boolean;
  }>;
  skillGaps: string[];
  recommendations: string[];
  progress: number;         // 0-100 percentage
  createdAt: number;
  updatedAt: number;
}
```

**Access Patterns**:
- Get all roadmaps for a user: Query by `userId`
- Get specific roadmap: Get by `userId` and `roadmapId`
- Update skills and recalculate: Update item with new skills array

#### 6. InterviewSessions Table
**Purpose**: Store mock interview sessions and results

**Primary Key**:
- Partition Key: `userId` (String)
- Sort Key: `sessionId` (String)

**Attributes**:
```typescript
{
  userId: string;
  sessionId: string;        // Format: "INTERVIEW#${timestamp}#${uuid}"
  type: 'coding' | 'system-design' | 'behavioral';
  difficulty: string;
  questions: Array<{
    questionId: string;
    text: string;
    difficulty: string;
    answer?: string;
    feedback?: {
      score: number;
      strengths: string[];
      weaknesses: string[];
      suggestions: string[];
    };
  }>;
  overallScore?: number;
  performanceReport?: {
    strengths: string[];
    weaknesses: string[];
    recommendations: string[];
    comparedToAverage: number;
  };
  status: 'in-progress' | 'completed';
  startedAt: number;
  completedAt?: number;
}
```

**Global Secondary Index (GSI)**:
- GSI Name: `InterviewsByType`
- Partition Key: `userId`
- Sort Key: `type`
- Purpose: Query interviews by type for analytics

**Access Patterns**:
- Get all interviews for a user: Query by `userId`
- Get interviews by type: Query GSI by `userId` and `type`
- Get recent interviews: Query by `userId` with `sessionId` descending

#### 7. DocumentSummaries Table
**Purpose**: Store document metadata and summaries

**Primary Key**:
- Partition Key: `userId` (String)
- Sort Key: `documentId` (String)

**Attributes**:
```typescript
{
  userId: string;
  documentId: string;       // Format: "DOC#${timestamp}#${uuid}"
  filename: string;
  fileSize: number;
  fileType: string;         // 'pdf' | 'txt' | 'docx'
  s3Key: string;            // S3 object key
  s3Bucket: string;
  summary?: {
    text: string;
    keyPoints: string[];
    topics: string[];
    detailLevel: 'brief' | 'moderate' | 'detailed';
    generatedAt: number;
  };
  uploadedAt: number;
  summarizedAt?: number;
}
```

**Access Patterns**:
- Get all documents for a user: Query by `userId`
- Get specific document: Get by `userId` and `documentId`
- Delete document: Delete item and corresponding S3 object

### S3 Bucket Structure

**Bucket Name**: `ai-mentor-documents-${environment}`

**Folder Structure**:
```
/users/
  /{userId}/
    /documents/
      /{documentId}.pdf
      /{documentId}.txt
      /{documentId}.docx
    /summaries/
      /{documentId}-summary.json
```

**Object Metadata**:
- `x-amz-meta-user-id`: User identifier
- `x-amz-meta-document-id`: Document identifier
- `x-amz-meta-filename`: Original filename
- `x-amz-meta-upload-date`: Upload timestamp

**Lifecycle Policies**:
- Transition to S3 Intelligent-Tiering after 30 days
- Transition to S3 Glacier after 90 days
- Delete after 365 days (configurable)

**Security**:
- Server-side encryption (SSE-S3)
- Bucket policy restricting access to Lambda execution role
- Presigned URLs for temporary access (1-hour expiration)

### API Gateway Endpoints

**Base URL**: `https://api.ai-mentor.com/v1`

#### Authentication Endpoints
```
POST   /auth/register
POST   /auth/login
POST   /auth/refresh
POST   /auth/reset-password
POST   /auth/confirm-reset
POST   /auth/logout
```

#### Chat Endpoints
```
POST   /chat/sessions              # Create new session
GET    /chat/sessions              # List user's sessions
GET    /chat/sessions/{sessionId}  # Get specific session
POST   /chat/sessions/{sessionId}/messages  # Send message
DELETE /chat/sessions/{sessionId}  # Delete session
```

#### Code Analysis Endpoints
```
POST   /code/analyze               # Analyze code
GET    /code/analyses              # List user's analyses
GET    /code/analyses/{analysisId} # Get specific analysis
```

#### Study Plan Endpoints
```
POST   /study/plans                # Generate study plan
GET    /study/plans                # List user's plans
GET    /study/plans/{planId}       # Get specific plan
PATCH  /study/plans/{planId}/milestones/{milestoneId}  # Update milestone
DELETE /study/plans/{planId}       # Delete plan
```

#### Career Guidance Endpoints
```
POST   /career/roadmaps            # Generate career roadmap
GET    /career/roadmaps            # List user's roadmaps
GET    /career/roadmaps/{roadmapId}  # Get specific roadmap
PATCH  /career/roadmaps/{roadmapId}/skills  # Update skills
```

#### Interview Endpoints
```
POST   /interviews                 # Start interview session
GET    /interviews                 # List user's interviews
GET    /interviews/{sessionId}     # Get specific interview
POST   /interviews/{sessionId}/answers  # Submit answer
POST   /interviews/{sessionId}/complete  # End interview
```

#### Document Endpoints
```
POST   /documents/upload           # Upload document
GET    /documents                  # List user's documents
GET    /documents/{documentId}     # Get document metadata
POST   /documents/{documentId}/summarize  # Generate summary
DELETE /documents/{documentId}     # Delete document
```

#### Dashboard Endpoint
```
GET    /dashboard                  # Get dashboard data
```

**Request/Response Format**: All endpoints use JSON

**Authentication**: All endpoints except `/auth/*` require JWT token in `Authorization: Bearer {token}` header

**Rate Limiting**: 1000 requests per minute per user (enforced by API Gateway)

**Error Response Format**:
```typescript
{
  error: {
    code: string;           // e.g., "INVALID_INPUT", "UNAUTHORIZED"
    message: string;        // Human-readable error message
    details?: any;          // Additional error context
  }
}
```


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Authentication and Authorization Properties

**Property 1: Valid Registration Creates Accounts**
*For any* valid user registration data (email, password meeting complexity requirements, name), submitting the registration should successfully create a Cognito user account and return success confirmation.
**Validates: Requirements 1.1, 1.5**

**Property 2: Valid Credentials Issue Tokens**
*For any* registered user with valid credentials, authentication should succeed and return a valid JWT session token with appropriate expiration time.
**Validates: Requirements 1.2**

**Property 3: Expired Tokens Are Rejected**
*For any* expired session token, attempts to access protected endpoints should be rejected with 401 Unauthorized status regardless of which endpoint is accessed.
**Validates: Requirements 1.3, 1.6**

**Property 4: Password Reset Flow Completes**
*For any* registered user requesting password reset, the system should send a verification code and allow password update when the correct code is provided.
**Validates: Requirements 1.4**

**Property 5: Password Complexity Enforcement**
*For any* password string, the system should accept it only if it contains at least 8 characters including uppercase, lowercase, number, and special character; all non-compliant passwords should be rejected.
**Validates: Requirements 1.5**

### AI Chat Mentor Properties

**Property 6: Chat Responses Within Time Limit**
*For any* user message sent to the AI mentor, the system should return a response within 5 seconds.
**Validates: Requirements 2.1**

**Property 7: Unique Session Identifiers**
*For any* new chat session creation, the system should generate a unique session identifier and store a corresponding record in DynamoDB.
**Validates: Requirements 2.2**

**Property 8: Message Persistence**
*For any* message sent in a chat session, both the user message and AI response should appear in the session history when retrieved.
**Validates: Requirements 2.3**

**Property 9: Chat History Ordering**
*For any* user with multiple chat sessions, retrieving chat history should return all sessions ordered by timestamp (most recent first).
**Validates: Requirements 2.4**

**Property 10: Multi-Turn Conversation Support**
*For any* chat session, the system should successfully handle at least 10 consecutive message exchanges without errors.
**Validates: Requirements 2.6**

**Property 11: Code Formatting in Responses**
*For any* user message containing code snippets (identified by code block markers), the AI response should include properly formatted and syntax-highlighted code blocks.
**Validates: Requirements 2.7**

### Code Analysis Properties

**Property 12: Code Analysis Invokes Bedrock**
*For any* code submission for analysis, the system should invoke AWS Bedrock with the code and language parameters.
**Validates: Requirements 3.1**

**Property 13: Analysis Response Completeness**
*For any* completed code analysis, the response should include all required fields: error descriptions, line numbers, severity levels, and fix recommendations.
**Validates: Requirements 3.4**

**Property 14: Multi-Language Support**
*For any* code submission in Python, JavaScript, Java, C++, or Go, the system should successfully process the analysis request without language-related errors.
**Validates: Requirements 3.5**

**Property 15: Analysis History Persistence**
*For any* code analysis performed, the analysis results should be stored in DynamoDB and retrievable in the user's analysis history.
**Validates: Requirements 3.7**

### Study Plan Properties

**Property 16: Study Plan Generation**
*For any* valid study plan request (goal, skill level, timeline, hours per week), the system should generate a structured plan with weekly milestones.
**Validates: Requirements 4.1**

**Property 17: Study Plan Completeness**
*For any* generated study plan, each milestone should include topics, resources, practice exercises, and time estimates.
**Validates: Requirements 4.2**

**Property 18: Study Plan Unique Identifiers**
*For any* created study plan, the system should store it in DynamoDB with a unique plan identifier that can be used for future retrieval.
**Validates: Requirements 4.3**

**Property 19: Milestone Progress Updates**
*For any* study plan milestone marked as complete, the system should update the milestone's completed status and recalculate the overall plan progress percentage in DynamoDB.
**Validates: Requirements 4.4**

**Property 20: Study Plan Modifications**
*For any* study plan modification request, the system should regenerate the plan incorporating the requested changes while preserving the plan identifier.
**Validates: Requirements 4.5**

**Property 21: Progress Percentage Calculation**
*For any* study plan, the progress percentage should equal (number of completed milestones / total milestones) × 100.
**Validates: Requirements 4.6**

### Career Guidance Properties

**Property 22: Career Roadmap Generation**
*For any* valid career roadmap request (target role, current skills, experience), the system should generate a structured roadmap with career stages, skill gaps, and recommendations.
**Validates: Requirements 5.1**

**Property 23: Roadmap Content Completeness**
*For any* generated career roadmap, it should include skill gaps, recommended courses, certifications, and project ideas.
**Validates: Requirements 5.2**

**Property 24: Roadmap Persistence**
*For any* created career roadmap, the system should store it in DynamoDB with milestone tracking capabilities and a unique roadmap identifier.
**Validates: Requirements 5.3**

**Property 25: Minimum Career Stages**
*For any* generated career roadmap, it should contain at least 3 career progression stages, each with specific skill requirements.
**Validates: Requirements 5.4**

**Property 26: Skill Update Recalculation**
*For any* career roadmap, when the user updates their current skills, the system should recalculate the roadmap and update which milestones are marked as completed.
**Validates: Requirements 5.5**

**Property 27: Career Path Support**
*For any* career path request in Web Development, Data Science, DevOps, Mobile Development, or Cloud Architecture, the system should successfully generate an appropriate roadmap.
**Validates: Requirements 5.6**

### Mock Interview Properties

**Property 28: Interview Question Generation**
*For any* interview start request with specified type (coding, system-design, behavioral) and difficulty level, the system should generate appropriate interview questions.
**Validates: Requirements 6.1**

**Property 29: Interview Report Structure**
*For any* completed mock interview session, the performance report should include overall score, question scores, strengths, weaknesses, and improvement recommendations.
**Validates: Requirements 6.3**

**Property 30: Interview Type Support**
*For any* interview type (Technical Coding, System Design, Behavioral), the system should successfully start an interview session of that type.
**Validates: Requirements 6.4**

**Property 31: Coding Interview Code Submission**
*For any* coding interview session, the system should accept code submissions and return evaluation feedback.
**Validates: Requirements 6.5**

**Property 32: Interview Session Persistence**
*For any* mock interview session, the session data should be stored in DynamoDB and retrievable in the user's interview history.
**Validates: Requirements 6.6**

**Property 33: Interview Performance Trends**
*For any* user with multiple completed interviews, the system should calculate and display performance trends showing improvement or decline over time.
**Validates: Requirements 6.7**

### Document Summarization Properties

**Property 34: Document Storage with Unique Keys**
*For any* uploaded document (PDF, TXT, DOCX), the system should store it in S3 with a unique key combining user ID and timestamp.
**Validates: Requirements 7.1**

**Property 35: Summarization Pipeline**
*For any* uploaded document, the system should extract text content and invoke AWS Bedrock for summarization.
**Validates: Requirements 7.2**

**Property 36: File Size Limits**
*For any* file upload, the system should accept files up to 10MB and reject files larger than 10MB with an appropriate error message.
**Validates: Requirements 7.4**

**Property 37: Summary Detail Levels**
*For any* summarization request with specified detail level (brief, moderate, detailed), the system should generate a summary at that detail level.
**Validates: Requirements 7.5**

**Property 38: Document Metadata Persistence**
*For any* uploaded document and generated summary, the system should store metadata and summary content in DynamoDB for future retrieval.
**Validates: Requirements 7.6**

### Dashboard Properties

**Property 39: Dashboard Data Aggregation**
*For any* dashboard request, the response should include recent chat sessions, active study plans, career roadmap progress, and interview scores.
**Validates: Requirements 8.1**

**Property 40: Learning Statistics Calculation**
*For any* dashboard request, the statistics should accurately reflect total chat messages, code analyses performed, study plan completion rate, and interview attempts based on stored data.
**Validates: Requirements 8.2**

**Property 41: Incomplete Milestone Display**
*For any* user with study plans containing incomplete milestones, the dashboard should display those incomplete milestones with their deadlines.
**Validates: Requirements 8.3**

**Property 42: Feature Access Links**
*For any* dashboard response, it should include navigation links or identifiers for all major features: AI Chat, Code Analyzer, Study Planner, Mock Interview, and Document Summarizer.
**Validates: Requirements 8.4**

**Property 43: Progress Visualization Data**
*For any* dashboard request, the response should include progress data (percentages, completion counts) suitable for chart and graph visualization.
**Validates: Requirements 8.6**

**Property 44: Achievement Badge Triggers**
*For any* completed learning milestone, the dashboard should include achievement badge data or indicators for that milestone.
**Validates: Requirements 8.7**

### Lambda Function Properties

**Property 45: Endpoint Routing**
*For any* API endpoint request, API Gateway should route it to the correct Lambda function handler based on the endpoint path.
**Validates: Requirements 9.2**

**Property 46: Lambda Execution Time**
*For any* Lambda function operation except document processing, execution should complete within 30 seconds.
**Validates: Requirements 9.3**

**Property 47: Bedrock Integration**
*For any* Lambda function requiring AI capabilities (chat, code analysis, study planning, career guidance, interviews, summarization), the function should invoke AWS Bedrock APIs.
**Validates: Requirements 9.4**

**Property 48: Error Status Codes**
*For any* Lambda function error, the response should include an appropriate HTTP status code (400 for client errors, 401 for authentication failures, 500 for server errors).
**Validates: Requirements 9.5**

**Property 49: Lambda Handler Completeness**
*For any* required backend operation (auth, chat, code-analysis, study-plan, career-roadmap, interview, summarize, upload, dashboard, user-profile), a corresponding Lambda function handler should exist and be callable.
**Validates: Requirements 9.7**

### Database Properties

**Property 50: Required Tables Exist**
*For any* system deployment, all required DynamoDB tables should exist: Users, ChatSessions, CodeAnalyses, StudyPlans, CareerRoadmaps, InterviewSessions, DocumentSummaries.
**Validates: Requirements 10.2**

**Property 51: Timestamp Range Queries**
*For any* chat history query with a timestamp range, the system should retrieve only records within that range ordered by timestamp.
**Validates: Requirements 10.4**

**Property 52: Concurrent Write Handling**
*For any* two concurrent write operations to the same user's data, both operations should complete successfully without data corruption or loss.
**Validates: Requirements 10.6**

### File Storage Properties

**Property 53: S3 Storage with Unique Keys**
*For any* file upload, the system should store the file in S3 with a unique key, and no two files should have the same S3 key.
**Validates: Requirements 11.1**

**Property 54: Presigned URL Expiration**
*For any* generated presigned URL for file access, the URL should have an expiration time of exactly 1 hour.
**Validates: Requirements 11.3**

**Property 55: Document Deletion Completeness**
*For any* document deletion request, the system should remove both the S3 file and the DynamoDB metadata record.
**Validates: Requirements 11.5**

**Property 56: File Size Enforcement**
*For any* file upload, the system should reject files larger than 10MB with an appropriate error message.
**Validates: Requirements 11.6**

**Property 57: S3 Path Structure**
*For any* uploaded file, the S3 key should follow the hierarchical structure: user_id/document_type/filename.
**Validates: Requirements 11.7**

### API Gateway Properties

**Property 58: Authentication Token Validation**
*For any* request to a protected endpoint, API Gateway should validate the Cognito authentication token and reject requests with invalid or missing tokens.
**Validates: Requirements 12.2**

**Property 59: Rate Limiting**
*For any* user making more than 1000 requests per minute, API Gateway should throttle subsequent requests and return 429 Too Many Requests status.
**Validates: Requirements 12.3, 12.4**

**Property 60: Request Logging**
*For any* API request, the request details should appear in CloudWatch Logs including timestamp, endpoint, user ID, and response status.
**Validates: Requirements 12.6**

**Property 61: Request Validation**
*For any* API request missing required parameters or containing invalid data types, API Gateway should reject the request with 400 Bad Request status before invoking Lambda.
**Validates: Requirements 12.7**

### Monitoring Properties

**Property 62: Lambda Log Collection**
*For any* Lambda function execution, the function logs should appear in CloudWatch Logs within 1 minute of execution.
**Validates: Requirements 14.1**

**Property 63: Error Log Completeness**
*For any* error occurring in a Lambda function, the CloudWatch log entry should include error message, stack trace, and execution context.
**Validates: Requirements 14.2**

**Property 64: Custom Metrics Publishing**
*For any* API request, code analysis, or AI model invocation, corresponding custom metrics should be published to CloudWatch.
**Validates: Requirements 14.3**

### Security Properties

**Property 65: Input Sanitization**
*For any* user input containing potentially malicious content (SQL injection patterns, XSS scripts, command injection), the system should sanitize or reject the input before processing.
**Validates: Requirements 15.5**

**Property 66: Request Signature Validation**
*For any* API request, API Gateway should validate the request signature and reject requests with invalid or missing signatures.
**Validates: Requirements 15.7**

### Performance and Resilience Properties

**Property 67: Bedrock Retry Logic**
*For any* AWS Bedrock API call that fails with a transient error, the system should retry the request with exponential backoff before returning an error to the user.
**Validates: Requirements 16.4**

**Property 68: Response Caching**
*For any* identical AI request made within a caching window, the system should return the cached response instead of invoking Bedrock again.
**Validates: Requirements 17.4**

**Property 69: User-Friendly Error Messages**
*For any* error response, the message should be user-friendly and should not expose internal system details like stack traces, database queries, or AWS service errors.
**Validates: Requirements 18.1**

**Property 70: Bedrock Failure Retry Count**
*For any* AWS Bedrock API call that fails, the system should retry exactly 3 times with exponential backoff before returning an error.
**Validates: Requirements 18.2**

**Property 71: Database Error Handling**
*For any* DynamoDB operation failure, the system should log the error to CloudWatch and return an appropriate HTTP status code (500 for server errors, 400 for validation errors).
**Validates: Requirements 18.3**

**Property 72: Circuit Breaker Pattern**
*For any* external service (Bedrock, S3) experiencing repeated failures, the circuit breaker should open after a threshold of failures and reject requests without attempting the call.
**Validates: Requirements 18.4**

**Property 73: Upload Error Messages**
*For any* file upload failure, the error message should clearly indicate the failure reason: size limit exceeded, unsupported format, or network error.
**Validates: Requirements 18.5**

**Property 74: Timeout Handling**
*For any* Lambda function approaching timeout, the function should handle the timeout gracefully and return a partial result or appropriate error message rather than abruptly terminating.
**Validates: Requirements 18.6**

**Property 75: Overload Response**
*For any* system experiencing high load beyond capacity, API Gateway should return 503 Service Unavailable with a Retry-After header indicating when to retry.
**Validates: Requirements 18.7**


## Error Handling

### Error Categories and Handling Strategies

#### 1. Client Errors (4xx)

**400 Bad Request**
- **Causes**: Invalid input parameters, malformed JSON, missing required fields
- **Handling**: Validate all inputs at API Gateway level before Lambda invocation
- **Response Format**:
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Missing required field: email",
    "details": {
      "field": "email",
      "constraint": "required"
    }
  }
}
```

**401 Unauthorized**
- **Causes**: Missing authentication token, expired token, invalid token
- **Handling**: API Gateway validates Cognito JWT tokens before routing
- **Response Format**:
```json
{
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required. Please log in.",
    "details": {
      "reason": "token_expired"
    }
  }
}
```

**403 Forbidden**
- **Causes**: User lacks permission to access resource (e.g., accessing another user's data)
- **Handling**: Lambda functions verify user ID matches resource owner
- **Response Format**:
```json
{
  "error": {
    "code": "FORBIDDEN",
    "message": "You don't have permission to access this resource."
  }
}
```

**404 Not Found**
- **Causes**: Requested resource doesn't exist (session, plan, document)
- **Handling**: Lambda functions check DynamoDB/S3 before processing
- **Response Format**:
```json
{
  "error": {
    "code": "NOT_FOUND",
    "message": "Study plan not found.",
    "details": {
      "resourceType": "study_plan",
      "resourceId": "PLAN#123456"
    }
  }
}
```

**413 Payload Too Large**
- **Causes**: File upload exceeds 10MB limit
- **Handling**: API Gateway enforces payload size limits
- **Response Format**:
```json
{
  "error": {
    "code": "FILE_TOO_LARGE",
    "message": "File size exceeds maximum limit of 10MB.",
    "details": {
      "fileSize": 15728640,
      "maxSize": 10485760
    }
  }
}
```

**429 Too Many Requests**
- **Causes**: User exceeds rate limit (1000 req/min)
- **Handling**: API Gateway throttling
- **Response Format**:
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests. Please try again later."
  }
}
```
- **Headers**: `Retry-After: 60`

#### 2. Server Errors (5xx)

**500 Internal Server Error**
- **Causes**: Unhandled exceptions, programming errors, unexpected conditions
- **Handling**: 
  - Catch all exceptions in Lambda functions
  - Log full error details to CloudWatch
  - Return sanitized error to user
- **Response Format**:
```json
{
  "error": {
    "code": "INTERNAL_ERROR",
    "message": "An unexpected error occurred. Please try again.",
    "requestId": "abc-123-def-456"
  }
}
```

**502 Bad Gateway**
- **Causes**: Lambda function returns invalid response format
- **Handling**: Ensure all Lambda responses follow API Gateway integration format
- **Response Format**: API Gateway default error response

**503 Service Unavailable**
- **Causes**: System overload, AWS service degradation, circuit breaker open
- **Handling**: 
  - API Gateway returns 503 when Lambda concurrency limit reached
  - Circuit breaker opens after repeated external service failures
- **Response Format**:
```json
{
  "error": {
    "code": "SERVICE_UNAVAILABLE",
    "message": "Service temporarily unavailable. Please try again shortly."
  }
}
```
- **Headers**: `Retry-After: 30`

**504 Gateway Timeout**
- **Causes**: Lambda function exceeds 30-second timeout
- **Handling**: 
  - Implement timeout handling in Lambda functions
  - Return partial results when possible
  - For long operations (document processing), use async patterns
- **Response Format**:
```json
{
  "error": {
    "code": "TIMEOUT",
    "message": "Request timed out. Please try again with a smaller document."
  }
}
```

#### 3. External Service Errors

**AWS Bedrock Errors**
- **Throttling**: Implement exponential backoff retry (3 attempts)
- **Model Errors**: Catch and return user-friendly message
- **Timeout**: Set appropriate timeout values, handle gracefully
- **Handling Strategy**:
```typescript
async function invokeBedrock(prompt: string, maxRetries = 3): Promise<string> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const response = await bedrockClient.invokeModel({
        modelId: 'anthropic.claude-3-sonnet',
        body: JSON.stringify({ prompt })
      });
      return response.body;
    } catch (error) {
      if (error.code === 'ThrottlingException' && attempt < maxRetries) {
        const delay = Math.pow(2, attempt) * 1000; // Exponential backoff
        await sleep(delay);
        continue;
      }
      throw new Error('AI service temporarily unavailable');
    }
  }
}
```

**DynamoDB Errors**
- **ProvisionedThroughputExceededException**: Retry with exponential backoff
- **ConditionalCheckFailedException**: Return 409 Conflict to user
- **ResourceNotFoundException**: Return 404 Not Found
- **Handling Strategy**: Use AWS SDK built-in retry logic with custom error mapping

**S3 Errors**
- **NoSuchKey**: Return 404 Not Found
- **AccessDenied**: Log security issue, return 403 Forbidden
- **SlowDown**: Implement exponential backoff
- **Handling Strategy**: Validate file existence before operations, use presigned URLs for uploads

**Cognito Errors**
- **UserNotFoundException**: Return generic "Invalid credentials" (security)
- **NotAuthorizedException**: Return 401 Unauthorized
- **UsernameExistsException**: Return 409 Conflict with helpful message
- **InvalidPasswordException**: Return 400 with password requirements

#### 4. Circuit Breaker Implementation

**Purpose**: Prevent cascading failures when external services are degraded

**Configuration**:
- **Failure Threshold**: 5 consecutive failures
- **Timeout**: 30 seconds
- **Reset Timeout**: 60 seconds (time before attempting to close circuit)

**States**:
1. **Closed**: Normal operation, requests pass through
2. **Open**: Failures exceeded threshold, requests fail immediately
3. **Half-Open**: Testing if service recovered, limited requests allowed

**Implementation**:
```typescript
class CircuitBreaker {
  private state: 'CLOSED' | 'OPEN' | 'HALF_OPEN' = 'CLOSED';
  private failureCount = 0;
  private lastFailureTime?: number;
  
  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === 'OPEN') {
      if (Date.now() - this.lastFailureTime! > 60000) {
        this.state = 'HALF_OPEN';
      } else {
        throw new Error('Circuit breaker is OPEN');
      }
    }
    
    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess() {
    this.failureCount = 0;
    this.state = 'CLOSED';
  }
  
  private onFailure() {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    if (this.failureCount >= 5) {
      this.state = 'OPEN';
    }
  }
}
```

#### 5. Logging Strategy

**Log Levels**:
- **ERROR**: Unhandled exceptions, external service failures, data corruption
- **WARN**: Handled errors, retry attempts, deprecated API usage
- **INFO**: Request/response logging, business events (user registration, plan creation)
- **DEBUG**: Detailed execution flow (development only)

**Log Format** (JSON for CloudWatch Insights):
```json
{
  "timestamp": "2024-01-15T10:30:45.123Z",
  "level": "ERROR",
  "requestId": "abc-123-def-456",
  "userId": "user-789",
  "function": "chat-handler",
  "message": "Bedrock API call failed",
  "error": {
    "type": "ThrottlingException",
    "message": "Rate exceeded",
    "stack": "..."
  },
  "context": {
    "sessionId": "SESSION#123",
    "attempt": 3
  }
}
```

**CloudWatch Insights Queries**:
```
# Error rate by function
fields @timestamp, function, message
| filter level = "ERROR"
| stats count() by function
| sort count desc

# Slow requests (>3 seconds)
fields @timestamp, function, duration
| filter duration > 3000
| sort duration desc

# Failed Bedrock calls
fields @timestamp, userId, error.message
| filter message like /Bedrock.*failed/
| stats count() by bin(5m)
```

#### 6. Monitoring and Alerting

**CloudWatch Alarms**:

1. **High Error Rate**
   - Metric: Error count / Total requests
   - Threshold: > 5% over 5 minutes
   - Action: SNS notification to ops team

2. **Slow Response Time**
   - Metric: Average Lambda duration
   - Threshold: > 3 seconds over 5 minutes
   - Action: SNS notification

3. **Failed Authentication Spike**
   - Metric: 401 response count
   - Threshold: > 10 per minute
   - Action: SNS notification (potential security issue)

4. **Bedrock Throttling**
   - Metric: Bedrock throttle errors
   - Threshold: > 5 per minute
   - Action: SNS notification, consider request caching

5. **DynamoDB Throttling**
   - Metric: DynamoDB throttle errors
   - Threshold: > 3 per minute
   - Action: Auto-scaling trigger, SNS notification

**Alarm Response Procedures**:
- High error rate: Check CloudWatch Logs for error patterns, verify AWS service health
- Slow response: Check Bedrock latency, DynamoDB performance, Lambda memory configuration
- Auth spike: Investigate for brute force attack, consider temporary IP blocking
- Throttling: Increase provisioned capacity or implement request queuing


## Testing Strategy

### Overview

The AI Personal Mentor system requires a comprehensive testing approach combining unit tests, property-based tests, integration tests, and end-to-end tests. This multi-layered strategy ensures both specific functionality and universal correctness properties are validated.

### Testing Philosophy

**Dual Testing Approach**:
- **Unit Tests**: Verify specific examples, edge cases, and error conditions
- **Property-Based Tests**: Verify universal properties across all inputs through randomization
- **Balance**: Avoid excessive unit tests; property-based tests handle input coverage
- **Complementary**: Both are necessary for comprehensive validation

### Property-Based Testing

**Framework**: Use **fast-check** for TypeScript/JavaScript Lambda functions

**Configuration**:
- **Minimum iterations**: 100 runs per property test (due to randomization)
- **Timeout**: 30 seconds per property test
- **Shrinking**: Enable automatic counterexample minimization

**Property Test Structure**:
```typescript
import fc from 'fast-check';

describe('Feature: ai-personal-mentor, Property 1: Valid Registration Creates Accounts', () => {
  it('should create accounts for any valid registration data', async () => {
    await fc.assert(
      fc.asyncProperty(
        fc.emailAddress(),
        fc.string({ minLength: 8 }).filter(isValidPassword),
        fc.string({ minLength: 1, maxLength: 100 }),
        async (email, password, name) => {
          const result = await registerUser(email, password, name);
          expect(result.success).toBe(true);
          expect(result.userId).toBeDefined();
          
          // Verify account exists in Cognito
          const user = await getCognitoUser(email);
          expect(user).toBeDefined();
        }
      ),
      { numRuns: 100 }
    );
  });
});
```

**Generator Strategies**:

*Authentication Generators*:
```typescript
// Valid email generator
const validEmail = fc.emailAddress();

// Valid password generator (meets complexity requirements)
const validPassword = fc.string({ minLength: 8, maxLength: 128 })
  .filter(pwd => 
    /[A-Z]/.test(pwd) && 
    /[a-z]/.test(pwd) && 
    /[0-9]/.test(pwd) && 
    /[!@#$%^&*]/.test(pwd)
  );

// Invalid password generator (for negative tests)
const invalidPassword = fc.oneof(
  fc.string({ maxLength: 7 }), // Too short
  fc.string({ minLength: 8 }).filter(pwd => !/[A-Z]/.test(pwd)), // No uppercase
  fc.string({ minLength: 8 }).filter(pwd => !/[0-9]/.test(pwd))  // No number
);
```

*Chat Message Generators*:
```typescript
// Regular message
const chatMessage = fc.string({ minLength: 1, maxLength: 2000 });

// Message with code snippet
const messageWithCode = fc.tuple(
  fc.string({ minLength: 1, maxLength: 500 }),
  fc.constantFrom('python', 'javascript', 'java'),
  fc.string({ minLength: 10, maxLength: 500 })
).map(([text, lang, code]) => `${text}\n\`\`\`${lang}\n${code}\n\`\`\``);
```

*Study Plan Generators*:
```typescript
const studyPlanRequest = fc.record({
  goal: fc.constantFrom(
    'Learn Python', 'Master React', 'Data Science Fundamentals',
    'AWS Certification', 'System Design'
  ),
  currentLevel: fc.constantFrom('beginner', 'intermediate', 'advanced'),
  timelineWeeks: fc.integer({ min: 1, max: 52 }),
  hoursPerWeek: fc.integer({ min: 1, max: 40 })
});
```

*File Upload Generators*:
```typescript
// Valid file size (under 10MB)
const validFileSize = fc.integer({ min: 1, max: 10 * 1024 * 1024 });

// Invalid file size (over 10MB)
const invalidFileSize = fc.integer({ min: 10 * 1024 * 1024 + 1, max: 50 * 1024 * 1024 });

// File type generator
const fileType = fc.constantFrom('pdf', 'txt', 'docx');
```

### Unit Testing

**Framework**: Jest for TypeScript/JavaScript

**Focus Areas**:
1. **Specific Examples**: Test known inputs with expected outputs
2. **Edge Cases**: Empty inputs, boundary values, special characters
3. **Error Conditions**: Invalid inputs, service failures, timeouts
4. **Integration Points**: Component interactions, API contracts

**Unit Test Examples**:

*Authentication Tests*:
```typescript
describe('Authentication Handler', () => {
  it('should reject registration with existing email', async () => {
    await registerUser('test@example.com', 'ValidPass123!', 'Test User');
    
    const result = await registerUser('test@example.com', 'AnotherPass456!', 'Another User');
    
    expect(result.success).toBe(false);
    expect(result.error.code).toBe('USERNAME_EXISTS');
  });
  
  it('should handle Cognito service errors gracefully', async () => {
    mockCognito.signUp.mockRejectedValue(new Error('Service unavailable'));
    
    const result = await registerUser('test@example.com', 'ValidPass123!', 'Test User');
    
    expect(result.success).toBe(false);
    expect(result.error.message).not.toContain('Service unavailable'); // Sanitized
  });
});
```

*Chat Handler Tests*:
```typescript
describe('Chat Handler', () => {
  it('should handle empty message history', async () => {
    const response = await sendMessage('new-session-id', 'Hello');
    
    expect(response.messageId).toBeDefined();
    expect(response.response).toBeTruthy();
  });
  
  it('should format code blocks in responses', async () => {
    mockBedrock.invokeModel.mockResolvedValue({
      body: 'Here is the code:\n```python\nprint("hello")\n```'
    });
    
    const response = await sendMessage('session-id', 'Show me Python code');
    
    expect(response.response).toContain('```python');
    expect(response.response).toContain('print("hello")');
  });
});
```

*Error Handling Tests*:
```typescript
describe('Error Handling', () => {
  it('should retry Bedrock calls on throttling', async () => {
    mockBedrock.invokeModel
      .mockRejectedValueOnce({ code: 'ThrottlingException' })
      .mockRejectedValueOnce({ code: 'ThrottlingException' })
      .mockResolvedValueOnce({ body: 'Success' });
    
    const response = await invokeBedrock('test prompt');
    
    expect(mockBedrock.invokeModel).toHaveBeenCalledTimes(3);
    expect(response).toBe('Success');
  });
  
  it('should open circuit breaker after repeated failures', async () => {
    mockBedrock.invokeModel.mockRejectedValue(new Error('Service error'));
    
    // Trigger 5 failures
    for (let i = 0; i < 5; i++) {
      await expect(invokeBedrock('test')).rejects.toThrow();
    }
    
    // Circuit should be open, fail immediately without calling Bedrock
    await expect(invokeBedrock('test')).rejects.toThrow('Circuit breaker is OPEN');
    expect(mockBedrock.invokeModel).toHaveBeenCalledTimes(5); // Not 6
  });
});
```

### Integration Testing

**Purpose**: Test interactions between components and AWS services

**Approach**: Use LocalStack or AWS SAM Local for local AWS service emulation

**Integration Test Examples**:

*End-to-End Chat Flow*:
```typescript
describe('Chat Integration', () => {
  it('should complete full chat flow from API to DynamoDB', async () => {
    // Create user and get auth token
    const authToken = await createTestUser();
    
    // Send chat message via API Gateway
    const response = await apiClient.post('/chat/sessions/new-session/messages', {
      message: 'What is Python?'
    }, {
      headers: { Authorization: `Bearer ${authToken}` }
    });
    
    expect(response.status).toBe(200);
    expect(response.data.response).toBeTruthy();
    
    // Verify message stored in DynamoDB
    const session = await dynamoDB.get({
      TableName: 'ChatSessions',
      Key: { userId: testUserId, sessionId: 'new-session' }
    }).promise();
    
    expect(session.Item.messages).toHaveLength(2); // User + AI
    expect(session.Item.messages[0].content).toBe('What is Python?');
  });
});
```

*Document Upload and Summarization*:
```typescript
describe('Document Processing Integration', () => {
  it('should upload, store, and summarize document', async () => {
    const authToken = await createTestUser();
    const testFile = createTestPDF('Test content for summarization');
    
    // Upload document
    const uploadResponse = await apiClient.post('/documents/upload', testFile, {
      headers: { 
        Authorization: `Bearer ${authToken}`,
        'Content-Type': 'application/pdf'
      }
    });
    
    expect(uploadResponse.status).toBe(200);
    const documentId = uploadResponse.data.documentId;
    
    // Verify file in S3
    const s3Object = await s3.headObject({
      Bucket: 'ai-mentor-documents-test',
      Key: `${testUserId}/documents/${documentId}.pdf`
    }).promise();
    expect(s3Object).toBeDefined();
    
    // Request summarization
    const summaryResponse = await apiClient.post(
      `/documents/${documentId}/summarize`,
      { detailLevel: 'brief' },
      { headers: { Authorization: `Bearer ${authToken}` } }
    );
    
    expect(summaryResponse.status).toBe(200);
    expect(summaryResponse.data.summary).toBeTruthy();
    
    // Verify summary in DynamoDB
    const doc = await dynamoDB.get({
      TableName: 'DocumentSummaries',
      Key: { userId: testUserId, documentId }
    }).promise();
    
    expect(doc.Item.summary).toBeDefined();
  });
});
```

### End-to-End Testing

**Purpose**: Validate complete user workflows in production-like environment

**Tools**: Playwright or Cypress for frontend E2E tests

**E2E Test Scenarios**:

1. **User Registration and First Chat**:
   - Register new account
   - Verify email (if implemented)
   - Log in
   - Navigate to chat
   - Send first message
   - Verify AI response appears

2. **Study Plan Creation and Progress Tracking**:
   - Log in
   - Navigate to study planner
   - Fill out plan request form
   - Submit and wait for generation
   - Verify plan displays with milestones
   - Mark milestone as complete
   - Verify progress updates

3. **Mock Interview Flow**:
   - Log in
   - Start coding interview
   - Answer questions
   - Submit answers
   - Complete interview
   - View performance report

### Performance Testing

**Tools**: Artillery or k6 for load testing

**Test Scenarios**:

1. **Baseline Load**: 100 concurrent users, 10 minutes
2. **Peak Load**: 1000 concurrent users, 5 minutes
3. **Stress Test**: Gradually increase to 2000 users
4. **Spike Test**: Sudden jump from 100 to 1000 users

**Metrics to Track**:
- Response time (p50, p95, p99)
- Error rate
- Throughput (requests per second)
- Lambda concurrent executions
- DynamoDB throttling events
- Bedrock API latency

**Performance Test Example**:
```yaml
# artillery-config.yml
config:
  target: 'https://api.ai-mentor.com'
  phases:
    - duration: 300
      arrivalRate: 10
      name: "Warm up"
    - duration: 600
      arrivalRate: 100
      name: "Sustained load"
  processor: "./auth-processor.js"

scenarios:
  - name: "Chat interaction"
    flow:
      - function: "authenticate"
      - post:
          url: "/chat/sessions"
          json:
            message: "What is Python?"
          headers:
            Authorization: "Bearer {{ token }}"
      - think: 2
      - post:
          url: "/chat/sessions/{{ sessionId }}/messages"
          json:
            message: "Tell me more"
```

### Test Coverage Goals

**Unit Test Coverage**: 80% code coverage minimum
**Property Test Coverage**: All 75 correctness properties implemented
**Integration Test Coverage**: All major workflows (auth, chat, code analysis, study plans, interviews, documents)
**E2E Test Coverage**: Top 5 user journeys

### Continuous Integration

**CI Pipeline** (GitHub Actions):
```yaml
name: Test Suite

on: [push, pull_request]

jobs:
  unit-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm run test:unit
      - run: npm run test:coverage
  
  property-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm run test:property
  
  integration-tests:
    runs-on: ubuntu-latest
    services:
      localstack:
        image: localstack/localstack
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm run test:integration
```

### Test Data Management

**Test User Accounts**: Create dedicated test users in Cognito for integration tests
**Test Data Cleanup**: Implement cleanup scripts to remove test data after test runs
**Mocking Strategy**: Mock external AWS services in unit tests, use LocalStack for integration tests
**Seed Data**: Maintain seed data sets for consistent testing

### Security Testing

**OWASP Top 10 Validation**:
- SQL Injection: Test with malicious SQL in all text inputs
- XSS: Test with script tags in user inputs
- Authentication: Test with expired/invalid tokens
- Authorization: Test accessing other users' resources
- Sensitive Data Exposure: Verify error messages don't leak internal details

**Penetration Testing**: Conduct quarterly penetration tests on production environment

### Monitoring in Production

**Synthetic Monitoring**: Run automated tests against production every 5 minutes
**Real User Monitoring**: Track actual user experience metrics
**Error Tracking**: Use CloudWatch Insights to track error patterns
**Performance Monitoring**: Track Lambda execution times, Bedrock latency, DynamoDB performance

