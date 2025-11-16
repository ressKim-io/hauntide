---
inclusion: always
---

# HauntIDE Coding Standards

This document defines coding standards for the HauntIDE project to ensure code consistency and quality.
Based on Airbnb JavaScript Style Guide, Google TypeScript Style Guide, and AWS Best Practices.

## Frontend (React + TypeScript)

### File and Folder Naming

**Component Files**:
- Use PascalCase
- Extension: `.tsx` (with JSX), `.ts` (logic only)
- ✅ `MonacoEditor.tsx`, `GhostContainer.tsx`
- ❌ `monacoEditor.tsx`, `ghost-container.tsx`

**Hook/Util/Service Files**:
- Use camelCase
- ✅ `useErrorDetection.ts`, `scoreCalculator.ts`
- ❌ `UseErrorDetection.ts`, `ScoreCalculator.ts`

**Folders**:
- Use camelCase (plural allowed)
- ✅ `components/`, `hooks/`, `services/`
- ❌ `Components/`

### TypeScript Rules

**Interface vs Type**:
- Props, State, object structures: use `interface`
- Union types, Utility types: use `type`

**Naming**:
- Interface/Type: PascalCase
- Enum: PascalCase

**Strict Mode**:
- Enable all strict options in `tsconfig.json`
- `any` is absolutely forbidden
- Use `unknown` + type guards if unavoidable

### React Component Rules

**Functional Components Only**:
- No class components
- Use arrow functions or function declarations (be consistent)

**Props Type Definition**:
- Always define Props as separate interface
- Clearly distinguish required/optional

**Component Structure Order**:
1. Import statements
2. Type definitions
3. Constants
4. Component
   - 4.1 Hooks
   - 4.2 Handler functions
   - 4.3 Render logic
5. Exports (if needed)

**Conditional Rendering**:
- Ternary operator for simple cases only
- For complex cases, use variables or early return
- ❌ Nested ternaries (3+ levels)

### Hooks Rules

**Custom Hook Naming**:
- Must start with `use`
- Verb + noun format recommended
- ✅ `useErrorDetection()`, `useGhostSpawner()`

**Dependency Array Management**:
- Never ignore ESLint `exhaustive-deps` warnings
- Missing dependencies cause bugs

**useCallback/useMemo Usage**:
- Functions passed to child components: `useCallback`
- Heavy computations: `useMemo`
- Simple values: don't use (overhead)

### State Management (Zustand)

**Store Naming**:
- Store: `useXxxStore`
- Use selectors (subscribe to only what's needed)

### Styling (Tailwind CSS)

**Class Order**:
1. Layout (display, position)
2. Size (width, height)
3. Spacing (margin, padding)
4. Typography
5. Colors
6. Effects (shadow, opacity)
7. States (hover, focus)

**Conditional Classes**:
- Use `clsx` or `classnames` library

**Custom Colors**:
- Use only colors defined in `tailwind.config.js`
- ❌ Inline styles

### Import Order

1. React related
2. External libraries
3. Internal components
4. Hooks
5. Services/Utils
6. Types
7. Styles/Assets


## Backend (Node.js Lambda)

### File and Function Naming

**Files**:
- Use camelCase
- One Lambda handler per file
- ✅ `lambda/share/index.js`, `lambda/load/index.js`

**Functions**:
- Use camelCase
- Start with verb
- ✅ `validateCodeInput()`, `saveToS3()`

**Constants**:
- Use UPPER_SNAKE_CASE
- ✅ `MAX_CODE_LENGTH`, `DEFAULT_LANGUAGE`

### Lambda Handler Structure

**Standard Template**:
1. Imports
2. Client initialization (outside handler - for reuse)
3. Constants
4. Helper functions
5. Main handler
6. Response helpers

### AWS SDK Rules

**SDK v3 Required**:
- v2 is forbidden, use v3 only (tree-shaking support)
- ✅ `import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';`

**Client Reuse**:
- Initialize clients outside handler (Lambda container reuse)

**Error Handling**:
- Handle AWS SDK errors by type

### Environment Variables

**Naming**:
- Use UPPER_SNAKE_CASE
- Be clear and descriptive
- ✅ `TABLE_NAME`, `CODE_BUCKET`

**Usage**:
- Always provide default or validation

### Logging Rules

**Structured Logging**:
- Use JSON format (for CloudWatch Insights queries)

**Log Levels**:
- ERROR: Failed requests, exceptions
- WARN: Abnormal but handled
- INFO: General information
- DEBUG: Development only (remove in production)

**Sensitive Information**:
- ❌ Never log user emails, API keys
- ✅ Log user IDs only

### Error Handling

**Custom Error Classes**:
- Create ValidationError, NotFoundError, etc.

**try-catch Required**:
- Wrap all async functions in try-catch

### DynamoDB Query Optimization

**Projection Expression**:
- Fetch only needed attributes

**BatchGet/BatchWrite**:
- Use batch operations for multiple items


## Testing Rules

### File Naming

- Component: `MonacoEditor.tsx` → `MonacoEditor.test.tsx`
- ✅ `.test.tsx`, ❌ `.spec.tsx`, ❌ `Test.tsx`

### Test Structure (AAA Pattern)

```typescript
describe('ScoreCalculator', () => {
  it('should award 10 points for defeating a zombie', () => {
    // Arrange (Setup)
    const action = { type: 'defeat_ghost', ghostType: 'zombie' };
    
    // Act (Execute)
    const score = calculateScore(action);
    
    // Assert (Verify)
    expect(score).toBe(10);
  });
});
```

## ESLint and Prettier

### .eslintrc.json

```json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:react-hooks/recommended",
    "prettier"
  ],
  "rules": {
    "@typescript-eslint/no-explicit-any": "error",
    "@typescript-eslint/explicit-function-return-type": "off",
    "react/react-in-jsx-scope": "off",
    "react-hooks/exhaustive-deps": "warn",
    "no-console": ["warn", { "allow": ["error", "warn"] }]
  }
}
```

### .prettierrc

```json
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "arrowParens": "always"
}
```

## Absolutely Forbidden

### Frontend
- ❌ `any` type usage
- ❌ `console.log` in production (warn/error allowed)
- ❌ Inline styles (use Tailwind)
- ❌ Hardcoded URLs/keys (use environment variables)
- ❌ Ignoring dependency array warnings
- ❌ Nested ternary operators (3+ levels)

### Backend
- ❌ AWS SDK v2 usage
- ❌ Logging sensitive information
- ❌ async handlers without try-catch
- ❌ Client initialization inside handler
- ❌ Using environment variables without validation
- ❌ SQL Injection vulnerable queries (DynamoDB is safe but be careful)

## PR Checklist

Before code review:
- [ ] ESLint warnings: 0
- [ ] Prettier applied
- [ ] TypeScript compile errors: 0
- [ ] Unnecessary console.log removed
- [ ] Clear commit messages (feat/fix/docs/refactor)
- [ ] Tests added (if needed)
- [ ] Comments updated (complex logic only)

## References

- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [Google TypeScript Style Guide](https://google.github.io/styleguide/tsguide.html)
- [React Best Practices](https://react.dev/learn)
- [AWS Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
