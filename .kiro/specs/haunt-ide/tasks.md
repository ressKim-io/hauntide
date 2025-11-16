# HauntIDE Implementation Plan

This document outlines the implementation tasks for building HauntIDE, organized into incremental, buildable steps.

---

## Phase 1: Project Setup and Core Infrastructure

- [ ] 1. Initialize project structure
  - Create frontend project with Vite + React 19 + TypeScript
  - Create backend project structure for Lambda functions
  - Set up ESLint, Prettier, and TypeScript configurations
  - Configure Tailwind CSS 4 with Halloween color palette
  - _Requirements: NFR-1, NFR-5_

- [ ] 2. Set up AWS infrastructure with SAM
  - Create SAM template.yaml with DynamoDB table definition
  - Define S3 buckets for code storage and static hosting
  - Configure API Gateway with CORS settings
  - Set up CloudFront distribution
  - _Requirements: NFR-2, NFR-4_

- [ ] 3. Configure development environment
  - Set up local development scripts (npm run dev)
  - Configure environment variables for frontend and backend
  - Create .gitignore and .env.example files
  - Set up Git commit template
  - _Requirements: All_

---

## Phase 2: Monaco Editor Integration

- [ ] 4. Implement basic Monaco Editor
  - [ ] 4.1 Create MonacoEditor component with TypeScript
    - Initialize Monaco Editor instance
    - Handle editor mounting and unmounting
    - Expose editor instance via ref or context
    - _Requirements: 1.1, 1.2, 1.3_
  
  - [ ] 4.2 Implement language selector dropdown
    - Create LanguageSelector component
    - Support JavaScript, TypeScript, Python, HTML, CSS
    - Update Monaco language mode on selection
    - Persist selected language to localStorage
    - _Requirements: 1.1_
  
  - [ ] 4.3 Apply Halloween theme to Monaco
    - Define Spooky color palette (Black, Orange, Purple, Green, Blood)
    - Register custom Monaco theme
    - Apply theme on editor initialization
    - _Requirements: 2.1, 2.2_
  
  - [ ] 4.4 Write unit tests for editor initialization
    - Test Monaco instance creation
    - Test language switching
    - Test theme application
    - _Requirements: 1.1, 2.1_

- [ ] 5. Implement auto-save functionality
  - [ ] 5.1 Create storage service for localStorage operations
    - Implement saveCode() and loadCode() functions
    - Handle localStorage quota exceeded errors
    - Add data validation before saving
    - _Requirements: 3.1, 3.2_
  
  - [ ] 5.2 Add keyboard shortcut handler (Ctrl+S / Cmd+S)
    - Detect platform (Windows/Mac)
    - Prevent default browser save dialog
    - Trigger save operation
    - _Requirements: 3.1_
  
  - [ ] 5.3 Create SaveIndicator component
    - Display toast message on successful save
    - Show "👻 코드가 묘지에 안전히 보관되었습니다" message
    - Auto-hide after 2 seconds
    - _Requirements: 3.3_
  
  - [ ] 5.4 Implement auto-restore on page load
    - Load saved code from localStorage on mount
    - Restore language selection
    - Handle missing or corrupted data gracefully
    - _Requirements: 3.2_

---

## Phase 3: Error Detection and Ghost System

- [ ] 6. Implement error detection system
  - [ ] 6.1 Create useErrorDetection hook
    - Subscribe to Monaco's onDidChangeMarkers event
    - Extract error markers from Monaco
    - Filter for severity === Error
    - Debounce error detection by 1 second
    - _Requirements: 4.1, 4.2, 4.3_
  
  - [ ] 6.2 Create errorAnalyzer service
    - Implement mapErrorToGhostType() function
    - Map SyntaxError → zombie
    - Map TypeError → vampire
    - Map ReferenceError → phantom
    - Map RangeError → spider
    - Default to generic ghost
    - _Requirements: 5.2, 5.3, 5.4, 5.5, 5.6_
  
  - [ ] 6.3 Write unit tests for error analyzer
    - Test error type mapping logic
    - Test edge cases (unknown error types)
    - _Requirements: 5.2_

