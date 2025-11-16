# HauntIDE Requirements Document

## Introduction

HauntIDE는 할로윈 테마의 웹 기반 코드 에디터로, 코드 작성 중 발생하는 에러를 귀신 캐릭터로 시각화하여 디버깅을 재밌는 경험으로 만드는 인터랙티브 개발 환경입니다.

**핵심 가치**: "에러는 무섭지 않다. 재밌게 잡으면 된다."

**목표**:
- 코딩 초보자가 에러를 두려워하지 않고 재미있게 디버깅할 수 있도록 돕기
- 게임화(Gamification)를 통해 코딩 학습 동기 부여
- 코드 공유를 통한 학습 커뮤니티 형성

## Glossary

- **HauntIDE System**: 할로윈 테마 웹 기반 코드 에디터 전체 시스템
- **Monaco Editor**: Microsoft의 오픈소스 코드 에디터 엔진 (VS Code 기반)
- **Ghost**: 에러를 시각화하는 귀신 캐릭터 (Zombie, Vampire, Phantom, Spider 등)
- **Spooky Score**: 에러 수정 시 획득하는 게임화된 점수 시스템
- **User**: HauntIDE를 사용하는 개발자 또는 학습자
- **Guest User**: 로그인하지 않고 에디터를 사용하는 사용자
- **Authenticated User**: GitHub OAuth로 로그인한 사용자
- **Share Code**: 코드를 다른 사용자와 공유하기 위한 고유 식별자 (6자리)
- **Gallery**: 공유된 코드 목록을 보여주는 페이지
- **Error Marker**: Monaco Editor에서 에러를 표시하는 시각적 요소
- **Clean Code Streak**: 에러 없이 코딩한 연속 시간

---

## Requirements

### Requirement 1: Code Editor Functionality

**User Story:** As a developer, I want to write and edit code in a web-based editor with syntax highlighting, so that I can code comfortably without installing local tools.

#### Acceptance Criteria

1. WHEN THE User opens HauntIDE, THE HauntIDE System SHALL display a Monaco Editor instance in the center of the viewport within 2 seconds
2. WHEN THE User selects a programming language from the dropdown menu, THE HauntIDE System SHALL activate syntax highlighting and autocomplete for the selected language within 500 milliseconds
3. WHEN THE User types code, THE HauntIDE System SHALL apply real-time syntax highlighting using the Halloween color theme
4. THE HauntIDE System SHALL support JavaScript, TypeScript, Python, HTML, and CSS languages
5. WHEN THE User presses Ctrl+S (or Cmd+S on macOS), THE HauntIDE System SHALL save the current code to localStorage within 100 milliseconds

_Requirements: NFR-1 (Performance)_

---

### Requirement 2: Halloween Theme

**User Story:** As a user, I want the editor to have a spooky Halloween theme, so that coding feels fun and immersive.

#### Acceptance Criteria

1. WHEN THE Monaco Editor loads, THE HauntIDE System SHALL apply the following color palette:
   - Background: #0d0d0d (Spooky Black)
   - Comments: #ff6b35 (Spooky Orange)
   - Keywords: #6a0572 (Spooky Purple)
   - Strings: #39ff14 (Spooky Green)
   - Functions: #8b0000 (Spooky Blood)
2. WHEN THE User views the area outside the editor, THE HauntIDE System SHALL display subtle bat and spider web background patterns with 20% opacity
3. THE HauntIDE System SHALL maintain 60 FPS animation performance for all visual effects on devices with minimum 4GB RAM

_Requirements: NFR-1 (Performance)_

---

### Requirement 3: Auto-Save and Persistence

**User Story:** As a user, I want my code to be automatically saved, so that I don't lose my work when I close the browser.

#### Acceptance Criteria

1. WHEN THE User presses Ctrl+S or Cmd+S, THE HauntIDE System SHALL save the current code and language selection to localStorage
2. WHEN THE User closes and reopens the browser, THE HauntIDE System SHALL restore the last saved code and language selection
3. WHEN THE save operation completes, THE HauntIDE System SHALL display a toast message "👻 코드가 묘지에 안전히 보관되었습니다" in the top-right corner for 2 seconds
4. THE HauntIDE System SHALL complete the save operation within 100 milliseconds

_Requirements: NFR-1 (Performance)_

---

### Requirement 4: Real-Time Error Detection

**User Story:** As a developer, I want to see errors in my code immediately, so that I can fix them quickly.

#### Acceptance Criteria

1. WHEN THE User writes JavaScript or TypeScript code, THE HauntIDE System SHALL detect syntax and type errors in real-time using Monaco's language service
2. WHEN THE HauntIDE System detects an error, THE HauntIDE System SHALL display a red wavy underline on the error line within 200 milliseconds
3. WHEN THE User hovers over an error marker, THE HauntIDE System SHALL display a tooltip with the error message
4. THE HauntIDE System SHALL update error detection within 500 milliseconds after the User stops typing

