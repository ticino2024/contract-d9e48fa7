# Service Contract: Modern Blog Platform

**Version:** 1.0.0  
**Date:** 2025-10-17  
**Status:** Draft

---

## 1. Service Overview

### 1.1 Service Name
**BlogHub** - A Modern Content Management and Publishing Platform

### 1.2 Service Description
BlogHub is a full-featured blog platform that enables users to create, manage, and publish content with rich text editing capabilities, user authentication, commenting system, and content discovery features. The platform provides a modern, responsive user interface with robust backend services built on FastAPI and PostgreSQL.

### 1.3 Business Objectives
- Provide a secure, scalable platform for content creators to publish and manage blog posts
- Enable user engagement through comments, likes, and social sharing
- Offer rich text editing with media support (images, videos, code snippets)
- Implement role-based access control (Admin, Author, Reader)
- Support content discovery through tags, categories, and search functionality
- Deliver high-performance content delivery with caching strategies

### 1.4 Target Audience
- **Content Creators**: Bloggers, writers, and journalists seeking a modern publishing platform
- **Readers**: Users looking to discover and engage with quality content
- **Organizations**: Companies and teams needing internal or public blog capabilities

### 1.5 Key Features
- User authentication and authorization (JWT-based)
- Rich text blog post creation and editing
- Comment system with moderation capabilities
- Tag and category-based organization
- Full-text search functionality
- User profiles with bio and avatar
- Post drafts and scheduled publishing
- Content analytics (views, likes, comments count)
- Responsive design for mobile and desktop
- RESTful API for third-party integrations

---

## 2. System Architecture

### 2.1 High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Web[Web Application<br/>React + TypeScript]
        Mobile[Mobile/Responsive Views]
    end
    
    subgraph "API Gateway Layer"
        NGINX[NGINX Reverse Proxy<br/>Load Balancer]
    end
    
    subgraph "Application Layer"
        API[FastAPI Backend<br/>Python 3.11+]
        Auth[Authentication Service<br/>JWT + OAuth2]
        Cache[Redis Cache<br/>Session & Data]
    end
    
    subgraph "Data Layer"
        DB[(PostgreSQL 15<br/>Primary Database)]
        S3[Object Storage<br/>Media Files]
        Search[Elasticsearch<br/>Full-text Search]
    end
    
    subgraph "Background Services"
        Worker[Celery Workers<br/>Async Tasks]
        Queue[Redis Queue<br/>Task Queue]
    end
    
    Web --> NGINX
    Mobile --> NGINX
    NGINX --> API
    API --> Auth
    API --> Cache
    API --> DB
    API --> S3
    API --> Search
    API --> Queue
    Queue --> Worker
    Worker --> DB
    Worker --> S3
```

### 2.2 Component Breakdown

#### Frontend Component
- **Technology**: React 18+ with TypeScript
- **State Management**: Redux Toolkit + RTK Query
- **UI Framework**: Tailwind CSS + shadcn/ui components
- **Rich Text Editor**: Tiptap or Slate.js
- **Routing**: React Router v6
- **Build Tool**: Vite

#### Backend Component
- **API Framework**: FastAPI 0.104+
- **ORM**: SQLAlchemy 2.0+ with Alembic migrations
- **Authentication**: Python-JOSE (JWT) + Passlib (password hashing)
- **Validation**: Pydantic v2
- **ASGI Server**: Uvicorn with Gunicorn workers
- **Task Queue**: Celery with Redis broker

#### Database Component
- **Primary Database**: PostgreSQL 15+
- **Cache Layer**: Redis 7+
- **Search Engine**: Elasticsearch 8+ (optional, can start with PostgreSQL FTS)
- **Object Storage**: AWS S3 or MinIO for media files

### 2.3 Technology Stack

| Layer | Technology | Version | Purpose |
|-------|-----------|---------|---------|
| Frontend | React | 18.2+ | UI Framework |
| Frontend | TypeScript | 5.0+ | Type Safety |
| Frontend | Redux Toolkit | 2.0+ | State Management |
| Frontend | Tailwind CSS | 3.3+ | Styling |
| Backend | FastAPI | 0.104+ | API Framework |
| Backend | Python | 3.11+ | Runtime |
| Backend | SQLAlchemy | 2.0+ | ORM |
| Backend | Pydantic | 2.0+ | Validation |
| Database | PostgreSQL | 15+ | Primary Data Store |
| Cache | Redis | 7+ | Caching & Sessions |
| Queue | Celery | 5.3+ | Background Tasks |
| Server | Uvicorn | 0.24+ | ASGI Server |
| Proxy | NGINX | 1.24+ | Reverse Proxy |

### 2.4 Infrastructure Requirements

**Development Environment:**
- CPU: 4 cores minimum
- RAM: 8GB minimum
- Storage: 20GB SSD

**Production Environment (Initial):**
- Application Server: 4 vCPU, 16GB RAM
- Database Server: 4 vCPU, 16GB RAM, 100GB SSD
- Redis Server: 2 vCPU, 4GB RAM
- Load Balancer: 2 vCPU, 4GB RAM

---

## 3. Frontend Specifications

### 3.1 UI/UX Requirements

**Design Principles:**
- Clean, modern, and minimalist design
- Mobile-first responsive design
- Accessibility compliance (WCAG 2.1 AA)
- Fast page loads (<2s initial load)
- Smooth animations and transitions
- Dark mode support

### 3.2 Page Structure and Routes

| Route | Component | Access | Description |
|-------|-----------|--------|-------------|
| `/` | Home | Public | Landing page with featured posts |
| `/posts` | PostList | Public | Browse all published posts |
| `/posts/:slug` | PostDetail | Public | View single post with comments |
| `/posts/new` | PostEditor | Authenticated | Create new post |
| `/posts/:id/edit` | PostEditor | Author/Admin | Edit existing post |
| `/login` | Login | Public | User login |
| `/register` | Register | Public | User registration |
| `/profile/:username` | UserProfile | Public | View user profile and posts |
| `/profile/edit` | ProfileEdit | Authenticated | Edit own profile |
| `/dashboard` | Dashboard | Authenticated | User dashboard with analytics |
| `/admin` | AdminPanel | Admin | Administrative functions |
| `/search` | SearchResults | Public | Search results page |
| `/tags/:tag` | TagPosts | Public | Posts filtered by tag |
| `/categories/:category` | CategoryPosts | Public | Posts filtered by category |

### 3.3 Component Hierarchy

```
App
├── Layout
│   ├── Header
│   │   ├── Logo
│   │   ├── Navigation
│   │   ├── SearchBar
│   │   └── UserMenu
│   ├── Sidebar (optional)
│   └── Footer
├── Pages
│   ├── Home
│   │   ├── Hero
│   │   ├── FeaturedPosts
│   │   └── RecentPosts
│   ├── PostList
│   │   ├── PostCard (multiple)
│   │   ├── Pagination
│   │   └── FilterBar
│   ├── PostDetail
│   │   ├── PostHeader
│   │   ├── PostContent
│   │   ├── PostMeta
│   │   ├── AuthorCard
│   │   ├── CommentSection
│   │   │   ├── CommentForm
│   │   │   └── CommentList
│   │   └── RelatedPosts
│   ├── PostEditor
│   │   ├── RichTextEditor
│   │   ├── PostSettings
│   │   ├── TagInput
│   │   └── PublishControls
│   ├── UserProfile
│   │   ├── ProfileHeader
│   │   ├── UserStats
│   │   └── UserPosts
│   └── Dashboard
│       ├── StatsOverview
│       ├── RecentActivity
│       └── DraftsList
└── Common Components
    ├── Button
    ├── Input
    ├── Modal
    ├── Dropdown
    ├── Toast
    ├── LoadingSpinner
    └── ErrorBoundary
