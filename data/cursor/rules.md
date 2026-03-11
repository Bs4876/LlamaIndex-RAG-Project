# Next.js & Tailwind Coding Standards

## Project Structure

### Folder Organization
```
src/
├── app/
│   ├── api/
│   ├── (auth)/
│   └── (dashboard)/
├── components/
│   ├── ui/
│   └── features/
├── lib/
├── hooks/
└── types/
```

## Naming Conventions

### Files and Folders
- **Pages**: Use lowercase with hyphens: `user-profile/page.tsx`
- **Components**: PascalCase: `UserCard.tsx`, `NavigationMenu.tsx`
- **Utilities**: camelCase: `formatDate.ts`, `apiClient.ts`
- **Types**: PascalCase with `.types.ts` suffix: `User.types.ts`

### Variables and Functions
- **Constants**: UPPER_SNAKE_CASE: `API_BASE_URL`, `MAX_RETRY_COUNT`
- **Functions**: camelCase: `getUserData()`, `handleSubmit()`
- **React Components**: PascalCase: `<UserProfile />`, `<DataTable />`
- **Hooks**: Prefix with `use`: `useAuth()`, `useLocalStorage()`

## API Routes

### Critical Rule
**All API routes must be documented in Swagger**

### Implementation
```typescript
// app/api/users/route.ts
/**
 * @swagger
 * /api/users:
 *   get:
 *     summary: Retrieve all users
 *     responses:
 *       200:
 *         description: List of users
 */
export async function GET(request: Request) {
  // Implementation
}
```

### API Structure
- Use route handlers in `app/api/` directory
- Implement proper error handling with try-catch
- Return consistent response format:
```typescript
{
  success: boolean,
  data?: any,
  error?: string
}
```

## Tailwind CSS Standards

### Class Organization
Order classes as follows:
1. Layout: `flex`, `grid`, `block`
2. Position: `relative`, `absolute`, `fixed`
3. Spacing: `p-4`, `m-2`, `gap-4`
4. Size: `w-full`, `h-screen`, `max-w-lg`
5. Typography: `text-lg`, `font-bold`
6. Colors: `bg-blue-500`, `text-white`
7. Effects: `shadow-lg`, `rounded-md`
8. States: `hover:bg-blue-600`, `focus:ring-2`

### Example
```tsx
<button className="flex items-center justify-center px-6 py-3 w-full max-w-xs text-sm font-semibold text-white bg-blue-600 rounded-lg shadow-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500">
  Submit
</button>
```

### Custom Configuration
```javascript
// tailwind.config.js
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#3B82F6',
        secondary: '#10B981',
      },
    },
  },
};
```

## Component Best Practices

### Server vs Client Components
- Default to Server Components
- Use `'use client'` only when necessary:
  - Event handlers
  - Browser APIs
  - State management

### Props Interface
```typescript
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
  disabled?: boolean;
}

export const Button = ({ label, onClick, variant = 'primary', disabled = false }: ButtonProps) => {
  return <button onClick={onClick}>{label}</button>;
};
```

## TypeScript Rules

### Strict Mode
- Enable strict mode in `tsconfig.json`
- No implicit `any` types
- Define interfaces for all props and API responses

### Type Definitions
```typescript
// types/User.types.ts
export interface User {
  id: string;
  email: string;
  name: string;
  role: 'admin' | 'user';
  createdAt: Date;
}

export type UserResponse = {
  success: boolean;
  data: User[];
};
```

## Performance Optimization

### Image Optimization
- Always use Next.js `<Image />` component
- Specify width and height
- Use appropriate formats (WebP)

### Code Splitting
- Use dynamic imports for heavy components
```typescript
const HeavyComponent = dynamic(() => import('@/components/HeavyComponent'), {
  loading: () => <Spinner />,
});
```

### Caching
- Implement ISR (Incremental Static Regeneration)
- Use `revalidate` option in fetch requests
- Cache API responses with appropriate TTL

## Testing Requirements

### Unit Tests
- Test all utility functions
- Use Jest and React Testing Library
- Minimum 80% code coverage

### E2E Tests
- Use Playwright for critical user flows
- Test authentication, checkout, and data submission

## Documentation

### Code Comments
- Document complex logic
- Use JSDoc for functions
- Explain "why" not "what"

### README Requirements
- Setup instructions
- Environment variables list
- API documentation link (Swagger)
- Deployment guide