_Requirements: NFR-1 (Performance)_

---

### Requirement 5: Ghost Spawning System

**User Story:** As a coding learner, I want errors to appear as cute ghost characters, so that debugging feels less intimidating and more fun.

#### Acceptance Criteria

1. WHEN THE HauntIDE System detects an error that persists for more than 1 second, THE HauntIDE System SHALL spawn a ghost character corresponding to the error type
2. WHEN THE error type is SyntaxError, THE HauntIDE System SHALL spawn a Zombie ghost that rises slowly from the bottom of the editor
3. WHEN THE error type is TypeError, THE HauntIDE System SHALL spawn a Vampire ghost that flies in from the left side
4. WHEN THE error type is ReferenceError, THE HauntIDE System SHALL spawn a Phantom ghost that fades in and out repeatedly near the error line
5. WHEN THE error type is RangeError, THE HauntIDE System SHALL spawn a Spider ghost that descends from the top with a web animation
6. WHEN THE error type is not recognized, THE HauntIDE System SHALL spawn a generic Ghost that appears with a shake animation
7. THE HauntIDE System SHALL assign each ghost a unique identifier to prevent duplicate spawning for the same error

_Requirements: NFR-1 (Performance)_

---

### Requirement 6: Ghost Interaction

**User Story:** As a user, I want to interact with ghost characters to understand and fix errors, so that I can learn from my mistakes.

#### Acceptance Criteria

1. WHEN THE User hovers the mouse over a ghost, THE HauntIDE System SHALL scale the ghost to 110% size and display a tooltip with the format "🎃 [Error Type]: [Error Message] - [Line Number]"
2. WHEN THE User clicks on a ghost, THE HauntIDE System SHALL move the cursor to the error line and highlight that line with a yellow background for 2 seconds
3. WHEN THE User fixes the error, THE HauntIDE System SHALL play a defeat animation (ghost shrinks and rotates 360 degrees) and remove the ghost within 500 milliseconds
4. WHEN THE number of active ghosts exceeds 5, THE HauntIDE System SHALL reduce the opacity of the oldest ghosts to 50%
5. THE HauntIDE System SHALL ensure all ghost interactions are keyboard accessible using Tab and Enter keys

_Requirements: NFR-3 (Accessibility)_

---

### Requirement 7: Ghost Sound Effects

**User Story:** As a user, I want to hear spooky sounds when ghosts appear and disappear, so that the experience is more immersive.

#### Acceptance Criteria

1. WHEN THE HauntIDE System spawns a Zombie ghost, THE HauntIDE System SHALL play a growling sound effect
2. WHEN THE HauntIDE System spawns a Vampire ghost, THE HauntIDE System SHALL play a bat wing flapping sound
3. WHEN THE HauntIDE System spawns a Phantom ghost, THE HauntIDE System SHALL play an eerie whisper sound
4. WHEN THE HauntIDE System spawns a Spider ghost, THE HauntIDE System SHALL play a sticky web sound
5. WHEN THE User defeats a ghost, THE HauntIDE System SHALL play a short victory sound effect
6. WHEN THE User clicks the sound toggle button, THE HauntIDE System SHALL mute or unmute all sound effects
7. THE HauntIDE System SHALL keep sounds muted by default until the User explicitly enables them

_Requirements: NFR-3 (Accessibility)_

---

### Requirement 8: Spooky Score System

**User Story:** As a student, I want to earn points by fixing errors, so that coding practice feels like a game and motivates me to improve.

#### Acceptance Criteria

1. WHEN THE User defeats a Zombie ghost (SyntaxError), THE HauntIDE System SHALL award 10 points
2. WHEN THE User defeats a Vampire ghost (TypeError), THE HauntIDE System SHALL award 15 points
3. WHEN THE User defeats a Phantom ghost (ReferenceError), THE HauntIDE System SHALL award 20 points
4. WHEN THE User defeats a Spider ghost (RangeError), THE HauntIDE System SHALL award 25 points
5. WHEN THE User codes without errors for 5 consecutive minutes, THE HauntIDE System SHALL award a "Clean Code Candy" bonus of 50 points
6. WHEN THE User earns points, THE HauntIDE System SHALL display a "+XX points" animation in the top-right scoreboard that fades out after 1 second
7. THE HauntIDE System SHALL persist the total score in localStorage

_Requirements: NFR-1 (Performance)_

---

### Requirement 9: Level and Title System

**User Story:** As a user, I want to unlock titles as I earn points, so that I can see my progress and feel accomplished.

#### Acceptance Criteria

