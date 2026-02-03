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