```

### 3.4 State Management

**Redux Store Structure:**
```typescript
{
  auth: {
    user: User | null,
    token: string | null,
    isAuthenticated: boolean,
    loading: boolean
  },
  posts: {
    list: Post[],
    detail: Post | null,
    loading: boolean,
    error: string | null,
    pagination: {
      page: number,
      pageSize: number,
      total: number
    }
  },
  comments: {
    byPostId: { [postId: string]: Comment[] },
    loading: boolean
  },
  ui: {
    theme: 'light' | 'dark',
    sidebarOpen: boolean,
    modalOpen: boolean
  }
}
```

### 3.5 API Integration Patterns

**RTK Query API Definition:**
- Use RTK Query for all API calls
- Implement automatic refetching on mutations
- Cache management with tags
- Optimistic updates for comments and likes
- Error handling with toast notifications
- Retry logic for failed requests

---

## 4. Backend Specifications

### 4.1 API Architecture

**Design Patterns:**
- RESTful API design
- Repository pattern for data access
- Service layer for business logic
- Dependency injection for testability
- Middleware for cross-cutting concerns

**Project Structure:**
```
backend/
├── app/
│   ├── main.py                 # FastAPI application
│   ├── config.py               # Configuration
│   ├── dependencies.py         # Shared dependencies
│   ├── api/
│   │   ├── v1/
│   │   │   ├── endpoints/
│   │   │   │   ├── auth.py
│   │   │   │   ├── posts.py
│   │   │   │   ├── comments.py
│   │   │   │   ├── users.py
│   │   │   │   └── tags.py
│   │   │   └── api.py         # API router
│   ├── core/
│   │   ├── security.py        # Auth & security utils
│   │   ├── config.py          # Settings
│   │   └── exceptions.py      # Custom exceptions
│   ├── models/
│   │   ├── user.py
│   │   ├── post.py
│   │   ├── comment.py
│   │   ├── tag.py
│   │   └── category.py
│   ├── schemas/
│   │   ├── user.py
│   │   ├── post.py
│   │   ├── comment.py
│   │   └── token.py
│   ├── crud/
│   │   ├── base.py
│   │   ├── user.py
│   │   ├── post.py
│   │   └── comment.py
│   ├── services/
│   │   ├── email.py
│   │   ├── storage.py
│   │   └── search.py
│   └── db/
│       ├── session.py
│       └── base.py
├── alembic/                   # Database migrations
├── tests/
├── requirements.txt
└── .env.example
```

### 4.2 Authentication & Authorization

**Strategy:**
- JWT-based authentication
- OAuth2 password flow
- Refresh token mechanism
- Role-based access control (RBAC)

**Roles:**
- `reader`: Can read posts, create comments
- `author`: Can create and edit own posts
- `admin`: Full access to all resources

**Security Measures:**
- Password hashing with bcrypt
- Token expiration (access: 30min, refresh: 7 days)
- CORS configuration
- Rate limiting on authentication endpoints
- HTTPS only in production
- SQL injection prevention via ORM
- XSS protection via input sanitization

### 4.3 Database Schema Design

See Section 6 for detailed data models.

### 4.4 Caching Strategy

**Redis Cache Usage:**
- Session storage
- Frequently accessed posts (TTL: 5 minutes)
- User profile data (TTL: 10 minutes)
- Tag and category lists (TTL: 1 hour)
- API rate limiting counters

**Cache Invalidation:**
- Invalidate on create/update/delete operations
- Use cache tags for grouped invalidation
- Implement cache-aside pattern

### 4.5 Background Jobs

**Celery Tasks:**
- Send email notifications (new comment, post published)
- Generate post thumbnails and optimize images
- Update post view counts (batch updates)
- Clean up expired tokens
- Generate analytics reports
- Search index synchronization

---

## 5. Agent Specifications

### 5.1 Agent Purpose

**Content Assistant Agent:**
An AI-powered assistant to help users with content creation, editing suggestions, and tag recommendations.

### 5.2 Capabilities

- **Content Suggestions**: Provide writing tips and improvements
- **SEO Optimization**: Suggest titles, meta descriptions, and keywords
- **Tag Recommendations**: Auto-suggest relevant tags based on content
- **Grammar Check**: Identify and suggest grammar corrections
- **Readability Analysis**: Assess content readability and suggest improvements

### 5.3 Integration Points

- Integrated into post editor as sidebar panel
- API endpoint: `POST /api/v1/agent/assist`
- WebSocket connection for real-time suggestions
- Context-aware based on current draft content

### 5.4 Technical Implementation

**Framework**: LangChain or direct OpenAI API integration

**Tools:**
- Text analysis tool
- SEO scoring tool
- Tag extraction tool
- Grammar checking tool

*Note: Agent implementation is optional for MVP and can be added in Phase 2.*

---

## 6. Data Models

### 6.1 User Entity

```python
class User:
    id: UUID (PK)
    username: str (unique, indexed)
    email: str (unique, indexed)
    hashed_password: str
    full_name: str (optional)
    bio: str (optional, max 500 chars)
    avatar_url: str (optional)
    role: Enum['reader', 'author', 'admin'] (default: 'reader')
    is_active: bool (default: True)
    is_verified: bool (default: False)
    created_at: datetime
    updated_at: datetime
    last_login: datetime (optional)
    
    # Relationships
    posts: List[Post]
    comments: List[Comment]
    liked_posts: List[Post] (many-to-many)