1. WHEN THE User's total score reaches 0 points, THE HauntIDE System SHALL assign the title "겁쟁이 코더 🐣"
2. WHEN THE User's total score reaches 100 points, THE HauntIDE System SHALL assign the title "견습 유령 사냥꾼 👻"
3. WHEN THE User's total score reaches 500 points, THE HauntIDE System SHALL assign the title "숙련된 퇴마사 🔥"
4. WHEN THE User's total score reaches 1000 points, THE HauntIDE System SHALL assign the title "전설의 헌터 ⚔️"
5. WHEN THE User's total score reaches 2000 points, THE HauntIDE System SHALL assign the title "어둠의 지배자 👑"
6. WHEN THE User levels up, THE HauntIDE System SHALL display a full-screen celebration animation with the new title for 3 seconds
7. WHEN THE User reaches level 3 (500 points), THE HauntIDE System SHALL unlock a purple fog visual effect in the editor background

_Requirements: NFR-1 (Performance)_

---

### Requirement 10: Statistics Dashboard

**User Story:** As a bootcamp student, I want to see statistics about my coding progress, so that I can track my improvement over time.

#### Acceptance Criteria

1. WHEN THE User clicks the statistics button (📊), THE HauntIDE System SHALL display a modal with the following information within 300 milliseconds:
   - Total ghosts defeated (categorized by type)
   - Most frequently encountered error type
   - Total coding time in hours and minutes
   - Longest clean code streak in minutes
   - Scores for today, this week, and all time
2. THE HauntIDE System SHALL persist all statistics data in localStorage
3. THE HauntIDE System SHALL update statistics in real-time as the User defeats ghosts

_Requirements: NFR-1 (Performance)_

---

### Requirement 11: Code Sharing Creation

**User Story:** As an instructor, I want to share my example code with students easily, so that they can learn from my examples.

#### Acceptance Criteria

1. WHEN THE Authenticated User clicks the "Share" button, THE HauntIDE System SHALL create a share object containing:
   - Code content
   - Selected language
   - Current Spooky Score
   - Timestamp
2. WHEN THE share object is created, THE HauntIDE System SHALL invoke the API Gateway endpoint POST /api/v1/share
3. WHEN THE API responds successfully, THE HauntIDE System SHALL generate a unique 6-character share code (e.g., "abc123")
4. WHEN THE share code is generated, THE HauntIDE System SHALL display a modal with the URL "https://hauntide.dev/share/abc123" and a copy-to-clipboard button
5. WHEN THE User clicks the copy button, THE HauntIDE System SHALL copy the URL to the clipboard and show a confirmation message
6. THE HauntIDE System SHALL complete the entire sharing process within 1 second

_Requirements: FR-6.2 (Authentication), NFR-1 (Performance), NFR-4 (Security)_

---

### Requirement 12: Code Sharing Load

**User Story:** As a student, I want to view shared code from my instructor, so that I can learn from examples.

#### Acceptance Criteria

