# Problem Statement
Create a browser-based dashboard application that displays multiple information screens (news, investments, weather, etc.) in a slideshow format across multiple displays. The application needs a Python backend and Vue.js frontend.

# Current State
The project is a fresh Git repository with only the requirements document. No code or development environment has been set up yet.

# Proposed Implementation Plan

## Phase 1: Development Environment Setup

### Step 1.1: Python Environment Setup
**Goal**: Set up a Python virtual environment and install core backend dependencies.

**What you'll learn**: Python virtual environments, pip package management, and the Flask framework (a lightweight web framework for Python).

**Tasks**:
- Create a Python virtual environment to isolate project dependencies
- Install Flask (web framework) and Flask-CORS (to enable frontend-backend communication)
- Create a `requirements.txt` file to track Python dependencies
- Set up a basic project structure for the backend (`backend/` directory)

### Step 1.2: Vue.js Frontend Setup
**Goal**: Initialize a Vue.js project using modern tooling.

**What you'll learn**: Node.js ecosystem, Vue 3 composition API, Vite build tool (fast development server and bundler).

**Tasks**:
- Install Node.js and npm (if not already installed)
- Create a Vue 3 project using `npm create vue@latest`
- Install Axios (HTTP client for API calls) and other frontend dependencies
- Understand the basic Vue project structure (`src/`, `components/`, `views/`)

### Step 1.3: Project Structure Organization
**Goal**: Set up a monorepo structure with both backend and frontend.

**What you'll learn**: Project organization best practices, directory structure conventions.

**Structure**:
```
dashboard/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── routes/
│   │   └── services/
│   ├── requirements.txt
│   └── run.py
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
├── README.md
└── .gitignore
```

## Phase 2: Basic Backend API

### Step 2.1: Flask Application Setup
**Goal**: Create a minimal Flask application with REST API endpoints.

**What you'll learn**: Flask routing, blueprints, JSON responses, CORS configuration.

**Tasks**:
- Create Flask application factory pattern in `backend/app/__init__.py`
- Set up CORS to allow frontend requests
- Create a simple health check endpoint (`/api/health`)
- Implement application entry point in `run.py`

### Step 2.2: Screen Configuration API
**Goal**: Build API endpoints to manage different screen types.

**What you'll learn**: RESTful API design, JSON data handling, HTTP methods (GET, POST, PUT, DELETE).

**Endpoints to create**:
- `GET /api/screens` - List all available screen types
- `GET /api/screens/{id}` - Get specific screen configuration
- `POST /api/screens` - Create new screen type
- `PUT /api/screens/{id}` - Update screen configuration
- `DELETE /api/screens/{id}` - Remove screen type

### Step 2.3: Data Service Layer
**Goal**: Create service classes to fetch data for different screen types.

**What you'll learn**: Separation of concerns, service layer pattern, external API integration.

**Services to implement**:
- `WeatherService` - Fetch weather data from a free API (e.g., OpenWeatherMap)
- `NewsService` - Fetch news from an API (e.g., NewsAPI)
- `BaseService` - Abstract base class for common functionality

## Phase 3: Frontend Foundation

### Step 3.1: Vue Router Setup
**Goal**: Configure routing for different views.

**What you'll learn**: Vue Router, single-page application (SPA) navigation, route configuration.

**Routes to create**:
- `/` - Main dashboard view (slideshow)
- `/admin` - Configuration interface
- `/preview/:screenId` - Preview individual screen

### Step 3.2: API Client Setup
**Goal**: Create a centralized API client for backend communication.

**What you'll learn**: Axios configuration, API abstraction, async/await, Promise handling.

**Tasks**:
- Create `src/services/api.js` with Axios instance
- Configure base URL and default headers
- Create API methods for screen management
- Implement error handling and interceptors

### Step 3.3: State Management (Pinia)
**Goal**: Set up centralized state management for screens and configuration.

**What you'll learn**: Pinia (Vue's official state management), reactive state, actions, getters.

**Stores to create**:
- `useScreenStore` - Manage screen configurations
- `useSlideshowStore` - Manage slideshow state (current screen, timing, play/pause)

## Phase 4: Screen Components

### Step 4.1: Base Screen Component
**Goal**: Create a reusable base component for all screen types.

**What you'll learn**: Vue component composition, props, slots, lifecycle hooks.

**Tasks**:
- Create `BaseScreen.vue` with common layout and styling
- Implement props for screen data and configuration
- Add loading and error states
- Create transition animations between screens

### Step 4.2: Weather Screen Component
**Goal**: Build the first concrete screen type showing weather information.

**What you'll learn**: Component-specific logic, API data consumption, conditional rendering, Vue reactivity.

**Tasks**:
- Create `WeatherScreen.vue` component
- Fetch weather data from backend API
- Display current conditions and forecast
- Add weather icons and styling

### Step 4.3: News Screen Component
**Goal**: Create a screen displaying recent news articles.

**What you'll learn**: List rendering, v-for directive, data formatting, responsive design.

**Tasks**:
- Create `NewsScreen.vue` component
- Display news headlines and summaries
- Implement article rotation or scrolling
- Add news source branding

### Step 4.4: Investment Screen Component (Placeholder)
**Goal**: Create a placeholder for investment/stock information.