- [ ] 7. Create ghost components and animations
  - [ ] 7.1 Define ghost types and interfaces
    - Create types/ghost.ts with GhostType, Ghost, Position interfaces
    - Define ghost properties (id, type, message, line, position)
    - _Requirements: 5.1_
  
  - [ ] 7.2 Create individual ghost SVG components
    - Create ZombieGhost.tsx with SVG illustration
    - Create VampireGhost.tsx with SVG illustration
    - Create PhantomGhost.tsx with SVG illustration
    - Create SpiderGhost.tsx with SVG illustration
    - Ensure all SVGs are inline (no external files)
    - _Requirements: 5.2_
  
  - [ ] 7.3 Implement ghost animation variants with Framer Motion
    - Create utils/ghostAnimations.ts
    - Define zombie animation (rise from bottom)
    - Define vampire animation (fly from left with floating)
    - Define phantom animation (fade in/out)
    - Define spider animation (descend from top with shake)
    - Add hover scale effect (110%)
    - Add exit animations (defeat)
    - _Requirements: 5.2, 6.3_
  
  - [ ] 7.4 Create Ghost component with interactions
    - Render appropriate ghost SVG based on type
    - Apply Framer Motion animations
    - Handle hover to show tooltip with error message
    - Handle click to jump to error line
    - Format tooltip: "🎃 [Error Type]: [Error Message] - [Line Number]"
    - _Requirements: 6.1, 6.2_
  
  - [ ] 7.5 Create GhostContainer component
    - Manage list of active ghosts
    - Position ghosts based on error line
    - Limit active ghosts to 10 maximum
    - Reduce opacity of oldest ghosts when count > 5
    - Remove ghosts when errors are fixed
    - _Requirements: 5.7, 6.3_

- [ ] 8. Implement ghost state management with Zustand
  - [ ] 8.1 Create ghostStore
    - Define GhostState interface (activeGhosts array)
    - Implement spawnGhost() action
    - Implement removeGhost() action
    - Implement clearOldGhosts() action
    - _Requirements: 5.1, 6.3_
  
  - [ ] 8.2 Integrate ghost spawning with error detection
    - Call spawnGhost() from useErrorDetection hook
    - Generate unique ghost ID
    - Calculate ghost position based on error line
    - Prevent duplicate ghosts for same error
    - _Requirements: 5.7_
  
  - [ ] 8.3 Implement ghost removal on error fix
    - Detect when error markers are cleared
    - Play defeat animation before removal
    - Remove ghost from store after animation completes
    - _Requirements: 6.3_

---

## Phase 4: Sound Effects System

- [ ] 9. Implement sound effects
  - [ ] 9.1 Create soundManager utility
    - Implement playSound() function
    - Support multiple sound types (spawn, defeat)
    - Handle audio loading and caching
    - Respect muted state
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_
  
  - [ ] 9.2 Add sound toggle button to UI
    - Create SoundToggle component
    - Display speaker icon (muted/unmuted)
    - Persist sound preference to localStorage
    - Default to muted
    - _Requirements: 7.6, 7.7_
  
  - [ ] 9.3 Integrate sounds with ghost lifecycle
    - Play spawn sound when ghost appears
    - Play defeat sound when ghost is removed
    - Use different sounds per ghost type
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5_
  
  - [ ] 9.4 Source or generate sound effects
    - Find royalty-free Halloween sound effects
    - Or generate simple sound effects programmatically
    - Optimize file sizes (< 50KB each)
    - _Requirements: 7.1_

---

## Phase 5: Spooky Score System