1. WHEN THE User visits a share URL (e.g., https://hauntide.dev/share/abc123), THE HauntIDE System SHALL load the shared code in read-only mode
2. WHEN THE shared code contains errors, THE HauntIDE System SHALL display ghost animations but disable click interactions
3. WHEN THE shared code loads, THE HauntIDE System SHALL display metadata at the top: "원작자의 Spooky Score: XXX점 | 작성일: YYYY-MM-DD"
4. WHEN THE User clicks the "Copy to My Editor" button, THE HauntIDE System SHALL copy the code to a new editable session
5. THE HauntIDE System SHALL load shared code within 1 second

_Requirements: NFR-1 (Performance), NFR-4 (Security)_

---

### Requirement 13: Gallery Page

**User Story:** As a user, I want to browse recently shared code, so that I can discover interesting examples from the community.

#### Acceptance Criteria

1. WHEN THE User clicks the "Gallery" tab, THE HauntIDE System SHALL display a grid of code cards showing the 20 most recent shares
2. WHEN THE gallery loads, THE HauntIDE System SHALL invoke the API Gateway endpoint GET /api/v1/gallery
3. WHEN THE HauntIDE System displays each card, THE HauntIDE System SHALL include:
   - Programming language icon
   - First 3 lines of code preview
   - Spooky Score
   - Creation timestamp
   - Number of ghosts defeated
4. WHEN THE User hovers over a card, THE HauntIDE System SHALL elevate the card with a shadow effect
5. WHEN THE User clicks a card, THE HauntIDE System SHALL navigate to the shared code page
6. WHEN THE User scrolls to the bottom of the gallery, THE HauntIDE System SHALL display a "Load More" button to fetch the next 20 items

_Requirements: NFR-1 (Performance)_

---

### Requirement 14: Gallery Filtering and Sorting

**User Story:** As a user, I want to filter and sort gallery items, so that I can find relevant code examples quickly.

#### Acceptance Criteria

1. WHEN THE User clicks the sort dropdown, THE HauntIDE System SHALL display options: "Latest", "Highest Score", "Most Errors"
2. WHEN THE User selects a sort option, THE HauntIDE System SHALL re-fetch gallery data with the sortBy query parameter
3. WHEN THE User selects a language filter, THE HauntIDE System SHALL display only code written in that language
4. THE HauntIDE System SHALL update the gallery within 500 milliseconds after filter or sort changes

_Requirements: NFR-1 (Performance)_

---

### Requirement 15: Guest Mode

**User Story:** As a first-time visitor, I want to use the editor immediately without signing up, so that I can try the tool before committing.

#### Acceptance Criteria

1. WHEN THE User first visits HauntIDE, THE HauntIDE System SHALL allow immediate access to the editor without requiring login
2. WHEN THE Guest User writes code, THE HauntIDE System SHALL save it to localStorage only
3. WHEN THE Guest User attempts to share code, THE HauntIDE System SHALL disable the share button and display a tooltip: "Login required to share code"
4. THE HauntIDE System SHALL display all other features (ghosts, scoring, statistics) to Guest Users

_Requirements: NFR-3 (Accessibility)_

---

### Requirement 16: GitHub OAuth Login

**User Story:** As a user, I want to log in with my GitHub account, so that I can save my progress and share code.

#### Acceptance Criteria

1. WHEN THE User clicks the "Login" button, THE HauntIDE System SHALL display a GitHub OAuth login modal
2. WHEN THE User completes GitHub authentication, THE HauntIDE System SHALL store the user ID and profile picture
3. WHEN THE Authenticated User is logged in, THE HauntIDE System SHALL display the user's profile picture and username in the top-right corner
4. WHEN THE Authenticated User saves code, THE HauntIDE System SHALL save it to both localStorage and S3
5. THE HauntIDE System SHALL complete the login flow within 3 seconds

_Requirements: NFR-1 (Performance), NFR-4 (Security)_

---

## Non-Functional Requirements

### NFR-1: Performance

1. THE HauntIDE System SHALL become interactive within 2 seconds after page load
2. THE HauntIDE System SHALL maintain 60 FPS for ghost animations on devices with minimum 4GB RAM
3. THE HauntIDE System SHALL respond to user typing with less than 50 milliseconds input lag
4. THE HauntIDE System SHALL complete code sharing API calls within 1 second

### NFR-2: Scalability

1. THE HauntIDE System SHALL support 1,000 concurrent users
2. THE HauntIDE System SHALL handle 10,000 shared code items in S3 and CloudFront
3. THE HauntIDE System SHALL use DynamoDB on-demand mode to handle traffic spikes

### NFR-3: Accessibility

1. THE HauntIDE System SHALL make all ghost interactions navigable via keyboard (Tab + Enter)
2. THE HauntIDE System SHALL include ARIA labels for error hints
3. THE HauntIDE System SHALL keep sounds muted by default and require explicit user activation
4. THE HauntIDE System SHALL display error lines with both color and pattern indicators for colorblind users

### NFR-4: Security

1. THE HauntIDE System SHALL render shared code in a sandboxed iframe to prevent XSS attacks
2. THE HauntIDE System SHALL limit API Gateway requests to 100 per hour per IP address
3. THE HauntIDE System SHALL grant Lambda functions minimum required IAM permissions only
4. THE HauntIDE System SHALL escape all special characters in user input

### NFR-5: Compatibility

1. THE HauntIDE System SHALL support Chrome 90+, Firefox 88+, Safari 14+, and Edge 90+
2. THE HauntIDE System SHALL require minimum screen resolution of 1280x720
3. THE HauntIDE System SHALL support mobile browsers in read-only mode (editing recommended on desktop)

---

## Out of Scope (MVP)

The following features are excluded from the initial MVP and planned for future phases:

- Real-time collaborative editing (Phase 2)
- AI mentor functionality (Phase 2)
- Custom theme marketplace (Phase 3)
- Native mobile applications (Web-first approach)
- Video tutorial integration (Phase 3)
- Social media integration (Phase 2)

---

## User Stories Summary

**US-1**: As a coding beginner, I want cute ghosts to appear when I make errors, so that debugging feels less scary and more fun.

**US-2**: As a student, I want to earn points by fixing errors like a game, so that coding practice is motivating.

**US-3**: As an instructor, I want to easily share my example code with students, so that they can learn from it.

**US-4**: As a developer, I want to code in a fun themed editor, so that I can take a creative break.

**US-5**: As a bootcamp student, I want to see statistics on how many errors I've fixed, so that I can feel my growth.
