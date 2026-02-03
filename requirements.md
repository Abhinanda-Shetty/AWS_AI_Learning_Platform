# Requirements Document

## Introduction

A single web-based AI platform that provides two distinct operational modes: Learning Mode (default) for personalized AI-driven learning experiences, and Developer Mode for GitHub codebase exploration. The platform uses controlled AI reasoning with MCP-style tools to access verified external data sources while maintaining strict separation between the two modes.

## Glossary

- **Learning_Mode**: Default operational state providing personalized learning experiences
- **Developer_Mode**: Optional mode for GitHub repository exploration, enabled only for developer users
- **Mode_Toggle**: User interface control that switches between Learning and Developer modes
- **Learning_Roadmap**: Personalized module sequence generated from topic dependencies and skill assessment
- **Module**: Individual learning unit with documentation and optional video content
- **Topic_Dependency_Graph**: Predefined structure defining prerequisite relationships between topics
- **Skill_Assessment**: User evaluation system using strong/medium/weak ratings
- **Alternative_Videos**: Three replacement video recommendations when user marks content as "Not Understood"
- **MCP_Tools**: Model Context Protocol-style interfaces for accessing external data sources
- **GitHub_API**: External service for repository structure and content access
- **YouTube_Data_API**: External service for video metadata retrieval
- **Trusted_Documentation**: Whitelisted sources for learning content
- **Entry_Points**: Key files in codebases that serve as starting points for understanding
- **Evidence_Based_Explanations**: Code explanations grounded strictly in actual repository content

## Requirements

### Requirement 1: Platform Mode Management

**User Story:** As a user, I want to control whether I'm in Learning Mode or Developer Mode, so that I can access the appropriate functionality for my current needs.

#### Acceptance Criteria

1. THE Platform SHALL default to Learning_Mode when a user first accesses the system
2. WHEN a user activates the Mode_Toggle, THE Platform SHALL switch between Learning_Mode and Developer_Mode
3. WHEN in Learning_Mode, THE Platform SHALL hide all Developer_Mode functionality
4. WHEN in Developer_Mode, THE Platform SHALL hide all Learning_Mode functionality
5. WHERE a user identifies as a developer, THE Platform SHALL enable access to Developer_Mode

### Requirement 2: Learning Mode Topic Selection

**User Story:** As a learner, I want to select topics and mark concepts I don't understand, so that I can receive personalized learning guidance.

#### Acceptance Criteria

1. WHEN in Learning_Mode, THE Platform SHALL display available topics for selection
2. WHEN a user selects topics, THE Platform SHALL allow explicit marking of concepts not understood
3. WHEN concepts are marked as not understood, THE Platform SHALL record these for roadmap generation
4. THE Platform SHALL maintain a Topic_Dependency_Graph defining prerequisite relationships
5. THE Platform SHALL conduct a Skill_Assessment using strong/medium/weak ratings

### Requirement 3: Personalized Learning Roadmap Generation

**User Story:** As a learner, I want a personalized learning roadmap based on my knowledge gaps, so that I can follow a structured learning path.

#### Acceptance Criteria

1. WHEN skill assessment is complete, THE Platform SHALL generate a Learning_Roadmap using the Topic_Dependency_Graph
2. THE Platform SHALL organize the roadmap into modules with levels 1-3
3. THE Platform SHALL order modules based on topic dependencies and skill assessment results
4. WHEN user feedback is received, THE Platform SHALL dynamically reorder modules
5. THE Platform SHALL track completion status, retries, and time spent for each module

### Requirement 4: Documentation-First Learning Content

**User Story:** As a learner, I want access to trusted documentation sources, so that I can learn from reliable information.

#### Acceptance Criteria

1. THE Platform SHALL use only Trusted_Documentation sources for learning content
2. WHEN creating modules, THE Platform SHALL prioritize documentation over other content types
3. THE Platform SHALL maintain a whitelist of approved documentation sources
4. THE Platform SHALL provide each module with documentation-first content structure
5. WHERE documentation is insufficient, THE Platform SHALL supplement with video content

### Requirement 5: Video Content Integration

**User Story:** As a learner, I want optional video explanations for topics, so that I can choose my preferred learning format.

#### Acceptance Criteria

1. THE Platform SHALL provide a video toggle for each module
2. WHEN video toggle is enabled, THE Platform SHALL fetch videos using YouTube_Data_API
3. THE Platform SHALL rank videos based on views, likes, channel subscribers, and language relevance
4. THE Platform SHALL generate video metadata without AI watching video content
5. THE Platform SHALL display video recommendations with metadata-based rankings

### Requirement 6: Alternative Video Recommendations

**User Story:** As a learner, I want alternative video options when I don't understand content, so that I can find explanations that work for me.

#### Acceptance Criteria

1. WHEN a user marks content as "Not Understood", THE Platform SHALL recommend exactly three Alternative_Videos
2. THE Platform SHALL categorize alternatives as beginner-focused, clear/structured, and advanced
3. THE Platform SHALL generate two-sentence summaries for each alternative using title, description, and metadata
4. WHEN a user selects an alternative video, THE Platform SHALL add it to the module
5. WHEN alternative content is selected, THE Platform SHALL continue learning without resetting progress