- [ ] 10. Implement score calculation
  - [ ] 10.1 Create scoreCalculator service
    - Implement calculateScore() function
    - Award 10 points for zombie defeat
    - Award 15 points for vampire defeat
    - Award 20 points for phantom defeat
    - Award 25 points for spider defeat
    - Award 50 points for clean code bonus (5 min no errors)
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_
  
  - [ ] 10.2 Implement level system
    - Create getLevelFromScore() function
    - Define level thresholds (0, 100, 500, 1000, 2000)
    - Map scores to titles (겁쟁이 코더, 견습 유령 사냥꾼, etc.)
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5_
  
  - [ ] 10.3 Write unit tests for score calculator
    - Test score calculation for each ghost type
    - Test level calculation
    - Test clean code bonus
    - _Requirements: 8.1_

- [ ] 11. Create score UI components
  - [ ] 11.1 Create ScoreBoard component
    - Display current score in top-right corner
    - Display current level/title
    - Show "+XX points" animation on score increase
    - Fade out animation after 1 second
    - _Requirements: 8.6_
  
  - [ ] 11.2 Create LevelUpModal component
    - Display full-screen celebration animation
    - Show new title for 3 seconds
    - Add confetti or particle effects
    - Auto-close after animation
    - _Requirements: 9.6_
  
  - [ ] 11.3 Implement visual effects for level milestones
    - Add purple fog effect at level 3 (500 points)
    - Apply effect to editor background
    - Make effect subtle (20% opacity)
    - _Requirements: 9.7_

- [ ] 12. Implement score state management
  - [ ] 12.1 Create scoreStore with Zustand
    - Define ScoreState interface (totalScore, level, statistics)
    - Implement addScore() action
    - Implement updateLevel() action
    - Implement updateStatistics() action
    - Persist score to localStorage
    - _Requirements: 8.1, 8.6_
  
  - [ ] 12.2 Integrate score updates with ghost defeats
    - Call addScore() when ghost is removed
    - Check for level up after score update
    - Trigger LevelUpModal if level increased
    - _Requirements: 8.1, 9.6_
  
  - [ ] 12.3 Implement clean code streak tracking
    - Track time since last error
    - Award bonus after 5 minutes
    - Reset streak on new error
    - _Requirements: 8.5_

---

## Phase 6: Statistics Dashboard

- [ ] 13. Implement statistics tracking
  - [ ] 13.1 Extend scoreStore with statistics
    - Track total ghosts defeated by type
    - Track most frequent error type
    - Track total coding time
    - Track longest clean code streak
    - Track daily, weekly, and all-time scores
    - _Requirements: 10.1_
  
  - [ ] 13.2 Create StatisticsModal component
    - Display statistics in organized sections
    - Show ghost defeat counts with icons
    - Display coding time in hours:minutes format
    - Show clean streak record
    - Add tabs for today/week/all-time scores
    - _Requirements: 10.1_
  
  - [ ] 13.3 Add statistics button to UI
    - Create button with 📊 icon
    - Open StatisticsModal on click
    - Position in header or sidebar
    - _Requirements: 10.1_
  
  - [ ] 13.4 Implement real-time statistics updates
    - Update statistics when ghost is defeated
    - Update coding time every minute
    - Update clean streak continuously
    - Persist to localStorage
    - _Requirements: 10.2, 10.3_

---

## Phase 7: Backend API - Code Sharing

- [ ] 14. Implement Lambda function: shareCode
  - [ ] 14.1 Create Lambda handler structure
    - Set up lambda/share/index.js
    - Initialize S3 and DynamoDB clients outside handler
    - Define environment variables (TABLE_NAME, CODE_BUCKET)
    - _Requirements: 11.1, 11.2_
  
  - [ ] 14.2 Implement input validation
    - Validate code is not empty
    - Validate code length <= 50KB
    - Validate language is supported
    - Validate spookyScore is valid number
    - Return 400 error for invalid input
    - _Requirements: 11.1_
  
  - [ ] 14.3 Implement share ID generation
    - Create generateShortId() function
    - Generate random 6-character alphanumeric code
    - Ensure uniqueness (check DynamoDB)
    - _Requirements: 11.3_
  
  - [ ] 14.4 Implement DynamoDB write operation
    - Prepare item with all required fields
    - Store small code (< 10KB) directly in DynamoDB
    - Set GSI1PK and GSI1SK for gallery queries
    - Handle write errors gracefully
    - _Requirements: 11.2_
  
  - [ ] 14.5 Implement S3 upload for large code
    - Check if code length >= 10KB
    - Upload to S3 with key: codes/{shareId}.json
    - Store S3 key in DynamoDB item
    - Set appropriate content type
    - _Requirements: 11.2_
  
  - [ ] 14.6 Return success response
    - Return shareId and full URL
    - Format: https://hauntide.dev/share/{shareId}
    - Include success: true flag
    - _Requirements: 11.4_
  
  - [ ] 14.7 Write unit tests for shareCode Lambda
    - Test input validation
    - Test share ID generation
    - Test DynamoDB write
    - Test S3 upload for large code
    - _Requirements: 11.1_