```

**Validation Rules:**
- username: 3-30 chars, alphanumeric + underscore
- email: valid email format
- password: min 8 chars, 1 uppercase, 1 lowercase, 1 number
- bio: max 500 characters

**Indexes:**
- username (unique)
- email (unique)
- created_at
- role

### 6.2 Post Entity

```python
class Post:
    id: UUID (PK)
    title: str (max 200 chars)
    slug: str (unique, indexed)
    content: text
    excerpt: str (optional, max 300 chars)
    featured_image: str (optional, URL)
    author_id: UUID (FK -> User.id)
    status: Enum['draft', 'published', 'archived'] (default: 'draft')
    published_at: datetime (optional)
    view_count: int (default: 0)
    like_count: int (default: 0)
    comment_count: int (default: 0)
    reading_time: int (minutes, calculated)
    is_featured: bool (default: False)
    allow_comments: bool (default: True)
    created_at: datetime
    updated_at: datetime
    
    # Relationships
    author: User
    comments: List[Comment]
    tags: List[Tag] (many-to-many)
    categories: List[Category] (many-to-many)
    liked_by: List[User] (many-to-many)
```

**Validation Rules:**
- title: 10-200 characters
- slug: auto-generated from title, unique, URL-safe
- content: min 100 characters
- excerpt: max 300 characters
- status: must be one of defined enum values

**Indexes:**
- slug (unique)
- author_id
- status
- published_at
- created_at
- is_featured
- Composite: (status, published_at) for published posts query

### 6.3 Comment Entity

```python
class Comment:
    id: UUID (PK)
    content: text (max 1000 chars)
    post_id: UUID (FK -> Post.id)
    author_id: UUID (FK -> User.id)
    parent_id: UUID (FK -> Comment.id, optional, for nested comments)
    is_approved: bool (default: True)
    is_edited: bool (default: False)
    created_at: datetime
    updated_at: datetime
    
    # Relationships
    post: Post
    author: User
    parent: Comment (optional)
    replies: List[Comment]
```

**Validation Rules:**
- content: 1-1000 characters
- Cannot comment on archived posts
- Must be authenticated to comment

**Indexes:**
- post_id
- author_id
- parent_id
- created_at
- Composite: (post_id, created_at)

### 6.4 Tag Entity

```python
class Tag:
    id: UUID (PK)
    name: str (unique, max 50 chars)
    slug: str (unique, indexed)
    description: str (optional, max 200 chars)
    post_count: int (default: 0)
    created_at: datetime
    
    # Relationships
    posts: List[Post] (many-to-many)
```

**Validation Rules:**
- name: 2-50 characters, unique (case-insensitive)
- slug: auto-generated, URL-safe

**Indexes:**
- name (unique)
- slug (unique)
- post_count

### 6.5 Category Entity

```python
class Category:
    id: UUID (PK)
    name: str (unique, max 100 chars)
    slug: str (unique, indexed)
    description: str (optional, max 500 chars)
    parent_id: UUID (FK -> Category.id, optional)
    post_count: int (default: 0)
    created_at: datetime
    
    # Relationships
    posts: List[Post] (many-to-many)
    parent: Category (optional)
    children: List[Category]
```

**Validation Rules:**
- name: 3-100 characters, unique
- slug: auto-generated, URL-safe
- Cannot be parent of itself
- Max 2 levels of nesting

**Indexes:**
- name (unique)
- slug (unique)
- parent_id
- post_count

### 6.6 PostLike Entity (Junction Table)

```python
class PostLike:
    id: UUID (PK)
    post_id: UUID (FK -> Post.id)
    user_id: UUID (FK -> User.id)
    created_at: datetime
    
    # Composite unique constraint on (post_id, user_id)
