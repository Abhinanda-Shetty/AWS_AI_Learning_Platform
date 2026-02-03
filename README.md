# Design Document - MVP Focus

## Architecture Overview

The AI Learning Platform uses a simple monolithic architecture optimized for MVP development and demo stability. The system prioritizes rapid development and clear functionality over scalability.

### High-Level Architecture (MVP)

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React SPA     │    │   FastAPI Server │    │   Simple Storage│
│                 │    │                  │    │                 │
│ ┌─────────────┐ │    │ ┌──────────────┐ │    │ ┌─────────────┐ │
│ │ Mode Toggle │ │    │ │ Single API   │ │    │ │ JSON Files  │ │
│ └─────────────┘ │    │ └──────────────┘ │    │ └─────────────┘ │
│ ┌─────────────┐ │    │ ┌──────────────┐ │    │ ┌─────────────┐ │
│ │Learning UI  │ │◄──►│ │ MCP Tools    │ │◄──►│ │ In-Memory   │ │
│ └─────────────┘ │    │ └──────────────┘ │    │ │ Cache       │ │
│ ┌─────────────┐ │    │ ┌──────────────┐ │    │ └─────────────┘ │
│ │Developer UI │ │    │ │ AI Reasoning │ │    │                 │
│ └─────────────┘ │    │ └──────────────┘ │    │                 │
└─────────────────┘    └──────────────────┘    └─────────────────┘
```

## System Components (MVP)

### 1. Frontend Architecture (React SPA)

#### Simple Component Structure
```
src/
├── components/
│   ├── ModeToggle.tsx
│   ├── LearningMode.tsx
│   ├── DeveloperMode.tsx
│   └── common/
│       ├── VideoPlayer.tsx
│       └── LoadingSpinner.tsx
├── services/
│   └── api.ts
├── types/
│   └── index.ts
└── App.tsx
```

#### State Management (MVP)
- React useState for local state
- Simple context for mode switching
- No complex state management libraries

### 2. Backend Architecture (Single FastAPI App)

#### Simplified Structure
```
app/
├── main.py                 # Single entry point
├── models.py              # All data models
├── services/
│   ├── learning.py        # Learning mode logic
│   ├── developer.py       # Developer mode logic
│   └── mcp_tools.py       # External API calls
├── storage/
│   ├── json_store.py      # File-based storage
│   └── memory_cache.py    # Simple in-memory cache
└── tests/
    ├── test_learning.py
    └── test_developer.py
```

### 3. Storage Strategy (MVP)

#### File-Based Storage
```python
# Simple JSON file storage for MVP
class JSONStorage:
    def save_user_progress(self, user_id: str, data: dict):
        with open(f"data/users/{user_id}.json", "w") as f:
            json.dump(data, f)
    
    def load_user_progress(self, user_id: str) -> dict:
        try:
            with open(f"data/users/{user_id}.json", "r") as f:
                return json.load(f)
        except FileNotFoundError:
            return {}
```

#### In-Memory Cache
```python
# Simple cache for external API responses
class MemoryCache:
    def __init__(self):
        self.cache = {}
        self.ttl = {}
    
    def get(self, key: str):
        if key in self.cache and time.time() < self.ttl[key]:
            return self.cache[key]
        return None
    
    def set(self, key: str, value, ttl_seconds: int = 300):
        self.cache[key] = value
        self.ttl[key] = time.time() + ttl_seconds
```

## Data Models (Simplified for MVP)

### Core Models

```python
from pydantic import BaseModel
from typing import List, Dict, Optional, Literal
from datetime import datetime

# Learning Mode Models
class Topic(BaseModel):
    id: str
    name: str
    description: str
    dependencies: List[str] = []
    level: int  # 1-3

class UserProgress(BaseModel):
    user_id: str
    completed_modules: List[str] = []
    current_module: Optional[str] = None
    skill_assessments: Dict[str, str] = {}  # topic_id -> "strong|medium|weak"
    time_spent: Dict[str, int] = {}  # module_id -> seconds

class LearningModule(BaseModel):
    id: str
    topic_id: str
    level: int
    title: str
    documentation_url: str
    video_url: Optional[str] = None
    alternative_videos: List[Dict] = []

class VideoRecommendation(BaseModel):
    video_id: str
    title: str
    description: str
    channel: str
    views: int
    category: Literal["beginner", "structured", "advanced"]
    ai_summary: str

# Developer Mode Models
class Repository(BaseModel):
    url: str
    name: str
    owner: str
    files: List[str] = []
    folders: List[str] = []
    entry_points: List[str] = []
    
class CodeExplanation(BaseModel):
    file_path: str
    question: str
    answer: str
    evidence_found: bool
    code_snippets: List[str] = []
```

## API Specifications (MVP)

### Single FastAPI Application

#### Learning Mode Endpoints

```python
# Topic selection and assessment
@app.post("/api/learning/start")
async def start_learning(request: {
    "user_id": str,
    "selected_topics": List[str],
    "skill_levels": Dict[str, str]  # topic_id -> "strong|medium|weak"
})

# Get personalized roadmap
@app.get("/api/learning/roadmap/{user_id}")
async def get_roadmap(user_id: str) -> List[LearningModule]

# Mark content as not understood
@app.post("/api/learning/not-understood")
async def mark_not_understood(request: {
    "user_id": str,
    "module_id": str
}) -> List[VideoRecommendation]  # Returns 3 alternatives

# Update progress
@app.post("/api/learning/progress")
async def update_progress(request: {
    "user_id": str,
    "module_id": str,
    "completed": bool,
    "time_spent": int
})
```

#### Developer Mode Endpoints

```python
# Analyze repository
@app.post("/api/developer/analyze")
async def analyze_repository(request: {
    "repository_url": str
}) -> Repository