- [ ] 15. Implement Lambda function: loadCode
  - [ ] 15.1 Create Lambda handler structure
    - Set up lambda/load/index.js
    - Initialize S3 and DynamoDB clients
    - Extract shareId from path parameters
    - _Requirements: 12.1_
  
  - [ ] 15.2 Implement DynamoDB read operation
    - Query DynamoDB by shareId
    - Return 404 if item not found
    - Extract code and metadata
    - _Requirements: 12.1_
  
  - [ ] 15.3 Implement S3 download for large code
    - Check if s3Key exists in item
    - Download code from S3
    - Convert stream to string
    - _Requirements: 12.1_
  
  - [ ] 15.4 Implement view count increment
    - Update viewCount in DynamoDB
    - Use UpdateCommand with increment expression
    - Don't wait for response (fire and forget)
    - _Requirements: 12.1_
  
  - [ ] 15.5 Return code data response
    - Include code, language, spookyScore
    - Include ghostsDefeated, createdAt, author
    - Include viewCount
    - _Requirements: 12.1_
  
  - [ ] 15.6 Write unit tests for loadCode Lambda
    - Test successful code retrieval
    - Test 404 for missing shareId
    - Test S3 download for large code
    - _Requirements: 12.1_

- [ ] 16. Implement Lambda function: gallery
  - [ ] 16.1 Create Lambda handler structure
    - Set up lambda/gallery/index.js
    - Initialize DynamoDB client
    - Parse query parameters (limit, lastKey, sortBy, language)
    - _Requirements: 13.1, 13.2_
  
  - [ ] 16.2 Implement DynamoDB query with GSI
    - Query GSI1 with GSI1PK = 'GALLERY'
    - Set limit (default 20, max 50)
    - Set ScanIndexForward = false (descending)
    - Handle pagination with ExclusiveStartKey
    - _Requirements: 13.1, 13.2_
  
  - [ ] 16.3 Implement language filter
    - Add FilterExpression if language parameter provided
    - Filter items by language field
    - _Requirements: 14.3_
  
  - [ ] 16.4 Format response items
    - Map items to gallery format
    - Include preview (first 100 chars of code)
    - Include shareId, language, spookyScore, ghostsDefeated
    - Include createdAt and viewCount
    - _Requirements: 13.3_
  
  - [ ] 16.5 Implement pagination support
    - Encode LastEvaluatedKey as base64
    - Return as lastKey in response
    - Set hasMore flag
    - _Requirements: 13.6_
  
  - [ ] 16.6 Write unit tests for gallery Lambda
    - Test query with default parameters
    - Test pagination
    - Test language filter
    - _Requirements: 13.1_

- [ ] 17. Deploy backend infrastructure
  - [ ] 17.1 Configure SAM template
    - Define all Lambda functions
    - Set up API Gateway routes
    - Configure DynamoDB table with GSI
    - Set up S3 buckets with lifecycle rules
    - _Requirements: NFR-2, NFR-4_
  
  - [ ] 17.2 Set up IAM roles and policies
    - Create least-privilege policies for each Lambda
    - Grant DynamoDB read/write permissions
    - Grant S3 read/write permissions
    - _Requirements: NFR-4_
  
  - [ ] 17.3 Deploy to AWS
    - Run sam build
    - Run sam deploy --guided
    - Verify all resources created
    - Test API endpoints
    - _Requirements: NFR-2_

