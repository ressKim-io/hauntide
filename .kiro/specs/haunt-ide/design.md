# HauntIDE Design Document

## Overview

HauntIDE is a Halloween-themed web-based code editor that gamifies the debugging experience by visualizing errors as interactive ghost characters. The system consists of a React-based frontend hosted on AWS S3/CloudFront and a serverless backend using AWS Lambda, API Gateway, DynamoDB, and S3.

**Technology Stack**:
- **Frontend**: React 19, TypeScript, Vite, Monaco Editor, Zustand, Framer Motion, Tailwind CSS 4
- **Backend**: Node.js 22 Lambda functions, API Gateway, DynamoDB, S3
- **Infrastructure**: AWS SAM, CloudFront CDN
- **Authentication**: GitHub OAuth (future phase)

---

## Architecture

### System Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                      CloudFront (CDN)                        │
│                  hauntide.dev / *.hauntide.dev               │
└────────────┬──────────────────────────────┬─────────────────┘
             │                               │
             │ (Static Files)                │ (API Requests)
             ▼                               ▼
┌─────────────────┐          ┌──────────────────────┐
│   S3 Bucket     │          │   API Gateway        │
│  (Static Host)  │          │  /api/v1/*           │
│  - index.html   │          └──────────┬───────────┘
│  - bundle.js    │                     │
│  - assets/      │                     │ invoke
└─────────────────┘                     ▼
                         ┌──────────────────────────────┐
                         │  Lambda Functions (Node 22)  │
                         ├──────────────────────────────┤
                         │  POST /share  → shareCode    │
                         │  GET /share/:id → loadCode   │
                         │  GET /gallery → listCodes    │
                         └────────┬─────────────────────┘
                                  │
                 ┌──────────────────┴─────────────────┐
                 ▼                                     ▼
┌────────────────────┐              ┌─────────────────────┐
│  S3 Bucket         │              │   DynamoDB Table    │
│  (Code Storage)    │              │   hauntide-shares   │
│  /codes/{id}.json  │              │   - PK: shareId     │
└────────────────────┘              │   - SK: timestamp   │
                                    │   - metadata        │
                                    └─────────────────────┘
```

### Frontend Architecture

```
React 19 (Vite)
├── Monaco Editor (Core editor engine)
├── Zustand (Global state management)
│   ├── editorStore (code, language, errors)
│   ├── scoreStore (score, level, statistics)
│   └── ghostStore (active ghosts list)
├── Framer Motion (Animations)
├── Three.js (3D background effects - optional)
└── Tailwind CSS 4 (Styling)
```


## Components and Interfaces

### Frontend Component Structure

```
src/
├── App.tsx                      # Root component, routing
├── components/
│   ├── Editor/
│   │   ├── MonacoEditor.tsx     # Monaco wrapper
│   │   ├── ErrorHighlight.tsx   # Error line display
│   │   ├── LanguageSelector.tsx # Language dropdown
│   │   └── SaveIndicator.tsx    # Auto-save status
│   ├── Ghosts/
│   │   ├── GhostContainer.tsx   # Ghost rendering manager
│   │   ├── Ghost.tsx            # Individual ghost component
│   │   ├── ZombieGhost.tsx      # Type-specific SVG
│   │   ├── VampireGhost.tsx
│   │   ├── PhantomGhost.tsx
│   │   └── SpiderGhost.tsx
│   ├── Score/
│   │   ├── ScoreBoard.tsx       # Top-right scoreboard
│   │   ├── LevelUpModal.tsx     # Level-up celebration
│   │   └── StatisticsModal.tsx  # Statistics modal
│   ├── Share/
│   │   ├── ShareButton.tsx
│   │   ├── ShareModal.tsx       # URL copy modal
│   │   └── SharedCodeView.tsx   # Read-only view
│   ├── Gallery/
│   │   ├── GalleryGrid.tsx      # Card grid
│   │   ├── CodeCard.tsx         # Individual card
│   │   └── GalleryFilters.tsx   # Sort/filter controls
│   ├── Layout/
│   │   ├── Header.tsx           # Top navigation
│   │   ├── Sidebar.tsx          # Statistics/settings
│   │   └── Footer.tsx
│   └── Common/
│       ├── Button.tsx
│       ├── Modal.tsx
│       ├── Toast.tsx
│       └── LoadingSpinner.tsx
├── hooks/
│   ├── useEditor.ts             # Editor state management
│   ├── useErrorDetection.ts     # Error detection logic
│   ├── useGhostSpawner.ts       # Ghost spawning timing
│   ├── useScore.ts              # Score calculation
│   ├── useSoundEffects.ts       # Sound playback
│   └── useCodeShare.ts          # Share API calls
├── services/
│   ├── api.ts                   # API client
│   ├── storage.ts               # localStorage management
│   ├── errorAnalyzer.ts         # Error type analysis
│   └── scoreCalculator.ts       # Score logic
├── stores/
│   ├── editorStore.ts           # Zustand: code/language/errors
│   ├── scoreStore.ts            # Zustand: score/statistics
│   └── ghostStore.ts            # Zustand: active ghosts
├── types/
│   ├── editor.ts
│   ├── ghost.ts
│   ├── score.ts
│   └── api.ts
└── utils/
    ├── ghostAnimations.ts       # Framer Motion variants
    ├── soundManager.ts          # Audio playback manager
    └── constants.ts             # Constants (colors, scores, etc.)
```

### Key Interfaces

```typescript
// types/editor.ts
export interface EditorState {
  code: string;
  language: ProgrammingLanguage;
  errors: ErrorMarker[];
  monacoInstance: monaco.editor.IStandaloneCodeEditor | null;
}

export type ProgrammingLanguage = 'javascript' | 'typescript' | 'python' | 'html' | 'css';

export interface ErrorMarker {
  id: string;
  line: number;
  column: number;
  message: string;
  severity: 'error' | 'warning';
  code: string;
}

// types/ghost.ts
export type GhostType = 'zombie' | 'vampire' | 'phantom' | 'spider' | 'ghost';

export interface Ghost {
  id: string;
  type: GhostType;
  message: string;
  line: number;
  position: Position;
  spawnedAt: number;
}

export interface Position {
  x: number;
  y: number;
}

// types/score.ts
export interface ScoreState {
  totalScore: number;
  level: Level;
  statistics: Statistics;
}

export interface Level {
  rank: number;
  title: string;
}

export interface Statistics {
  totalGhosts: Record<GhostType, number>;
  codingTime: number; // seconds
  cleanStreakMax: number; // seconds
  todayScore: number;
  weekScore: number;
}

// types/api.ts
export interface ShareCodeRequest {
  code: string;
  language: string;
  spookyScore: number;
  ghostsDefeated: Record<GhostType, number>;
  metadata: {
    title?: string;
    codingTime: number;
  };
}

export interface ShareCodeResponse {
  success: boolean;
  shareId: string;
  url: string;
}

export interface LoadCodeResponse {
  success: boolean;
  data: {
    code: string;
    language: string;
    spookyScore: number;
    ghostsDefeated: Record<GhostType, number>;
    createdAt: string;
    author: string;
    viewCount: number;
  };
}

export interface GalleryItem {
  shareId: string;
  preview: string;
  language: string;
  spookyScore: number;
  ghostsDefeated: Record<GhostType, number>;
  createdAt: string;
  viewCount: number;
}

export interface GalleryResponse {
  success: boolean;
  items: GalleryItem[];
  lastKey: string | null;
  hasMore: boolean;
}
```


## Data Models

### DynamoDB Schema: hauntide-shares

```json
{
  "shareId": "abc123",          // PK: 6-character short code
  "timestamp": "2025-11-16...", // SK: Creation time (ISO 8601)
  "userId": "github:12345",     // Author ID (when logged in)
  "code": "console.log('...')", // Actual code (max 50KB)
  "language": "javascript",     
  "spookyScore": 150,
  "ghostsDefeated": {
    "zombie": 3,
    "vampire": 1,
    "phantom": 0,
    "spider": 2
  },
  "errorCount": 6,
  "codingTime": 1800,           // seconds
  "title": "My First Halloween Code", // optional
  "s3Key": "codes/abc123.json", // S3 path (if code > 50KB)
  "viewCount": 0,
  "GSI1PK": "GALLERY",          // GSI for gallery listing
  "GSI1SK": "SCORE#0150"        // Sort by score
}
```

**Indexes**:
- **Primary**: shareId (PK) + timestamp (SK)
- **GSI1**: GSI1PK + GSI1SK (for gallery sorting)
  - Latest: GSI1SK = timestamp
  - Score: GSI1SK = padded score (e.g., "SCORE#0150")

### localStorage Schema

```typescript
interface LocalStorage {
  "hauntide:currentCode": string;      // Current code being written
  "hauntide:language": string;         // Selected language
  "hauntide:spookyScore": number;      // Cumulative score
  "hauntide:statistics": {
    totalGhosts: Record<GhostType, number>;
    codingTime: number;
    cleanStreakMax: number;
  };
  "hauntide:preferences": {
    soundEnabled: boolean;
    theme: string;
  };
  "hauntide:session": {
    lastSaved: string;
    sessionStart: string;
  };
}
```

### API Endpoints

#### POST /api/v1/share

**Purpose**: Create code share

**Request**:
```json
{
  "code": "console.log('Hello Ghost!');",
  "language": "javascript",
  "spookyScore": 120,
  "ghostsDefeated": {
    "zombie": 2,
    "vampire": 1,
    "phantom": 0,
    "spider": 1
  },
  "metadata": {
    "title": "My First Code",
    "codingTime": 600
  }
}
```

**Response** (Success):
```json
{
  "success": true,
  "shareId": "abc123",
  "url": "https://hauntide.dev/share/abc123",
  "expiresAt": null
}
```

**Errors**:
- 400: Code is empty or exceeds 50KB
- 429: Rate limit exceeded
- 500: Server error

#### GET /api/v1/share/:id

**Purpose**: Load shared code

**Request**: None (path parameter only)

**Response** (Success):
```json
{
  "success": true,
  "data": {
    "code": "console.log('Hello!');",
    "language": "javascript",
    "spookyScore": 120,
    "ghostsDefeated": {...},
    "createdAt": "2025-11-16T10:30:00Z",
    "author": "spooky_coder",
    "viewCount": 42
  }
}
```

**Errors**:
- 404: Share not found
- 410: Expired share (optional feature)

#### GET /api/v1/gallery

**Purpose**: Retrieve gallery list

**Query Parameters**:
- `limit`: Number of results (default 20, max 50)
- `lastKey`: Pagination key (for next page)
- `sortBy`: Sort criteria (`latest`, `score`, `errors`)
- `language`: Language filter (optional)

**Request Example**:
```
GET /api/v1/gallery?limit=20&sortBy=score&language=javascript
```

**Response** (Success):
```json
{
  "success": true,
  "items": [
    {
      "shareId": "abc123",
      "preview": "console.log('...",  // First 100 chars
      "language": "javascript",
      "spookyScore": 250,
      "ghostsDefeated": {"zombie": 5},
      "createdAt": "2025-11-16T10:30:00Z",
      "viewCount": 42
    }
  ],
  "lastKey": "def456",  // For next page
  "hasMore": true
}
```


## Core Logic Design

### Error Detection and Ghost Spawning Flow

```typescript
// hooks/useErrorDetection.ts
export function useErrorDetection() {
  const editor = useEditorStore();
  const { spawnGhost } = useGhostStore();

  useEffect(() => {
    const model = editor.monacoInstance.getModel();
    
    // Subscribe to Monaco's marker events
    const disposable = monaco.editor.onDidChangeMarkers((uris) => {
      const markers = monaco.editor.getModelMarkers({ resource: model.uri });
      
      markers.forEach((marker) => {
        if (marker.severity === monaco.MarkerSeverity.Error) {
          // Spawn ghost after 1 second debounce
          setTimeout(() => {
            const ghostType = mapErrorToGhostType(marker.code);
            spawnGhost({
              id: generateId(),
              type: ghostType,
              message: marker.message,
              line: marker.startLineNumber,
              position: calculateGhostPosition(marker),
            });
          }, 1000);
        }
      });
    });

    return () => disposable.dispose();
  }, [editor.monacoInstance]);
}

function mapErrorToGhostType(errorCode: string): GhostType {
  if (errorCode.includes('syntax')) return 'zombie';
  if (errorCode.includes('type')) return 'vampire';
  if (errorCode.includes('reference')) return 'phantom';
  if (errorCode.includes('range')) return 'spider';
  return 'ghost';
}
```

### Score Calculation Logic

```typescript
// services/scoreCalculator.ts
export function calculateScore(action: ScoreAction): number {
  const baseScores = {
    zombie: 10,
    vampire: 15,
    phantom: 20,
    spider: 25,
  };

  if (action.type === 'defeat_ghost') {
    return baseScores[action.ghostType];
  }

  if (action.type === 'clean_code_bonus') {
    return 50;
  }

  // Combo bonus: 3+ consecutive defeats within 30 seconds
  if (action.type === 'combo') {
    return action.comboCount * 5;
  }

  return 0;
}

export function getLevelFromScore(score: number): Level {
  if (score >= 2000) return { rank: 5, title: '어둠의 지배자 👑' };
  if (score >= 1000) return { rank: 4, title: '전설의 헌터 ⚔️' };
  if (score >= 500) return { rank: 3, title: '숙련된 퇴마사 🔥' };
  if (score >= 100) return { rank: 2, title: '견습 유령 사냥꾼 👻' };
  return { rank: 1, title: '겁쟁이 코더 🐣' };
}
```

### Ghost Animations (Framer Motion)

```typescript
// utils/ghostAnimations.ts
export const ghostVariants = {
  zombie: {
    initial: { y: 100, opacity: 0 },
    animate: { 
      y: 0, 
      opacity: 1,
      transition: { duration: 2, ease: 'easeOut' }
    },
    exit: { 
      scale: 0, 
      rotate: 360,
      transition: { duration: 0.5 }
    },
    hover: { scale: 1.1 }
  },
  vampire: {
    initial: { x: -100, opacity: 0 },
    animate: { 
      x: 0, 
      opacity: 1,
      y: [0, -10, 0],  // Floating up and down
      transition: { 
        x: { duration: 0.8 },
        y: { repeat: Infinity, duration: 2 }
      }
    },
    exit: { opacity: 0, scale: 0 }
  },
  phantom: {
    initial: { opacity: 0 },
    animate: { 
      opacity: [0.3, 0.7, 0.3],  // Fade in/out
      transition: { repeat: Infinity, duration: 3 }
    },
    exit: { opacity: 0 }
  },
  spider: {
    initial: { y: -100, opacity: 0 },
    animate: { 
      y: 0, 
      opacity: 1,
      rotate: [0, 5, -5, 0],  // Slight shake
      transition: {
        y: { duration: 1, ease: 'easeIn' },
        rotate: { repeat: Infinity, duration: 4 }
      }
    },
    exit: { y: -100, opacity: 0 }
  }
};
```


## Backend Lambda Functions

### Lambda: shareCode

```javascript
// backend/lambda/share/index.js
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, PutCommand } from '@aws-sdk/lib-dynamodb';

const s3 = new S3Client({});
const dynamodb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export async function handler(event) {
  try {
    const body = JSON.parse(event.body);
    const { code, language, spookyScore, ghostsDefeated, metadata } = body;

    // Validation
    if (!code || code.length > 50000) {
      return errorResponse(400, 'Invalid code length');
    }

    // Generate unique 6-char ID
    const shareId = generateShortId();

    // Prepare DynamoDB item
    const item = {
      shareId,
      timestamp: new Date().toISOString(),
      userId: event.requestContext.authorizer?.userId || 'anonymous',
      code: code.length < 10000 ? code : undefined,  // Small code in DB
      language,
      spookyScore,
      ghostsDefeated,
      errorCount: Object.values(ghostsDefeated).reduce((a,b) => a+b, 0),
      codingTime: metadata.codingTime,
      title: metadata.title,
      s3Key: code.length >= 10000 ? `codes/${shareId}.json` : undefined,
      viewCount: 0,
      GSI1PK: 'GALLERY',
      GSI1SK: `SCORE#${String(spookyScore).padStart(6, '0')}`
    };

    // Save large code to S3
    if (code.length >= 10000) {
      await s3.send(new PutObjectCommand({
        Bucket: process.env.CODE_BUCKET,
        Key: item.s3Key,
        Body: code,
        ContentType: 'text/plain',
      }));
    }

    // Save metadata to DynamoDB
    await dynamodb.send(new PutCommand({
      TableName: process.env.TABLE_NAME,
      Item: item,
    }));

    return {
      statusCode: 200,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        success: true,
        shareId,
        url: `https://hauntide.dev/share/${shareId}`,
      }),
    };
  } catch (error) {
    console.error('Error:', error);
    return errorResponse(500, 'Internal server error');
  }
}

function generateShortId() {
  const chars = 'abcdefghijklmnopqrstuvwxyz0123456789';
  let id = '';
  for (let i = 0; i < 6; i++) {
    id += chars[Math.floor(Math.random() * chars.length)];
  }
  return id;
}

function errorResponse(statusCode, message) {
  return {
    statusCode,
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ success: false, error: message }),
  };
}
```

### Lambda: loadCode

```javascript
// backend/lambda/load/index.js
import { S3Client, GetObjectCommand } from '@aws-sdk/client-s3';
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, GetCommand, UpdateCommand } from '@aws-sdk/lib-dynamodb';

const s3 = new S3Client({});
const dynamodb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export async function handler(event) {
  try {
    const shareId = event.pathParameters.id;

    // Get metadata from DynamoDB
    const result = await dynamodb.send(new GetCommand({
      TableName: process.env.TABLE_NAME,
      Key: { shareId },
    }));

    if (!result.Item) {
      return errorResponse(404, 'Share not found');
    }

    const item = result.Item;
    let code = item.code;

    // Load large code from S3
    if (item.s3Key) {
      const s3Result = await s3.send(new GetObjectCommand({
        Bucket: process.env.CODE_BUCKET,
        Key: item.s3Key,
      }));
      code = await s3Result.Body.transformToString();
    }

    // Increment view count (async, don't wait)
    dynamodb.send(new UpdateCommand({
      TableName: process.env.TABLE_NAME,
      Key: { shareId },
      UpdateExpression: 'SET viewCount = viewCount + :inc',
      ExpressionAttributeValues: { ':inc': 1 },
    })).catch(console.error);

    return {
      statusCode: 200,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        success: true,
        data: {
          code,
          language: item.language,
          spookyScore: item.spookyScore,
          ghostsDefeated: item.ghostsDefeated,
          createdAt: item.timestamp,
          author: item.userId,
          viewCount: item.viewCount,
        },
      }),
    };
  } catch (error) {
    console.error('Error:', error);
    return errorResponse(500, 'Internal server error');
  }
}
```

### Lambda: gallery

```javascript
// backend/lambda/gallery/index.js
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, QueryCommand } from '@aws-sdk/lib-dynamodb';

const dynamodb = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export async function handler(event) {
  try {
    const { limit = '20', lastKey, sortBy = 'latest', language } = event.queryStringParameters || {};

    const queryParams = {
      TableName: process.env.TABLE_NAME,
      IndexName: 'GSI1',
      KeyConditionExpression: 'GSI1PK = :pk',
      ExpressionAttributeValues: {
        ':pk': 'GALLERY',
      },
      Limit: Math.min(parseInt(limit), 50),
      ScanIndexForward: false,  // Descending order
    };

    // Pagination
    if (lastKey) {
      queryParams.ExclusiveStartKey = JSON.parse(Buffer.from(lastKey, 'base64').toString());
    }

    // Language filter
    if (language) {
      queryParams.FilterExpression = 'language = :lang';
      queryParams.ExpressionAttributeValues[':lang'] = language;
    }

    const result = await dynamodb.send(new QueryCommand(queryParams));

    const items = result.Items.map(item => ({
      shareId: item.shareId,
      preview: (item.code || '').substring(0, 100),
      language: item.language,
      spookyScore: item.spookyScore,
      ghostsDefeated: item.ghostsDefeated,
      createdAt: item.timestamp,
      viewCount: item.viewCount,
    }));

    const nextKey = result.LastEvaluatedKey 
      ? Buffer.from(JSON.stringify(result.LastEvaluatedKey)).toString('base64')
      : null;

    return {
      statusCode: 200,
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        success: true,
        items,
        lastKey: nextKey,
        hasMore: !!result.LastEvaluatedKey,
      }),
    };
  } catch (error) {
    console.error('Error:', error);
    return errorResponse(500, 'Internal server error');
  }
}
```


## Error Handling

### Frontend Error Handling

**Monaco Editor Errors**:
- Catch Monaco initialization failures and display fallback textarea
- Handle language service crashes gracefully
- Retry failed syntax highlighting with exponential backoff

**API Call Errors**:
```typescript
// services/api.ts
export async function shareCode(data: ShareCodeRequest): Promise<ShareCodeResponse> {
  try {
    const response = await fetch('/api/v1/share', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(data),
    });

    if (!response.ok) {
      if (response.status === 429) {
        throw new RateLimitError('Too many requests. Please try again later.');
      }
      if (response.status === 400) {
        throw new ValidationError('Invalid code data');
      }
      throw new APIError('Failed to share code');
    }

    return await response.json();
  } catch (error) {
    if (error instanceof RateLimitError || error instanceof ValidationError) {
      throw error;
    }
    throw new NetworkError('Network connection failed');
  }
}
```

**Ghost Spawning Errors**:
- Limit maximum ghosts to 10 to prevent memory issues
- Clear old ghosts after 5 minutes
- Handle animation frame drops gracefully

**localStorage Errors**:
- Catch QuotaExceededError and notify user
- Fallback to in-memory storage if localStorage unavailable
- Validate data before parsing to prevent corruption

### Backend Error Handling

**Lambda Function Errors**:
```javascript
// Common error handler
function errorResponse(statusCode, message) {
  console.error(JSON.stringify({
    level: 'ERROR',
    statusCode,
    message,
    timestamp: new Date().toISOString(),
  }));

  return {
    statusCode,
    headers: {
      'Content-Type': 'application/json',
      'Access-Control-Allow-Origin': '*',
    },
    body: JSON.stringify({ 
      success: false, 
      error: message 
    }),
  };
}
```

**DynamoDB Errors**:
- Handle `ConditionalCheckFailedException` for duplicate shareIds
- Retry throttled requests with exponential backoff
- Log `ProvisionedThroughputExceededException` for monitoring

**S3 Errors**:
- Handle `NoSuchKey` errors when loading shared code
- Retry failed uploads up to 3 times
- Set appropriate CORS headers for client-side access

**Input Validation**:
```javascript
function validateShareInput(body) {
  if (!body.code) {
    throw new ValidationError('Code is required');
  }
  if (body.code.length > 50000) {
    throw new ValidationError('Code exceeds 50KB limit');
  }
  if (!['javascript', 'typescript', 'python', 'html', 'css'].includes(body.language)) {
    throw new ValidationError('Invalid language');
  }
  if (typeof body.spookyScore !== 'number' || body.spookyScore < 0) {
    throw new ValidationError('Invalid score');
  }
}
```


## Testing Strategy

### Frontend Testing

**Unit Tests** (Vitest):
- `scoreCalculator.test.ts`: Test score calculation logic
- `errorAnalyzer.test.ts`: Test error type mapping
- `ghostAnimations.test.ts`: Test animation variant generation
- `storage.test.ts`: Test localStorage operations

**Component Tests** (React Testing Library):
- `MonacoEditor.test.tsx`: Test editor initialization and language switching
- `Ghost.test.tsx`: Test ghost rendering and interactions
- `ScoreBoard.test.tsx`: Test score display and updates
- `ShareModal.test.tsx`: Test share URL generation and clipboard copy

**Integration Tests**:
- Test error detection → ghost spawning flow
- Test ghost defeat → score update flow
- Test code save → localStorage persistence
- Test API calls with mock responses

**E2E Tests** (Playwright):
- User can write code and see syntax highlighting
- User can fix error and see ghost disappear
- User can share code and load shared URL
- User can browse gallery and filter by language

### Backend Testing

**Unit Tests** (Jest):
- `shareCode.test.js`: Test share ID generation and DynamoDB writes
- `loadCode.test.js`: Test code retrieval from DynamoDB and S3
- `gallery.test.js`: Test query pagination and filtering

**Integration Tests**:
- Test Lambda → DynamoDB → S3 flow
- Test API Gateway → Lambda invocation
- Test error handling for invalid inputs

**Load Tests** (Artillery):
- Test 1000 concurrent users
- Test API rate limiting
- Test DynamoDB on-demand scaling

### Test Coverage Goals

- Unit tests: 80% coverage
- Integration tests: Critical paths covered
- E2E tests: Happy path + error scenarios

### Testing Commands

```bash
# Frontend
npm run test              # Run unit tests
npm run test:coverage     # Generate coverage report
npm run test:e2e          # Run Playwright tests

# Backend
cd backend
npm run test              # Run Lambda unit tests
npm run test:integration  # Run integration tests
```


## Deployment Architecture (AWS SAM)

### SAM Template Overview

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: HauntIDE Backend

Globals:
  Function:
    Timeout: 10
    MemorySize: 512
    Runtime: nodejs22.x
    Environment:
      Variables:
        TABLE_NAME: !Ref SharesTable
        CODE_BUCKET: !Ref CodeBucket

Resources:
  # DynamoDB Table
  SharesTable:
    Type: AWS::DynamoDB::Table
    Properties:
      TableName: hauntide-shares
      BillingMode: PAY_PER_REQUEST
      AttributeDefinitions:
        - AttributeName: shareId
          AttributeType: S
        - AttributeName: timestamp
          AttributeType: S
        - AttributeName: GSI1PK
          AttributeType: S
        - AttributeName: GSI1SK
          AttributeType: S
      KeySchema:
        - AttributeName: shareId
          KeyType: HASH
        - AttributeName: timestamp
          KeyType: RANGE
      GlobalSecondaryIndexes:
        - IndexName: GSI1
          KeySchema:
            - AttributeName: GSI1PK
              KeyType: HASH
            - AttributeName: GSI1SK
              KeyType: RANGE
          Projection:
            ProjectionType: ALL

  # S3 Buckets
  CodeBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: hauntide-codes
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
      LifecycleConfiguration:
        Rules:
          - Id: DeleteOldCodes
            Status: Enabled
            ExpirationInDays: 365

  StaticBucket:
    Type: AWS::S3::Bucket
    Properties:
      BucketName: hauntide-static
      WebsiteConfiguration:
        IndexDocument: index.html
        ErrorDocument: index.html

  # Lambda Functions
  ShareFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambda/share/
      Handler: index.handler
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref SharesTable
        - S3CrudPolicy:
            BucketName: !Ref CodeBucket
      Events:
        ShareApi:
          Type: Api
          Properties:
            Path: /api/v1/share
            Method: post
            RestApiId: !Ref ApiGateway

  LoadFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambda/load/
      Handler: index.handler
      Policies:
        - DynamoDBReadPolicy:
            TableName: !Ref SharesTable
        - S3ReadPolicy:
            BucketName: !Ref CodeBucket
      Events:
        LoadApi:
          Type: Api
          Properties:
            Path: /api/v1/share/{id}
            Method: get
            RestApiId: !Ref ApiGateway

  GalleryFunction:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: lambda/gallery/
      Handler: index.handler
      Policies:
        - DynamoDBReadPolicy:
            TableName: !Ref SharesTable
      Events:
        GalleryApi:
          Type: Api
          Properties:
            Path: /api/v1/gallery
            Method: get
            RestApiId: !Ref ApiGateway

  # API Gateway
  ApiGateway:
    Type: AWS::Serverless::Api
    Properties:
      StageName: prod
      Cors:
        AllowOrigin: "'*'"
        AllowHeaders: "'Content-Type,Authorization'"
        AllowMethods: "'GET,POST,OPTIONS'"
      ThrottleSettings:
        RateLimit: 100
        BurstLimit: 200

  # CloudFront Distribution
  CloudFrontDistribution:
    Type: AWS::CloudFront::Distribution
    Properties:
      DistributionConfig:
        Enabled: true
        DefaultRootObject: index.html
        Origins:
          - Id: S3Origin
            DomainName: !GetAtt StaticBucket.DomainName
            S3OriginConfig:
              OriginAccessIdentity: ''
          - Id: ApiOrigin
            DomainName: !Sub '${ApiGateway}.execute-api.${AWS::Region}.amazonaws.com'
            CustomOriginConfig:
              HTTPPort: 80
              HTTPSPort: 443
              OriginProtocolPolicy: https-only
        DefaultCacheBehavior:
          TargetOriginId: S3Origin
          ViewerProtocolPolicy: redirect-to-https
          CachePolicyId: 658327ea-f89d-4fab-a63d-7e88639e58f6
        CacheBehaviors:
          - PathPattern: /api/*
            TargetOriginId: ApiOrigin
            ViewerProtocolPolicy: https-only
            CachePolicyId: 4135ea2d-6df8-44a3-9df3-4b5a84be39ad

Outputs:
  ApiUrl:
    Description: API Gateway endpoint URL
    Value: !Sub 'https://${ApiGateway}.execute-api.${AWS::Region}.amazonaws.com/prod'
  CloudFrontUrl:
    Description: CloudFront distribution URL
    Value: !GetAtt CloudFrontDistribution.DomainName
```

### Deployment Commands

```bash
# Build and deploy backend
cd backend
sam build
sam deploy --guided

# Build and deploy frontend
cd frontend
npm run build
aws s3 sync dist/ s3://hauntide-static/
aws cloudfront create-invalidation --distribution-id <ID> --paths "/*"
```


## Performance Optimization

### Frontend Optimizations

**Code Splitting**:
- Use React.lazy for Gallery and Statistics modals
- Lazy load Monaco Editor workers
- Split vendor bundles (React, Monaco, Framer Motion)

**Monaco Optimization**:
- Run language services in Web Workers
- Exclude unused language bundles
- Disable unnecessary features (minimap, etc.)

**Animation Performance**:
- Use CSS transform and opacity only (GPU accelerated)
- Use Intersection Observer to pause off-screen ghost animations
- Limit active animations to 10 concurrent ghosts

**Asset Optimization**:
- Inline SVG ghost icons (reduce HTTP requests)
- Use WebP format for background images
- Compress and minify all assets

**Bundle Size Targets**:
- Initial bundle: < 200KB gzipped
- Monaco Editor: Lazy loaded
- Total page weight: < 1MB

### Backend Optimizations

**Lambda Cold Start**:
- Enable SnapStart for faster initialization
- Use AWS SDK v3 with tree-shaking
- Minimize dependencies

**DynamoDB**:
- Use on-demand billing mode (unpredictable traffic)
- Optimize queries with GSI
- Use projection expressions to fetch only needed attributes

**CloudFront Caching**:
- Static assets: 1 year cache (immutable)
- API responses: No caching (fresh data)
- Use cache invalidation for deployments

**S3 Performance**:
- Use multipart upload for large code files
- Enable transfer acceleration for global users
- Set appropriate CORS headers


## Security Considerations

### Frontend Security

**XSS Prevention**:
- Render shared code in sandboxed iframe with `sandbox` attribute
- Set Content-Security-Policy headers
- Escape all user-generated content before rendering

**Content Security Policy**:
```
Content-Security-Policy: 
  default-src 'self'; 
  script-src 'self' 'unsafe-eval'; 
  style-src 'self' 'unsafe-inline'; 
  img-src 'self' data: https:; 
  connect-src 'self' https://api.hauntide.dev;
  frame-src 'self';
```

**Input Sanitization**:
- Validate all user inputs on client side
- Limit code length to 50KB
- Escape special characters in error messages

### Backend Security

**API Security**:
- Enable API Gateway throttling (100 req/hour per IP)
- Implement rate limiting per user (authenticated)
- Use AWS WAF to block malicious requests

**IAM Least Privilege**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:PutItem",
        "dynamodb:GetItem"
      ],
      "Resource": "arn:aws:dynamodb:*:*:table/hauntide-shares"
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::hauntide-codes/*"
    }
  ]
}
```

**Data Protection**:
- Block public access to S3 buckets
- Encrypt data at rest (S3 and DynamoDB)
- Use HTTPS only (enforce via CloudFront)

**Input Validation**:
- Validate all Lambda inputs
- Reject requests with invalid JSON
- Sanitize shareId to prevent injection


## Monitoring and Logging

### CloudWatch Metrics

**Lambda Metrics**:
- Invocation count
- Error rate
- Duration (p50, p95, p99)
- Concurrent executions
- Throttles

**DynamoDB Metrics**:
- Read/write capacity units consumed
- Throttled requests
- System errors
- User errors

**API Gateway Metrics**:
- Request count
- 4xx errors (client errors)
- 5xx errors (server errors)
- Latency (p50, p95, p99)

**CloudFront Metrics**:
- Cache hit rate
- Total requests
- Bytes downloaded
- 4xx/5xx error rate

### Custom Metrics

**Application Metrics**:
- Ghost spawn rate by type
- Average Spooky Score
- Share creation success/failure rate
- Gallery page load time

**Business Metrics**:
- Daily active users
- Code shares per day
- Most popular programming language
- Average session duration

### Logging Strategy

**Structured Logging**:
```javascript
console.log(JSON.stringify({
  level: 'INFO',
  message: 'Code shared successfully',
  shareId: 'abc123',
  userId: 'user-456',
  codeLength: 1234,
  language: 'javascript',
  timestamp: new Date().toISOString(),
}));
```

**Log Levels**:
- ERROR: Failed requests, exceptions
- WARN: Unusual but handled situations
- INFO: Normal operations (share created, code loaded)
- DEBUG: Detailed debugging info (development only)

**Sensitive Data**:
- Never log user code content
- Never log API keys or tokens
- Mask user emails (log user IDs only)

### Alarms

**Critical Alarms** (PagerDuty):
- Lambda error rate > 5%
- API Gateway 5xx errors > 10 req/min
- DynamoDB throttling detected

**Warning Alarms** (Email):
- Lambda duration > 5 seconds
- CloudFront cache hit rate < 80%
- API Gateway 4xx errors > 100 req/min


## Future Enhancements (Phase 2+)

### Phase 2: Collaboration and Social Features

**Real-time Collaborative Editing**:
- WebSocket via API Gateway
- Operational Transform (OT) or CRDT for conflict resolution
- Show collaborators' cursors and selections
- Live ghost synchronization across users

**AI Mentor Feature**:
- Integrate Claude API for error explanations
- Provide hints without giving away solutions
- Personalized learning recommendations
- Natural language error descriptions

**Social Login**:
- Add Google OAuth
- Add GitHub OAuth (already planned)
- Link multiple accounts

**User Profiles**:
- Public profile pages
- Achievement badges
- Leaderboards (weekly/monthly)
- Follow other users

### Phase 3: Marketplace and Mobile

**Custom Theme Marketplace**:
- User-created color themes
- Theme preview and ratings
- Import/export theme JSON
- Seasonal themes (Christmas, Easter, etc.)

**Video Tutorial Integration**:
- Embed YouTube tutorials
- Link errors to relevant tutorials
- Interactive coding challenges

**Mobile App**:
- React Native app for iOS/Android
- Optimized touch controls
- Offline mode with sync

**Advanced Analytics**:
- Heatmap of most common errors
- Learning progress tracking
- Personalized difficulty adjustment

### Technical Debt to Address

- Migrate from localStorage to IndexedDB for larger storage
- Implement proper error boundary components
- Add comprehensive E2E test coverage
- Set up CI/CD pipeline with automated testing
- Implement feature flags for gradual rollouts
- Add internationalization (i18n) support