# Ask question about code
@app.post("/api/developer/explain")
async def explain_code(request: {
    "repository_url": str,
    "file_path": Optional[str],
    "question": str
}) -> CodeExplanation
```

## MCP Tools (Simplified)

### External API Integration

```python
class SimpleMCPTools:
    def __init__(self):
        self.cache = MemoryCache()
        
    async def search_youtube_videos(self, query: str, count: int = 10):
        """Search YouTube videos using Data API"""
        cache_key = f"youtube:{query}:{count}"
        cached = self.cache.get(cache_key)
        if cached:
            return cached
            
        # YouTube Data API call
        results = await self._call_youtube_api(query, count)
        self.cache.set(cache_key, results, 3600)  # 1 hour cache
        return results
    
    async def get_github_repo_structure(self, repo_url: str):
        """Fetch repository structure from GitHub API"""
        cache_key = f"github:{repo_url}"
        cached = self.cache.get(cache_key)
        if cached:
            return cached
            
        # GitHub API call
        structure = await self._call_github_api(repo_url)
        self.cache.set(cache_key, structure, 1800)  # 30 min cache
        return structure
    
    async def get_documentation(self, topic: str):
        """Fetch from whitelisted documentation sources"""
        # Simple hardcoded trusted sources for MVP
        TRUSTED_SOURCES = {
            "react": "https://reactjs.org/docs/",
            "python": "https://docs.python.org/3/",
            "javascript": "https://developer.mozilla.org/en-US/docs/Web/JavaScript"
        }
        return TRUSTED_SOURCES.get(topic.lower())
```

## AI Reasoning (Minimal MVP Implementation)

### Simple AI Services

```python
class SimpleAIReasoning:
    def generate_learning_path(self, topics: List[str], skills: Dict[str, str]) -> List[str]:
        """Generate simple learning path based on dependencies"""
        # Hardcoded dependency graph for MVP
        DEPENDENCIES = {
            "html": [],
            "css": ["html"],
            "javascript": ["html", "css"],
            "react": ["javascript"],
            "python": [],
            "fastapi": ["python"]
        }
        
        # Simple topological sort
        ordered_topics = []
        remaining = set(topics)
        
        while remaining:
            for topic in list(remaining):
                deps = DEPENDENCIES.get(topic, [])
                if all(dep in ordered_topics or dep not in topics for dep in deps):
                    ordered_topics.append(topic)
                    remaining.remove(topic)
                    break
        
        return ordered_topics
    
    def summarize_video(self, title: str, description: str, category: str) -> str:
        """Generate simple summary from video metadata"""
        # Simple template-based summarization for MVP
        templates = {
            "beginner": f"This video covers {title} with basic explanations. Suitable for newcomers to the topic.",
            "structured": f"This video provides {title} in a well-organized format. Good for systematic learning.",
            "advanced": f"This video explores {title} in depth. Recommended for experienced learners."
        }
        return templates.get(category, f"This video covers {title}.")
    
    def explain_code(self, code: str, question: str) -> str:
        """Generate simple code explanation"""
        # Basic pattern matching for MVP
        if "function" in code.lower():
            return f"This code defines a function. {question}"
        elif "class" in code.lower():
            return f"This code defines a class. {question}"
        else:
            return f"This code snippet relates to: {question}"
```

## MVP Infrastructure

### Local Development Setup
```bash
# Backend
cd backend
pip install fastapi uvicorn python-multipart
uvicorn main:app --reload

# Frontend  
cd frontend
npm create react-app . --template typescript
npm start
```

### Simple Deployment (MVP)
```bash
# Single server deployment
# Backend: FastAPI on port 8000
# Frontend: React build served by FastAPI static files
# Storage: Local JSON files
# Cache: In-memory Python dict
```

### Environment Configuration
```python
# config.py
import os

class Settings:
    YOUTUBE_API_KEY = os.getenv("YOUTUBE_API_KEY")
    GITHUB_TOKEN = os.getenv("GITHUB_TOKEN")  # Optional for higher rate limits
    DATA_DIR = "data"
    CACHE_TTL = 300  # 5 minutes
    
settings = Settings()
```

## Testing Strategy (MVP)

### Essential Tests Only
```python
# test_learning.py
def test_topic_selection():
    """Test basic topic selection"""
    
def test_roadmap_generation():
    """Test simple roadmap creation"""
    
def test_not_understood_handling():
    """Test alternative video recommendations"""

# test_developer.py  
def test_github_repo_parsing():
    """Test repository structure fetching"""
    
def test_code_explanation():
    """Test basic code Q&A"""

# test_mcp_tools.py
def test_youtube_search():
    """Test YouTube API integration"""
    
def test_github_api():
    """Test GitHub API integration"""
```

## Correctness Properties (Simplified)

### Core Properties for MVP

#### Property 1: Mode Separation
**Validates: Requirements 1.3, 1.4**
```python
def test_mode_separation():
    """Learning and Developer modes must not share state"""
    assert learning_state != developer_state
```

#### Property 2: Alternative Video Count
**Validates: Requirements 6.1, 6.2**
```python
def test_alternative_videos():
    """Must return exactly 3 alternative videos"""
    alternatives = get_alternatives("topic")
    assert len(alternatives) == 3
    assert set(alt.category for alt in alternatives) == {"beginner", "structured", "advanced"}
```

#### Property 3: Evidence-Based Responses
**Validates: Requirements 9.2, 9.4**
```python
def test_evidence_based_explanations():
    """Code explanations must be grounded in actual code"""
    explanation = explain_code("nonexistent_file.py", "What does this do?")
    assert "Not found" in explanation.answer
```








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