---

## Phase 8: Frontend - Code Sharing Integration

- [ ] 18. Implement code sharing UI
  - [ ] 18.1 Create API client service
    - Create services/api.ts
    - Implement shareCode() function
    - Implement loadCode() function
    - Implement fetchGallery() function
    - Handle API errors and retries
    - _Requirements: 11.1, 12.1, 13.1_
  
  - [ ] 18.2 Create ShareButton component
    - Add "Share" button to header
    - Disable for guest users with tooltip
    - Show loading state during API call
    - _Requirements: 11.1_
  
  - [ ] 18.3 Create ShareModal component
    - Display generated share URL
    - Add "Copy to Clipboard" button
    - Show success message on copy
    - Add close button
    - _Requirements: 11.4, 11.5_
  
  - [ ] 18.4 Implement share functionality
    - Collect code, language, score, ghosts defeated
    - Call shareCode API
    - Handle success and error responses
    - Display ShareModal with URL
    - _Requirements: 11.1, 11.2, 11.3, 11.4, 11.6_
  
  - [ ] 18.5 Write integration tests for sharing
    - Test share button click
    - Test API call with mock
    - Test modal display
    - Test clipboard copy
    - _Requirements: 11.1_

- [ ] 19. Implement shared code viewing
  - [ ] 19.1 Create SharedCodeView component
    - Load code from API using shareId from URL
    - Display code in read-only Monaco Editor
    - Show metadata banner (author, score, date)
    - Disable ghost interactions
    - _Requirements: 12.1, 12.2, 12.3_
  
  - [ ] 19.2 Add "Copy to My Editor" functionality
    - Create button in SharedCodeView
    - Copy code to new editable session
    - Navigate to main editor
    - Load code into Monaco
    - _Requirements: 12.4_
  
  - [ ] 19.3 Implement routing for share URLs
    - Set up React Router
    - Add route: /share/:id
    - Render SharedCodeView component
    - Handle invalid shareId (404)
    - _Requirements: 12.1, 12.5_
  
  - [ ] 19.4 Write E2E tests for shared code viewing
    - Test loading shared code
    - Test read-only mode
    - Test copy to editor
    - _Requirements: 12.1_

---

## Phase 9: Gallery Page

- [ ] 20. Implement gallery UI
  - [ ] 20.1 Create GalleryGrid component
    - Display code cards in responsive grid
    - Use CSS Grid or Flexbox
    - Handle loading state
    - Handle empty state
    - _Requirements: 13.1, 13.2_
  
  - [ ] 20.2 Create CodeCard component
    - Display language icon
    - Show code preview (first 3 lines)
    - Display spooky score
    - Show creation timestamp
    - Display ghost defeat count
    - Add hover effect (elevation + shadow)
    - _Requirements: 13.3, 13.4_
  
  - [ ] 20.3 Implement card click navigation
    - Navigate to /share/:id on card click
    - Use React Router Link component
    - _Requirements: 13.5_
  
  - [ ] 20.4 Implement "Load More" pagination
    - Add button at bottom of gallery
    - Fetch next page using lastKey
    - Append new items to existing list
    - Hide button when hasMore is false
    - _Requirements: 13.6_
  
  - [ ] 20.5 Write component tests for gallery
    - Test card rendering
    - Test hover effects
    - Test pagination
    - _Requirements: 13.1_

- [ ] 21. Implement gallery filters and sorting
  - [ ] 21.1 Create GalleryFilters component
    - Add sort dropdown (Latest, Highest Score, Most Errors)
    - Add language filter dropdown
    - Style with Tailwind CSS
    - _Requirements: 14.1, 14.3_
  
  - [ ] 21.2 Implement sort functionality
    - Update API call with sortBy parameter
    - Refetch gallery data on sort change
    - Show loading indicator during refetch
    - _Requirements: 14.2, 14.4_
  
  - [ ] 21.3 Implement language filter
    - Update API call with language parameter
    - Refetch gallery data on filter change
    - Allow "All Languages" option
    - _Requirements: 14.3, 14.4_
  
  - [ ] 21.4 Add gallery route to navigation
    - Create "Gallery" tab in header
    - Set up route: /gallery
    - Render GalleryGrid component
    - _Requirements: 13.1_