### Requirement 7: Learning Progress Tracking

**User Story:** As a learner, I want my progress tracked and learning adapted based on my performance, so that the system improves over time.

#### Acceptance Criteria

1. THE Platform SHALL track completion status for each module
2. THE Platform SHALL record retry attempts and time spent per module
3. WHEN user provides feedback, THE Platform SHALL use it for dynamic module reordering
4. THE Platform SHALL maintain learning progress without reset when alternative content is selected
5. THE Platform SHALL adapt future recommendations based on historical performance

### Requirement 8: Developer Mode GitHub Integration

**User Story:** As a developer, I want to explore GitHub repositories through the platform, so that I can understand codebases efficiently.

#### Acceptance Criteria

1. WHERE Developer_Mode is enabled, THE Platform SHALL accept public GitHub repository URLs
2. WHEN a repository URL is provided, THE Platform SHALL fetch structure using GitHub_API
3. THE Platform SHALL visualize folder and file structure of the repository
4. THE Platform SHALL highlight Entry_Points, core logic, configuration, and test files
5. THE Platform SHALL provide Evidence_Based_Explanations grounded strictly in actual code

### Requirement 9: Code Analysis and Q&A

**User Story:** As a developer, I want accurate explanations about code, so that I can understand repositories without misinformation.

#### Acceptance Criteria

1. THE Platform SHALL provide concise explanations based on actual repository content
2. WHEN evidence is missing from the codebase, THE Platform SHALL clearly state "Not found"
3. THE Platform SHALL answer questions using only information present in the repository
4. THE Platform SHALL ground all explanations in actual code rather than assumptions
5. THE Platform SHALL separate Developer_Mode functionality from Learning_Mode logic

### Requirement 10: Controlled AI Usage

**User Story:** As a system administrator, I want AI usage limited to reasoning tasks, so that the platform maintains accuracy and prevents hallucination.

#### Acceptance Criteria

1. THE Platform SHALL limit AI to reasoning tasks: topic mapping, summarization, adaptive reordering, and explanation simplification
2. THE Platform SHALL use MCP_Tools for all external data access
3. THE Platform SHALL access only verified external sources: GitHub_API, YouTube_Data_API, Trusted_Documentation, and user progress
4. THE Platform SHALL prevent AI from generating unverified content or assumptions
5. THE Platform SHALL maintain strict separation between AI reasoning and data retrieval

### Requirement 11: REST API Architecture

**User Story:** As a developer integrating with the platform, I want clean REST APIs, so that I can build applications on top of the platform.

#### Acceptance Criteria

1. THE Platform SHALL expose clean REST APIs for all functionality
2. THE Platform SHALL provide endpoints for Learning_Mode operations
3. THE Platform SHALL provide endpoints for Developer_Mode operations
4. THE Platform SHALL implement proper HTTP status codes and error handling
5. THE Platform SHALL document all API endpoints with request/response schemas

### Requirement 12: Frontend Implementation

**User Story:** As a user, I want a minimal, developer-friendly interface, so that I can efficiently use the platform features.

#### Acceptance Criteria

1. THE Platform SHALL use React for the user interface
2. THE Platform SHALL implement a minimal, developer-first design
3. THE Platform SHALL provide the Mode_Toggle prominently in the interface
4. THE Platform SHALL display Learning_Mode and Developer_Mode interfaces appropriately
5. THE Platform SHALL ensure responsive design for different screen sizes

### Requirement 13: Backend Infrastructure

**User Story:** As a system administrator, I want reliable backend services, so that the platform operates efficiently at scale.

#### Acceptance Criteria

1. THE Platform SHALL use FastAPI for backend logic implementation
2. THE Platform SHALL deploy on AWS services suitable for hackathon MVPs
3. THE Platform SHALL use EC2, Lambda, API Gateway, DynamoDB, S3, CloudWatch, Secrets Manager
4. WHERE advanced AI is needed, THE Platform SHALL optionally use AWS Bedrock
5. THE Platform SHALL implement proper error handling and logging

### Requirement 14: Automated Testing

**User Story:** As a developer, I want comprehensive test coverage, so that the platform maintains reliability.

#### Acceptance Criteria

1. THE Platform SHALL include backend test cases for API validation
2. THE Platform SHALL test learning flow logic and progress tracking
3. THE Platform SHALL test "Not Understood" handling and Alternative_Videos selection
4. THE Platform SHALL test video recommendation selection algorithms
5. THE Platform SHALL test Developer_Mode GitHub parsing functionality

### Requirement 15: Feature Exclusions

**User Story:** As a system architect, I want to avoid unnecessary complexity, so that the platform remains focused and maintainable.

#### Acceptance Criteria

1. THE Platform SHALL NOT include code generation capabilities
2. THE Platform SHALL NOT include code refactoring features
3. THE Platform SHALL NOT use embeddings or vector databases
4. THE Platform SHALL NOT implement unnecessary ML complexity beyond specified AI reasoning
5. THE Platform SHALL focus on clarity, trust, and usability over advanced features