# 🏗️ Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER BROWSER                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Next.js Application (localhost:3000)                    │   │
│  ├──────────────────────────────────────────────────────────┤   │
│  │                                                          │   │
│  │  ┌────────────────────────────────────────────────────┐ │   │
│  │  │         Dashboard (Mode Selector)                  │ │   │
│  │  └────────────────────────────────────────────────────┘ │   │
│  │                        │                               │   │
│  │    ┌───────┬──────────┼──────────┬────────┐          │   │
│  │    ▼       ▼          ▼          ▼        ▼          │   │
│  │  [Chat] [Web] [Data] [Business] ...      │          │   │
│  │    │       │        │         │         │          │   │
│  │    └───────┴────────┴─────────┴─────────┘          │   │
│  │                    │                               │   │
│  │              useChat Hook                         │   │
│  │          useDataAnalysis Hook                     │   │
│  │                    │                               │   │
│  │            HTTP/JSON (fetch)                      │   │
│  └──────────────────┬─────────────────────────────────┘   │
│                     │                                     │
└─────────────────────┼─────────────────────────────────────┘
                      │
                      │ CORS Enabled
                      │ Port 3000 → 8000
                      │
┌─────────────────────▼─────────────────────────────────────────┐
│              FastAPI Server (localhost:8000)                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                    Main Router                           │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │                                                          │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │  │
│  │  │ Chat Routes  │  │ Data Routes  │  │ Biz Routes   │  │  │
│  │  ├──────────────┤  ├──────────────┤  ├──────────────┤  │  │
│  │  │/api/chat    │  │/api/data     │  │/api/business │  │  │
│  │  │/api/website │  │/api/data/*   │  │ (FAQ/Sales)  │  │  │
│  │  │             │  │/api/upload   │  │ (Support)    │  │  │
│  │  │             │  │/api/analyze  │  │              │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │  │
│  │         │                   │                  │        │  │
│  │         └───────────────────┴──────────────────┘        │  │
│  │                    │                                    │  │
│  │            Response Models                             │  │
│  │            (Pydantic)                                  │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │           Processing & Analysis Layer                    │  │
│  ├──────────────────────────────────────────────────────────┤  │
│  │                                                          │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │  │
│  │  │ Chat Logic   │  │ Pandas Data  │  │ Business     │  │  │
│  │  │ Processing   │  │ Analysis     │  │ Routing      │  │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘  │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

## Data Flow

### Chat Message Flow
```
User Types Message
        │
        ▼
[Input Handler]
        │
        ▼
React State Update
        │
        ▼
useChat Hook (Custom)
        │
        ▼
fetch() to /api/{mode}
        │
        ▼
FastAPI Handler
        │
        ▼
Process & Generate Response
        │
        ▼
JSON Response
        │
        ▼
Update Message State
        │
        ▼
[MessageBubble] Renders
        │
        ▼
User Sees Response
```

### File Upload & Analysis Flow
```
User Selects File
        │
        ▼
[File Input]
        │
        ▼
useDataAnalysis Hook
        │
        ▼
FormData.append()
        │
        ▼
fetch() POST /api/data/upload
        │
        ▼
FastAPI uploadFile()
        │
        ▼
Pandas Read CSV/Excel
        │
        ▼
Store File Metadata
        │
        ▼
Return file_id
        │
        ▼
Store in Frontend State
        │
        ▼
Ready for Analysis Queries
```

## Component Hierarchy

```
Dashboard (page.tsx)
  ├─ Sidebar Navigation
  │   ├─ Mode Buttons
  │   └─ Status Indicator
  │
  └─ Main Content Area
      │
      ├─ ChatAssistant
      │   ├─ Header
      │   ├─ Messages Container
      │   │   └─ MessageBubble (multiple)
      │   └─ Input Footer
      │
      ├─ WebsiteChatbot
      │   ├─ Header (Blue theme)
      │   ├─ Messages Container
      │   │   └─ MessageBubble (multiple)
      │   └─ Input Footer
      │
      ├─ DataAssistant
      │   ├─ Header (Purple theme)
      │   ├─ Messages Container
      │   │   └─ MessageBubble (multiple)
      │   ├─ File Upload Section
      │   └─ Input Footer
      │
      └─ BusinessAssistant
          ├─ Header (Dynamic theme)
          ├─ Mode Selector (FAQ/Sales/Support)
          ├─ Messages Container
          │   └─ MessageBubble (multiple)
          └─ Input Footer
```

## API Response Format

### Success Response
```json
{
  "success": true,
  "message": "Operation successful",
  "data": {
    "response": "AI generated response",
    // Additional data...
  }
}
```

### Error Response
```json
{
  "success": false,
  "message": "Operation failed",
  "error": "Detailed error message"
}
```

## State Management

### Frontend State (React Hooks)
```
Dashboard
  ├─ activeMode: AssistantMode
  ├─ collapsed: boolean
  │
  └─ useChat()
      ├─ messages: Message[]
      ├─ loading: boolean
      ├─ error: string | null
      ├─ sendMessage: (text, mode) => Promise<void>
      └─ clearMessages: () => void
```

### Backend State (In-Memory)
```
main.py
  ├─ uploaded_files: Dict
  │   └─ file_id: {
  │       ├─ filename
  │       ├─ rows
  │       ├─ columns
  │       └─ data
  │     }
  │
  └─ chat_history: Dict
      └─ session_id: Message[]
```

## Deployment Architecture

### Development
```
Local Machine
  ├─ npm run dev (localhost:3000)
  └─ python main.py (localhost:8000)
```

### Production
```
Cloud Server (Docker)
  ├─ Next.js App (Port 3000)
  │   └─ Static Optimization
  │
  ├─ FastAPI Server (Port 8000)
  │   ├─ Uvicorn Workers
  │   └─ File Storage
  │
  └─ Database (PostgreSQL)
      └─ User Sessions
```

## Security Considerations

✅ CORS enabled for specific origins  
✅ Input validation with Pydantic  
✅ File type validation  
✅ Error handling without exposing internals  
✅ No sensitive data in frontend  

## Performance Optimizations

✅ Lazy component loading  
✅ Message pagination (future)  
✅ Async file processing  
✅ Request debouncing  
✅ CSS minimization with Tailwind  

## Scalability Path

1. **Database Integration** - Replace in-memory storage
2. **Authentication** - Add user sessions
3. **Caching** - Redis for frequently accessed data
4. **Message Queue** - Celery for async tasks
5. **Microservices** - Separate analysis service
6. **Load Balancing** - Nginx/HAProxy