---

## Phase 10: Authentication (Guest Mode)

- [ ] 22. Implement guest mode
  - [ ] 22.1 Create auth context or store
    - Track authentication state (guest vs authenticated)
    - Store user info (id, profile picture)
    - Provide login/logout functions
    - _Requirements: 15.1, 15.2, 15.3, 15.4_
  
  - [ ] 22.2 Implement guest user flow
    - Allow immediate editor access without login
    - Save code to localStorage only
    - Disable share button for guests
    - Show tooltip: "Login required to share code"
    - _Requirements: 15.1, 15.2, 15.3_
  
  - [ ] 22.3 Add login button to header
    - Display "Login" button for guests
    - Display user profile for authenticated users
    - _Requirements: 16.1, 16.3_
  
  - [ ] 22.4 Prepare for GitHub OAuth integration (Phase 2)
    - Research GitHub OAuth flow
    - Plan Lambda authorizer implementation
    - Document authentication architecture
    - _Requirements: 16.1, 16.2, 16.4, 16.5_

---

## Phase 11: Layout and Polish

- [ ] 23. Create layout components
  - [ ] 23.1 Create Header component
    - Add HauntIDE logo
    - Add navigation tabs (Editor, Gallery)
    - Add ScoreBoard
    - Add login button
    - Add sound toggle
    - Style with Halloween theme
    - _Requirements: All_
  
  - [ ] 23.2 Create Footer component
    - Add copyright notice
    - Add links (GitHub, Docs)
    - Style minimally
    - _Requirements: All_
  
  - [ ] 23.3 Implement responsive layout
    - Ensure mobile compatibility (read-only)
    - Test on 1280x720 minimum resolution
    - Use Tailwind responsive utilities
    - _Requirements: NFR-5_

- [ ] 24. Add background effects
  - [ ] 24.1 Create Halloween background pattern
    - Add subtle bat and spider web SVG patterns
    - Set opacity to 20%
    - Position behind editor
    - _Requirements: 2.2_
  
  - [ ] 24.2 Optionally add Three.js 3D effects
    - Create 3D floating particles
    - Add subtle fog effect
    - Ensure performance (60 FPS)
    - _Requirements: 2.2, NFR-1_

- [ ] 25. Implement accessibility features
  - [ ] 25.1 Add keyboard navigation
    - Ensure all ghosts are Tab-accessible
    - Support Enter key to trigger ghost click
    - Add focus indicators
    - _Requirements: NFR-3_
  
  - [ ] 25.2 Add ARIA labels
    - Label all interactive elements
    - Add aria-label to ghost tooltips
    - Add screen reader announcements for score updates
    - _Requirements: NFR-3_
  
  - [ ] 25.3 Implement colorblind-friendly error indicators
    - Add pattern (dots, stripes) in addition to color
    - Test with colorblind simulators
    - _Requirements: NFR-3_

---

## Phase 12: Testing and Optimization

- [ ] 26. Write comprehensive tests
  - [ ] 26.1 Increase unit test coverage to 80%
    - Test all services (scoreCalculator, errorAnalyzer, storage)
    - Test all hooks (useErrorDetection, useGhostSpawner, useScore)
    - Test utility functions
    - _Requirements: All_
  
  - [ ] 26.2 Write integration tests
    - Test error detection → ghost spawning flow
    - Test ghost defeat → score update flow
    - Test code save → localStorage persistence
    - Test API calls with mocked responses
    - _Requirements: All_
  
  - [ ] 26.3 Write E2E tests with Playwright
    - Test user can write code and see syntax highlighting
    - Test user can fix error and see ghost disappear
    - Test user can share code and load shared URL
    - Test user can browse gallery and filter by language
    - _Requirements: All_