```

**Indexes:**
- Composite unique: (post_id, user_id)
- post_id
- user_id

### 6.7 Entity Relationship Diagram

```mermaid
erDiagram
    USER ||--o{ POST : creates
    USER ||--o{ COMMENT : writes
    USER }o--o{ POST : likes
    POST ||--o{ COMMENT : has
    POST }o--o{ TAG : tagged_with
    POST }o--o{ CATEGORY : belongs_to
    COMMENT ||--o{ COMMENT : replies_to
    CATEGORY ||--o{ CATEGORY : parent_of
    
    USER {
        uuid id PK
        string username UK
        string email UK
        string hashed_password
        string full_name
        string bio
        string avatar_url
        enum role
        bool is_active
        bool is_verified
        datetime created_at
        datetime updated_at
        datetime last_login
    }
    
    POST {
        uuid id PK
        string title
        string slug UK
        text content
        string excerpt
        string featured_image
        uuid author_id FK
        enum status
        datetime published_at
        int view_count
        int like_count
        int comment_count
        int reading_time
        bool is_featured
        bool allow_comments
        datetime created_at
        datetime updated_at
    }
    
    COMMENT {
        uuid id PK
        text content
        uuid post_id FK
        uuid author_id FK
        uuid parent_id FK
        bool is_approved
        bool is_edited
        datetime created_at
        datetime updated_at
    }
    
    TAG {
        uuid id PK
        string name UK
        string slug UK
        string description
        int post_count
        datetime created_at
    }
    
    CATEGORY {
        uuid id PK
        string name UK
        string slug UK
        string description
        uuid parent_id FK
        int post_count
        datetime created_at
    }
```

---

## 7. API Specifications

### 7.1 Authentication Endpoints

#### POST /api/v1/auth/register
**Description**: Register a new user account

**Request Body:**
```json
{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "SecurePass123",
  "full_name": "John Doe"
}
```

**Response (201 Created):**
```json
{
  "id": "uuid",
  "username": "johndoe",
  "email": "john@example.com",
  "full_name": "John Doe",
  "role": "reader",
  "created_at": "2025-10-17T10:00:00Z"
}
```

**Error Responses:**
- 400: Invalid input data
- 409: Username or email already exists

---

#### POST /api/v1/auth/login
**Description**: Authenticate user and obtain JWT tokens

**Request Body:**
```json
{
  "username": "johndoe",
  "password": "SecurePass123"
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGc...",
  "refresh_token": "eyJhbGc...",
  "token_type": "bearer",
  "expires_in": 1800
}
```

**Error Responses:**
- 401: Invalid credentials
- 403: Account not active

---

#### POST /api/v1/auth/refresh
**Description**: Refresh access token using refresh token

**Request Body:**
```json
{
  "refresh_token": "eyJhbGc..."
}
```

**Response (200 OK):**
```json
{
  "access_token": "eyJhbGc...",
  "token_type": "bearer",
  "expires_in": 1800
}
```

---

#### POST /api/v1/auth/logout
**Description**: Invalidate refresh token

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (200 OK):**
```json
{
  "message": "Successfully logged out"
}
```

---

### 7.2 User Endpoints

#### GET /api/v1/users/me
**Description**: Get current user profile

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (200 OK):**
```json
{
  "id": "uuid",
  "username": "johndoe",
  "email": "john@example.com",
  "full_name": "John Doe",
  "bio": "Software developer and blogger",
  "avatar_url": "https://...",
  "role": "author",
  "created_at": "2025-10-17T10:00:00Z"
}
```

---

#### PUT /api/v1/users/me
**Description**: Update current user profile

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "full_name": "John Doe Updated",
  "bio": "Updated bio",
  "avatar_url": "https://..."
}
```

**Response (200 OK):**
```json
{
  "id": "uuid",
  "username": "johndoe",
  "email": "john@example.com",
  "full_name": "John Doe Updated",
  "bio": "Updated bio",
  "avatar_url": "https://...",
  "role": "author",
  "updated_at": "2025-10-17T11:00:00Z"
}
```

---

#### GET /api/v1/users/{username}
**Description**: Get user profile by username (public)

**Response (200 OK):**
```json
{
  "username": "johndoe",
  "full_name": "John Doe",
  "bio": "Software developer and blogger",
  "avatar_url": "https://...",
  "post_count": 25,
  "created_at": "2025-10-17T10:00:00Z"
}
```

---

### 7.3 Post Endpoints

#### GET /api/v1/posts
**Description**: Get paginated list of published posts

**Query Parameters:**
- `page` (int, default: 1): Page number
- `page_size` (int, default: 20, max: 100): Items per page
- `tag` (string, optional): Filter by tag slug
- `category` (string, optional): Filter by category slug
- `author` (string, optional): Filter by author username
- `search` (string, optional): Full-text search query
- `sort` (string, optional): Sort by (latest, popular, trending)

**Response (200 OK):**
```json
{
  "items": [
    {
      "id": "uuid",
      "title": "Getting Started with FastAPI",
      "slug": "getting-started-with-fastapi",
      "excerpt": "Learn how to build modern APIs...",
      "featured_image": "https://...",
      "author": {
        "username": "johndoe",
        "full_name": "John Doe",
        "avatar_url": "https://..."
      },
      "tags": ["python", "fastapi", "tutorial"],
      "categories": ["Programming"],
      "published_at": "2025-10-15T10:00:00Z",
      "reading_time": 8,
      "view_count": 1234,
      "like_count": 56,
      "comment_count": 12
    }
  ],
  "total": 150,
  "page": 1,
  "page_size": 20,
  "pages": 8
}
```

---

#### GET /api/v1/posts/{slug}
**Description**: Get single post by slug

**Response (200 OK):**
```json
{
  "id": "uuid",
  "title": "Getting Started with FastAPI",
  "slug": "getting-started-with-fastapi",
  "content": "Full markdown content...",
  "excerpt": "Learn how to build modern APIs...",
  "featured_image": "https://...",
  "author": {
    "id": "uuid",
    "username": "johndoe",
    "full_name": "John Doe",
    "avatar_url": "https://...",
    "bio": "Software developer"
  },
  "tags": [
    {"id": "uuid", "name": "Python", "slug": "python"},
    {"id": "uuid", "name": "FastAPI", "slug": "fastapi"}
  ],
  "categories": [
    {"id": "uuid", "name": "Programming", "slug": "programming"}
  ],
  "status": "published",
  "published_at": "2025-10-15T10:00:00Z",
  "reading_time": 8,
  "view_count": 1234,
  "like_count": 56,
  "comment_count": 12,
  "is_liked": false,
  "created_at": "2025-10-15T09:00:00Z",
  "updated_at": "2025-10-15T10:00:00Z"
}
```

**Error Responses:**
- 404: Post not found

---

#### POST /api/v1/posts
**Description**: Create a new post (requires authentication)

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "title": "Getting Started with FastAPI",
  "content": "Full markdown content...",
  "excerpt": "Learn how to build modern APIs...",
  "featured_image": "https://...",
  "tags": ["python", "fastapi"],
  "categories": ["programming"],
  "status": "draft",
  "allow_comments": true
}
```

**Response (201 Created):**
```json
{
  "id": "uuid",
  "title": "Getting Started with FastAPI",
  "slug": "getting-started-with-fastapi",
  "status": "draft",
  "created_at": "2025-10-17T10:00:00Z"
}
```

**Error Responses:**
- 400: Invalid input data
- 401: Unauthorized
- 403: Insufficient permissions (not an author)

---

#### PUT /api/v1/posts/{post_id}
**Description**: Update existing post

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "title": "Updated Title",
  "content": "Updated content...",
  "status": "published",
  "tags": ["python", "fastapi", "tutorial"],
  "categories": ["programming"]
}
```

**Response (200 OK):**
```json
{
  "id": "uuid",
  "title": "Updated Title",
  "slug": "updated-title",
  "status": "published",
  "published_at": "2025-10-17T11:00:00Z",
  "updated_at": "2025-10-17T11:00:00Z"
}
```

**Error Responses:**
- 401: Unauthorized
- 403: Not the author or admin
- 404: Post not found

---

#### DELETE /api/v1/posts/{post_id}
**Description**: Delete a post (soft delete to archived)

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (204 No Content)**

**Error Responses:**
- 401: Unauthorized
- 403: Not the author or admin
- 404: Post not found

---

#### POST /api/v1/posts/{post_id}/like
**Description**: Like a post

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (200 OK):**
```json
{
  "liked": true,
  "like_count": 57
}
```

---

#### DELETE /api/v1/posts/{post_id}/like
**Description**: Unlike a post

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (200 OK):**
```json
{
  "liked": false,
  "like_count": 56
}
```

---

### 7.4 Comment Endpoints

#### GET /api/v1/posts/{post_id}/comments
**Description**: Get comments for a post

**Query Parameters:**
- `page` (int, default: 1)
- `page_size` (int, default: 50)

**Response (200 OK):**
```json
{
  "items": [
    {
      "id": "uuid",
      "content": "Great article!",
      "author": {
        "username": "janedoe",
        "full_name": "Jane Doe",
        "avatar_url": "https://..."
      },
      "parent_id": null,
      "reply_count": 2,
      "is_edited": false,
      "created_at": "2025-10-16T12:00:00Z"
    }
  ],
  "total": 12,
  "page": 1,
  "page_size": 50
}
```

---

#### POST /api/v1/posts/{post_id}/comments
**Description**: Create a comment on a post

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "content": "Great article!",
  "parent_id": null
}
```

**Response (201 Created):**
```json
{
  "id": "uuid",
  "content": "Great article!",
  "author": {
    "username": "currentuser",
    "full_name": "Current User",
    "avatar_url": "https://..."
  },
  "parent_id": null,
  "created_at": "2025-10-17T12:00:00Z"
}
```

**Error Responses:**
- 400: Invalid input
- 401: Unauthorized
- 403: Comments not allowed on this post
- 404: Post not found

---

#### PUT /api/v1/comments/{comment_id}
**Description**: Update a comment

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "content": "Updated comment content"
}
```

**Response (200 OK):**
```json
{
  "id": "uuid",
  "content": "Updated comment content",
  "is_edited": true,
  "updated_at": "2025-10-17T13:00:00Z"
}
```

---

#### DELETE /api/v1/comments/{comment_id}
**Description**: Delete a comment

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (204 No Content)**

**Error Responses:**
- 401: Unauthorized
- 403: Not the comment author or admin
- 404: Comment not found

---

### 7.5 Tag Endpoints

#### GET /api/v1/tags
**Description**: Get all tags with post counts

**Query Parameters:**
- `popular` (bool, optional): Sort by post_count descending

**Response (200 OK):**
```json
{
  "items": [
    {
      "id": "uuid",
      "name": "Python",
      "slug": "python",
      "description": "Posts about Python programming",
      "post_count": 45
    }
  ]
}
```

---

#### GET /api/v1/tags/{slug}
**Description**: Get tag details

**Response (200 OK):**
```json
{
  "id": "uuid",
  "name": "Python",
  "slug": "python",
  "description": "Posts about Python programming",
  "post_count": 45,
  "created_at": "2025-10-01T10:00:00Z"
}
```

---

### 7.6 Category Endpoints

#### GET /api/v1/categories
**Description**: Get all categories (hierarchical)

**Response (200 OK):**
```json
{
  "items": [
    {
      "id": "uuid",
      "name": "Programming",
      "slug": "programming",
      "description": "Programming related posts",
      "post_count": 120,
      "children": [
        {
          "id": "uuid",
          "name": "Web Development",
          "slug": "web-development",
          "post_count": 45
        }
      ]
    }
  ]
}
```

---

### 7.7 Search Endpoint

#### GET /api/v1/search
**Description**: Full-text search across posts

**Query Parameters:**
- `q` (string, required): Search query
- `page` (int, default: 1)
- `page_size` (int, default: 20)

**Response (200 OK):**
```json
{
  "items": [
    {
      "id": "uuid",
      "title": "Getting Started with FastAPI",
      "slug": "getting-started-with-fastapi",
      "excerpt": "Learn how to build modern APIs...",
      "author": {
        "username": "johndoe",
        "full_name": "John Doe"
      },
      "published_at": "2025-10-15T10:00:00Z",
      "relevance_score": 0.95
    }
  ],
  "total": 15,
  "page": 1,
  "page_size": 20
}
```

---

### 7.8 Admin Endpoints

#### GET /api/v1/admin/posts
**Description**: Get all posts including drafts (admin only)

**Headers:**
```
Authorization: Bearer {access_token}
```

**Query Parameters:**
- `status` (string, optional): Filter by status
- `page` (int, default: 1)
- `page_size` (int, default: 50)

**Response (200 OK):**
```json
{
  "items": [...],
  "total": 500,
  "page": 1,
  "page_size": 50
}
```

**Error Responses:**
- 401: Unauthorized
- 403: Not an admin

---

#### GET /api/v1/admin/users
**Description**: Get all users (admin only)

**Headers:**
```
Authorization: Bearer {access_token}
```

**Response (200 OK):**
```json
{
  "items": [
    {
      "id": "uuid",
      "username": "johndoe",
      "email": "john@example.com",
      "role": "author",
      "is_active": true,
      "post_count": 25,
      "created_at": "2025-10-17T10:00:00Z"
    }
  ],
  "total": 150
}
```

---

#### PATCH /api/v1/admin/users/{user_id}/role
**Description**: Update user role (admin only)

**Headers:**
```
Authorization: Bearer {access_token}
```

**Request Body:**
```json
{
  "role": "author"
}
```

**Response (200 OK):**
```json
{
  "id": "uuid",
  "username": "johndoe",
  "role": "author",
  "updated_at": "2025-10-17T14:00:00Z"
}
```

---

### 7.9 Media Upload Endpoint

#### POST /api/v1/media/upload
**Description**: Upload image or media file

**Headers:**
```
Authorization: Bearer {access_token}
Content-Type: multipart/form-data
```

**Request Body:**
```
file: [binary file data]
```

**Response (201 Created):**
```json
{
  "url": "https://storage.example.com/media/uuid.jpg",
  "filename": "image.jpg",
  "size": 245678,
  "content_type": "image/jpeg"
}
```

**Error Responses:**
- 400: Invalid file type or size
- 401: Unauthorized
- 413: File too large (max 5MB)

---

### 7.10 Error Response Format

All error responses follow this structure:

```json
{
  "detail": "Error message",
  "error_code": "SPECIFIC_ERROR_CODE",
  "timestamp": "2025-10-17T10:00:00Z"
}
```

**Common HTTP Status Codes:**
- 200: Success
- 201: Created
- 204: No Content
- 400: Bad Request
- 401: Unauthorized
- 403: Forbidden
- 404: Not Found
- 409: Conflict
- 422: Validation Error
- 429: Too Many Requests
- 500: Internal Server Error

---

## 8. Non-Functional Requirements

### 8.1 Performance Requirements

**Response Time:**
- API endpoints: < 200ms (95th percentile)
- Page load time: < 2s (initial load)
- Database queries: < 100ms (95th percentile)
- Image loading: Lazy loading with progressive enhancement

**Throughput:**
- Support 1000 concurrent users
- Handle 10,000 requests per minute
- Database connection pool: 20-50 connections

**Optimization Strategies:**
- Database query optimization with proper indexes
- Redis caching for frequently accessed data
- CDN for static assets and images
- Connection pooling
- Async I/O operations
- Database query result caching
- Pagination for large datasets

### 8.2 Security Requirements

**Authentication & Authorization:**
- JWT-based authentication with secure token storage
- Password hashing with bcrypt (cost factor: 12)
- Role-based access control (RBAC)
- Token expiration and refresh mechanism
- Account lockout after 5 failed login attempts

**Data Protection:**
- HTTPS/TLS 1.3 for all communications
- SQL injection prevention via ORM
- XSS protection via input sanitization and CSP headers
- CSRF protection for state-changing operations
- Secure HTTP headers (HSTS, X-Frame-Options, etc.)
- Input validation on all API endpoints
- Output encoding for user-generated content

**API Security:**
- Rate limiting: 100 requests/minute per IP
- Authentication rate limiting: 5 requests/minute for login
- CORS configuration with allowed origins
- API key authentication for third-party integrations (future)
- Request size limits
- File upload validation (type, size, content)

**Compliance:**
- GDPR compliance for user data
- Data encryption at rest (database encryption)
- Audit logging for sensitive operations
- Data retention policies
- User data export and deletion capabilities

### 8.3 Scalability Requirements

**Horizontal Scalability:**
- Stateless API design for easy horizontal scaling
- Load balancing across multiple application servers
- Database read replicas for read-heavy operations
- Redis cluster for cache distribution

**Vertical Scalability:**
- Optimized resource usage
- Connection pooling
- Efficient memory management

**Growth Projections:**
- Year 1: 10,000 users, 50,000 posts
- Year 2: 50,000 users, 250,000 posts
- Year 3: 200,000 users, 1M posts

**Scaling Strategies:**
- Microservices architecture (future consideration)
- Event-driven architecture for async operations
- Database sharding (when needed)
- Caching layer optimization
- CDN for global content delivery

### 8.4 Availability & Reliability

**Uptime:**
- Target: 99.9% uptime (< 8.76 hours downtime/year)
- Planned maintenance windows: off-peak hours
- Zero-downtime deployments

**Backup & Recovery:**
- Database backups: Daily full + hourly incremental
- Backup retention: 30 days
- Recovery Time Objective (RTO): < 4 hours
- Recovery Point Objective (RPO): < 1 hour
- Disaster recovery plan documented

**High Availability:**
- Multi-AZ deployment (production)
- Database replication
- Automated failover mechanisms
- Health checks and monitoring
- Circuit breaker pattern for external services

### 8.5 Monitoring & Logging

**Application Monitoring:**
- APM tool: New Relic, Datadog, or Prometheus
- Real-time performance metrics
- Error tracking: Sentry or similar
- Custom business metrics (post views, user signups)

**Infrastructure Monitoring:**
- Server health metrics (CPU, memory, disk, network)
- Database performance metrics
- Cache hit/miss ratios
- Queue length and processing time

**Logging:**
- Structured logging (JSON format)
- Log levels: DEBUG, INFO, WARNING, ERROR, CRITICAL
- Centralized log aggregation: ELK stack or CloudWatch
- Log retention: 90 days
- PII data masking in logs

**Alerts:**
- High error rates (> 1% of requests)
- Slow response times (> 1s average)
- High CPU/memory usage (> 80%)
- Database connection pool exhaustion
- Failed background jobs
- Security incidents

**Metrics to Track:**
- Request rate and latency
- Error rate by endpoint
- User signups and active users
- Post creation rate
- Comment rate
- Cache hit ratio
- Database query performance
- Background job success/failure rate

### 8.6 Testing Requirements

**Unit Testing:**
- Code coverage: > 80%
- Test all business logic
- Test all CRUD operations
- Mock external dependencies

**Integration Testing:**
- API endpoint testing
- Database integration tests
- Authentication flow tests
- File upload tests

**End-to-End Testing:**
- Critical user journeys
- Tools: Playwright or Cypress
- Automated E2E test suite

**Performance Testing:**
- Load testing: Apache JMeter or k6
- Stress testing to find breaking points
- Baseline performance benchmarks

**Security Testing:**
- OWASP Top 10 vulnerability scanning
- Dependency vulnerability scanning
- Penetration testing (annually)

**Test Automation:**
- CI/CD pipeline integration
- Automated tests on every PR
- Pre-deployment test suite

### 8.7 Documentation Requirements

**API Documentation:**
- OpenAPI/Swagger specification
- Interactive API documentation (Swagger UI)
- Example requests and responses
- Authentication guide

**Code Documentation:**
- Docstrings for all functions/classes
- README files for each major module
- Architecture decision records (ADRs)

**User Documentation:**
- User guide for content creators
- Admin guide
- FAQ section

**Developer Documentation:**
- Setup and installation guide
- Development workflow
- Contribution guidelines
- Database schema documentation
- Deployment guide

### 8.8 Deployment Requirements

**Environments:**
- Development: Local development environment
- Staging: Production-like environment for testing
- Production: Live environment

**CI/CD Pipeline:**
- Automated testing on commit
- Automated deployment to staging
- Manual approval for production deployment
- Rollback capability

**Containerization:**
- Docker containers for all services
- Docker Compose for local development
- Kubernetes for production orchestration (optional)

**Infrastructure as Code:**
- Terraform or AWS CloudFormation
- Version-controlled infrastructure
- Reproducible environments

**Deployment Strategy:**
- Blue-green deployment
- Rolling updates
- Feature flags for gradual rollouts
- Automated health checks post-deployment

### 8.9 Maintenance Requirements

**Database Maintenance:**
- Regular vacuum and analyze (PostgreSQL)
- Index optimization
- Query performance analysis
- Archive old data (posts older than 5 years)

**Dependency Updates:**
- Monthly security updates
- Quarterly dependency updates
- Breaking change assessment

**Performance Optimization:**
- Quarterly performance reviews
- Database query optimization
- Cache strategy refinement

**Data Retention:**
- User data: Retained until account deletion
- Posts: Indefinite (with archival)
- Comments: Indefinite
- Logs: 90 days
- Backups: 30 days

---

## 9. Implementation Phases

### Phase 1: MVP (Minimum Viable Product) - 8 weeks

**Week 1-2: Foundation**
- Project setup and boilerplate
- Database schema implementation
- Authentication system
- Basic CI/CD pipeline

**Week 3-4: Core Features**
- User registration and login
- Post CRUD operations
- Basic frontend (post list, detail, creation)
- File upload for images

**Week 5-6: Engagement Features**
- Comment system
- Like functionality
- User profiles
- Tag and category system

**Week 7-8: Polish & Deploy**
- Search functionality (PostgreSQL FTS)
- Frontend polish and responsive design
- Testing and bug fixes
- Production deployment

**MVP Features:**
- ✅ User authentication
- ✅ Create, read, update, delete posts
- ✅ Rich text editor
- ✅ Comments
- ✅ Likes
- ✅ Tags and categories
- ✅ User profiles
- ✅ Basic search
- ✅ Responsive design

### Phase 2: Enhanced Features - 6 weeks

**Enhancements:**
- Advanced search with Elasticsearch
- Email notifications
- Social sharing
- Post analytics dashboard
- Admin panel
- Content moderation tools
- SEO optimization
- Performance optimizations

### Phase 3: Advanced Features - 8 weeks

**Advanced Features:**
- AI content assistant (agent integration)
- Scheduled post publishing
- Multi-language support
- Advanced analytics
- API rate limiting and throttling
- Third-party API integrations
- Mobile app (optional)

---

## 10. Success Criteria

### Technical Success Metrics

- [ ] All API endpoints respond within 200ms (95th percentile)
- [ ] 99.9% uptime achieved
- [ ] Zero critical security vulnerabilities
- [ ] 80%+ test coverage
- [ ] All WCAG 2.1 AA accessibility standards met
- [ ] Sub-2-second page load times
- [ ] Database queries optimized (< 100ms)

### Business Success Metrics

- [ ] 1,000+ registered users in first 3 months
- [ ] 5,000+ published posts in first 6 months
- [ ] 10,000+ monthly active users by month 6
- [ ] User retention rate > 40%
- [ ] Average session duration > 5 minutes
- [ ] Positive user feedback (> 4.0/5.0 rating)

### Quality Metrics

- [ ] Bug resolution time < 48 hours (critical)
- [ ] Feature deployment frequency: Weekly
- [ ] Code review completion < 24 hours
- [ ] Documentation completeness: 100%
- [ ] User satisfaction score > 80%

---

## 11. Risks & Mitigations

### Technical Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Database performance degradation | High | Medium | Implement caching, query optimization, read replicas |
| Security breach | Critical | Low | Regular security audits, penetration testing, OWASP best practices |
| Third-party service failure | Medium | Medium | Circuit breakers, fallback mechanisms, monitoring |
| Scalability issues | High | Medium | Horizontal scaling design, load testing, performance monitoring |
| Data loss | Critical | Low | Regular backups, replication, disaster recovery plan |

### Business Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Low user adoption | High | Medium | User feedback, iterative improvements, marketing |
| Content moderation challenges | Medium | High | Automated moderation tools, clear guidelines, admin tools |
| Spam and abuse | Medium | High | Rate limiting, CAPTCHA, user reporting, moderation |
| Competition | Medium | High | Unique features, excellent UX, community building |

---

## 12. Assumptions & Constraints

### Assumptions

- Users have modern web browsers (last 2 versions)
- Internet connectivity is stable
- Users are comfortable with markdown or WYSIWYG editors
- English is the primary language (initially)
- Cloud infrastructure is available and reliable

### Constraints

- Budget: To be defined
- Timeline: 8 weeks for MVP
- Team size: To be defined
- Technology stack is fixed (FastAPI, React, PostgreSQL)
- Must comply with GDPR and data protection regulations
- Maximum file upload size: 5MB
- API rate limits apply

---

## 13. Glossary

| Term | Definition |
|------|------------|
| JWT | JSON Web Token - A compact, URL-safe means of representing claims between two parties |
| RBAC | Role-Based Access Control - Access control method based on user roles |
| ORM | Object-Relational Mapping - Technique for converting data between incompatible systems |
| CRUD | Create, Read, Update, Delete - Basic operations for persistent storage |
| API | Application Programming Interface - Set of protocols for building software |
| MVP | Minimum Viable Product - Product with minimum features to satisfy early customers |
| CDN | Content Delivery Network - Distributed network for delivering web content |
| CORS | Cross-Origin Resource Sharing - Security mechanism for web applications |
| XSS | Cross-Site Scripting - Security vulnerability in web applications |
| CSRF | Cross-Site Request Forgery - Attack that forces users to execute unwanted actions |

---

## 14. Appendices

### Appendix A: Environment Variables

```bash
# Application
APP_NAME=BlogHub
APP_ENV=production
DEBUG=false
SECRET_KEY=your-secret-key-here
ALLOWED_HOSTS=example.com,www.example.com

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/bloghub
DATABASE_POOL_SIZE=20
DATABASE_MAX_OVERFLOW=10

# Redis
REDIS_URL=redis://localhost:6379/0
REDIS_CACHE_TTL=300

# JWT
JWT_SECRET_KEY=your-jwt-secret-key
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
REFRESH_TOKEN_EXPIRE_DAYS=7

# Email
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=noreply@example.com
SMTP_PASSWORD=your-smtp-password
EMAIL_FROM=BlogHub <noreply@example.com>

# Storage
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
AWS_S3_BUCKET=bloghub-media
AWS_REGION=us-east-1

# Monitoring
SENTRY_DSN=your-sentry-dsn

# External Services
ELASTICSEARCH_URL=http://localhost:9200
```

### Appendix B: Database Indexes

```sql
-- Users
CREATE INDEX idx_users_username ON users(username);
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_created_at ON users(created_at);
CREATE INDEX idx_users_role ON users(role);

-- Posts
CREATE INDEX idx_posts_slug ON posts(slug);
CREATE INDEX idx_posts_author_id ON posts(author_id);
CREATE INDEX idx_posts_status ON posts(status);
CREATE INDEX idx_posts_published_at ON posts(published_at);
CREATE INDEX idx_posts_created_at ON posts(created_at);
CREATE INDEX idx_posts_status_published ON posts(status, published_at) WHERE status = 'published';
CREATE INDEX idx_posts_is_featured ON posts(is_featured) WHERE is_featured = true;

-- Full-text search
CREATE INDEX idx_posts_fts ON posts USING GIN(to_tsvector('english', title || ' ' || content));

-- Comments
CREATE INDEX idx_comments_post_id ON comments(post_id);
CREATE INDEX idx_comments_author_id ON comments(author_id);
CREATE INDEX idx_comments_parent_id ON comments(parent_id);
CREATE INDEX idx_comments_created_at ON comments(created_at);
CREATE INDEX idx_comments_post_created ON comments(post_id, created_at);

-- Tags
CREATE INDEX idx_tags_name ON tags(name);
CREATE INDEX idx_tags_slug ON tags(slug);
CREATE INDEX idx_tags_post_count ON tags(post_count);

-- Categories
CREATE INDEX idx_categories_name ON categories(name);
CREATE INDEX idx_categories_slug ON categories(slug);
CREATE INDEX idx_categories_parent_id ON categories(parent_id);
CREATE INDEX idx_categories_post_count ON categories(post_count);

-- Post Likes
CREATE UNIQUE INDEX idx_post_likes_unique ON post_likes(post_id, user_id);
CREATE INDEX idx_post_likes_post_id ON post_likes(post_id);
CREATE INDEX idx_post_likes_user_id ON post_likes(user_id);
```

### Appendix C: Sample API Requests (cURL)

```bash
# Register a new user
curl -X POST http://localhost:8000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "email": "john@example.com",
    "password": "SecurePass123",
    "full_name": "John Doe"
  }'

# Login
curl -X POST http://localhost:8000/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "johndoe",
    "password": "SecurePass123"
  }'

# Create a post
curl -X POST http://localhost:8000/api/v1/posts \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "My First Blog Post",
    "content": "This is the content of my first blog post...",
    "tags": ["tutorial", "beginner"],
    "status": "published"
  }'

# Get posts
curl -X GET "http://localhost:8000/api/v1/posts?page=1&page_size=20"

# Get single post
curl -X GET "http://localhost:8000/api/v1/posts/my-first-blog-post"

# Create a comment
curl -X POST http://localhost:8000/api/v1/posts/POST_ID/comments \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "Great article!"
  }'
```

---

## Document Control

**Version History:**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2025-10-17 | AI Agent | Initial contract creation |

**Approval:**

- [ ] Technical Lead
- [ ] Product Owner
- [ ] Security Team
- [ ] DevOps Team

**Next Review Date:** 2025-11-17

---

**End of Service Contract**