**What you'll learn**: Chart libraries (Chart.js or similar), real-time data updates.

**Tasks**:
- Create `InvestmentScreen.vue` component
- Design layout for stock tickers, charts
- Initially use mock data (can integrate real APIs later)

## Phase 5: Slideshow Functionality

### Step 5.1: Slideshow Manager
**Goal**: Implement automatic screen rotation logic.

**What you'll learn**: JavaScript intervals/timers, Vue composables, component lifecycle.

**Tasks**:
- Create `useSlideshow` composable for slideshow logic
- Implement auto-advance with configurable timing
- Add manual navigation (next/previous)
- Implement play/pause functionality

### Step 5.2: Transition Effects
**Goal**: Add smooth transitions between screens.

**What you'll learn**: Vue transitions, CSS animations, transition groups.

**Tasks**:
- Implement fade, slide, or other transition effects
- Make transition type configurable
- Ensure smooth performance

## Phase 6: Configuration Interface

### Step 6.1: Admin Dashboard
**Goal**: Create an admin interface to configure screens and slideshow settings.

**What you'll learn**: Forms in Vue, v-model directive, form validation, CRUD operations.

**Tasks**:
- Create admin layout in `views/Admin.vue`
- Build screen list with add/edit/delete actions
- Implement drag-and-drop to reorder screens
- Add slideshow timing configuration

### Step 6.2: Screen Editor
**Goal**: Build a form to configure individual screen settings.

**What you'll learn**: Dynamic forms, component props validation, form state management.

**Tasks**:
- Create screen editor component
- Add fields for screen type, duration, refresh interval
- Implement type-specific configuration (e.g., weather location, news category)
- Add form validation

## Phase 7: Data Persistence

### Step 7.1: SQLite Database Setup
**Goal**: Add database storage for screen configurations.

**What you'll learn**: SQLite (lightweight database), SQLAlchemy ORM (Object-Relational Mapping), database migrations.

**Tasks**:
- Install SQLAlchemy and database dependencies
- Create database models for screens and configurations
- Implement database initialization
- Update API endpoints to use database instead of in-memory storage

### Step 7.2: Data Migration Utilities
**Goal**: Create utilities for database schema management.

**What you'll learn**: Database migrations, schema versioning, Alembic (migration tool).

**Tasks**:
- Set up Alembic for migrations
- Create initial migration
- Add seed data for default screens

## Phase 8: Polish and Production Readiness

### Step 8.1: Error Handling and Logging
**Goal**: Implement comprehensive error handling.

**What you'll learn**: Python logging, error boundaries in Vue, user feedback patterns.

**Tasks**:
- Add logging to backend (Python's logging module)
- Implement global error handler in Flask
- Add error boundaries in Vue
- Create user-friendly error messages

### Step 8.2: Environment Configuration
**Goal**: Set up environment-specific configuration.

**What you'll learn**: Environment variables, python-dotenv, Vue env files, configuration management.

**Tasks**:
- Create `.env.example` files for both backend and frontend
- Use python-dotenv for backend configuration
- Configure API URLs for development/production
- Add API keys management for external services

### Step 8.3: Styling and Responsiveness
**Goal**: Polish the UI for various screen sizes and displays.

**What you'll learn**: CSS Grid/Flexbox, responsive design, CSS variables, dark mode.

**Tasks**:
- Create consistent color scheme and typography
- Ensure screens look good on various display sizes
- Add dark mode support
- Implement fullscreen mode for kiosk displays

### Step 8.4: Documentation
**Goal**: Document setup, usage, and architecture.

**What you'll learn**: Technical writing, README best practices, API documentation.

**Tasks**:
- Write comprehensive README.md
- Document API endpoints
- Create setup guide for deployment
- Add inline code documentation

## Phase 9: Deployment

### Step 9.1: Production Build
**Goal**: Prepare application for deployment.

**What you'll learn**: Production builds, static file serving, optimization.

**Tasks**:
- Create Vue production build (`npm run build`)
- Configure Flask to serve static files
- Optimize assets (minification, compression)

### Step 9.2: Deployment Options
**Goal**: Document deployment strategies.

**What you'll learn**: Server deployment, Docker (optional), process management.

**Options to document**:
- Simple deployment: Run Flask with production server (Gunicorn/uWSGI)
- Docker deployment: Containerize both frontend and backend
- Raspberry Pi deployment: Lightweight setup for dedicated displays
- Cloud deployment: Deploy to services like Heroku, Railway, or DigitalOcean

# Learning Resources to Reference
Throughout implementation, you'll gain hands-on experience with:
- **Python/Flask**: Web framework basics, REST API design, request/response handling
- **Vue.js 3**: Component architecture, Composition API, reactivity system
- **HTTP/REST**: Client-server communication, API design patterns
- **State Management**: Pinia for Vue, data flow in applications
- **Database**: ORM patterns, data modeling, migrations
- **Modern JavaScript**: ES6+, async/await, modules, bundling (Vite)
- **Development Tools**: npm, pip, virtual environments, Git

# Success Criteria
- Dashboard displays multiple screen types in automatic rotation
- Admin interface allows adding/removing/configuring screens
- Smooth transitions between screens
- Data refreshes automatically from external APIs
- Application runs reliably in browser fullscreen on multiple displays
- Clean, maintainable code with proper separation of concerns