- [ ] 27. Performance optimization
  - [ ] 27.1 Optimize bundle size
    - Implement code splitting with React.lazy
    - Lazy load Monaco Editor
    - Analyze bundle with webpack-bundle-analyzer
    - Target < 200KB initial bundle (gzipped)
    - _Requirements: NFR-1_
  
  - [ ] 27.2 Optimize animations
    - Use CSS transform and opacity only
    - Implement Intersection Observer for off-screen ghosts
    - Limit concurrent animations to 10
    - Test on low-end devices
    - _Requirements: NFR-1_
  
  - [ ] 27.3 Optimize API calls
    - Implement request caching where appropriate
    - Add loading states to prevent duplicate requests
    - Optimize DynamoDB queries with projection expressions
    - _Requirements: NFR-1_

- [ ] 28. Security hardening
  - [ ] 28.1 Implement XSS prevention
    - Render shared code in sandboxed iframe
    - Set Content-Security-Policy headers
    - Escape all user-generated content
    - _Requirements: NFR-4_
  
  - [ ] 28.2 Configure API rate limiting
    - Set API Gateway throttling (100 req/hour per IP)
    - Add rate limit headers to responses
    - Test rate limiting behavior
    - _Requirements: NFR-4_
  
  - [ ] 28.3 Review IAM permissions
    - Ensure least-privilege access
    - Remove unnecessary permissions
    - Test Lambda functions with restricted roles
    - _Requirements: NFR-4_

---

## Phase 13: Deployment and Monitoring

- [ ] 29. Set up monitoring
  - [ ] 29.1 Configure CloudWatch dashboards
    - Add Lambda metrics (invocations, errors, duration)
    - Add DynamoDB metrics (read/write capacity, throttles)
    - Add API Gateway metrics (requests, latency, errors)
    - Add CloudFront metrics (cache hit rate, requests)
    - _Requirements: NFR-1, NFR-2_
  
  - [ ] 29.2 Set up CloudWatch alarms
    - Lambda error rate > 5%
    - API Gateway 5xx errors > 10 req/min
    - DynamoDB throttling detected
    - _Requirements: NFR-1, NFR-2_
  
  - [ ] 29.3 Implement structured logging
    - Use JSON format for all logs
    - Include timestamp, level, message, context
    - Never log sensitive data (code content, emails)
    - _Requirements: NFR-4_

- [ ] 30. Deploy to production
  - [ ] 30.1 Deploy backend
    - Run sam build
    - Run sam deploy --guided
    - Verify all resources created
    - Test API endpoints
    - _Requirements: NFR-2_
  
  - [ ] 30.2 Deploy frontend
    - Run npm run build
    - Upload to S3 static bucket
    - Invalidate CloudFront cache
    - Test production URL
    - _Requirements: NFR-1, NFR-5_
  
  - [ ] 30.3 Configure custom domain (optional)
    - Register hauntide.dev domain
    - Set up Route 53 hosted zone
    - Configure CloudFront with custom domain
    - Set up SSL certificate with ACM
    - _Requirements: NFR-5_

- [ ] 31. Create documentation
  - [ ] 31.1 Write README.md
    - Add project description
    - Add installation instructions
    - Add development setup guide
    - Add deployment instructions
    - _Requirements: All_
  
  - [ ] 31.2 Write API documentation
    - Document all API endpoints
    - Include request/response examples
    - Document error codes
    - _Requirements: 11.1, 12.1, 13.1_
  
  - [ ] 31.3 Create user guide
    - Explain how to use HauntIDE
    - Explain ghost system
    - Explain scoring system
    - Add screenshots
    - _Requirements: All_

---

## Notes

- All tasks are required for comprehensive implementation
- Each task should be completed and tested before moving to the next
- Refer to requirements.md and design.md for detailed specifications
- Follow coding standards defined in .kiro/steering/coding-standards.md
- Follow commit conventions defined in .kiro/steering/git-commit-convention.md
