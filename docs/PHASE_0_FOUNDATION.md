# Phase 0: Foundation & Setup - Detailed Plan

**Phase**: 0 - Foundation  
**Duration**: 2-3 weeks (Weeks 1-3)  
**Status**: 📋 Ready to Execute  
**Owner**: Project Lead + Architecture Lead  
**Prepared**: 2026-05-10

---

## 🎯 Phase 0 Objectives

### Primary Goals
1. ✅ Establish production-ready development environment
2. ✅ Setup version control, CI/CD, and automation
3. ✅ Create Laravel 11 project skeleton with best practices
4. ✅ Document architecture and design decisions
5. ✅ Align team on technical direction

### Success Criteria
- [ ] Any developer can run `docker-compose up` and have working environment
- [ ] All GitHub Actions workflows passing
- [ ] Architecture documented and approved by team
- [ ] Deployment pipeline working (to staging)
- [ ] Development standards document completed
- [ ] Team onboarding guide ready

---

## 📅 Week-by-Week Breakdown

### Week 1: Environment Setup & Project Initialization

#### Days 1-2: Repository Setup & Documentation

**Day 1 Tasks** (4-6 hours)

1. **Create `docs/` directory structure**
   ```bash
   docs/
   ├── ARCHITECTURE.md          # System design
   ├── DATABASE.md              # Schema & relationships
   ├── API_SPECIFICATION.md     # OpenAPI 3.0
   ├── DEVELOPMENT.md           # Coding standards
   ├── DEPLOYMENT.md            # Production deployment
   ├── CONTRIBUTING.md          # Developer guide
   ├── DECISIONS.md             # Architecture decisions (ADRs)
   └── images/                  # Diagrams
   ```

2. **Create `.github/` workflows directory**
   ```bash
   .github/workflows/
   ├── test.yml                 # PHPUnit + Vitest
   ├── lint.yml                 # PHPStan + ESLint
   ├── security.yml             # Dependency scanning
   └── deploy.yml               # Staging deployment
   ```

3. **Create initial README**
   ```markdown
   # Pixelpost v2.0

   Modern photoblog platform built with Laravel 11 + Vue.js 3

   ## Quick Start
   \`\`\`bash
   docker-compose up
   \`\`\`

   See [Development Guide](docs/DEVELOPMENT.md)
   ```

4. **Setup `.gitignore`**
   ```
   # Environment
   .env
   .env.*.local
   
   # Dependencies
   vendor/
   node_modules/
   
   # Build artifacts
   dist/
   build/
   *.log
   
   # IDE
   .vscode/
   .idea/
   *.swp
   
   # OS
   .DS_Store
   ```

**Day 2 Tasks** (4-6 hours)

1. **Create `docker/` directory structure**
   ```
   docker/
   ├── Dockerfile               # Multi-stage build
   ├── nginx.conf               # Nginx config
   ├── php.ini                  # PHP settings
   └── docker-entrypoint.sh     # Startup script
   ```

2. **Create `.env.example` template**
   ```env
   APP_NAME="Pixelpost v2"
   APP_ENV=local
   APP_DEBUG=true
   APP_URL=http://localhost
   APP_KEY=
   
   DB_CONNECTION=pgsql
   DB_HOST=postgres
   DB_PORT=5432
   DB_DATABASE=pixelpost
   DB_USERNAME=pixelpost
   DB_PASSWORD=secret
   
   REDIS_HOST=redis
   REDIS_PORT=6379
   
   MAIL_DRIVER=log
   ```

3. **Create project structure documentation**
   - Document folder purposes
   - Link to Laravel docs
   - Create developer onboarding guide

4. **Create DECISIONS.md** (Architecture Decision Records)
   ```markdown
   # Architecture Decisions

   ## ADR-001: Use Laravel 11
   - **Status**: Accepted
   - **Context**: Need modern PHP framework with strong ecosystem
   - **Decision**: Laravel 11 selected for robustness and community
   - **Consequences**: Requires PHP 8.3+, Composer
   ```

#### Days 3-5: Docker Setup

**Day 3 Tasks** (6-8 hours) - Create Dockerfile

```dockerfile
# docker/Dockerfile
FROM php:8.3-fpm-alpine

# Install system dependencies
RUN apk add --no-cache \
    postgresql-dev \
    redis \
    git \
    curl \
    zip \
    unzip \
    composer

# Install PHP extensions
RUN docker-php-ext-install \
    pdo \
    pdo_pgsql \
    redis \
    bcmath

# Set working directory
WORKDIR /app

# Copy composer files
COPY composer.json composer.lock ./

# Install dependencies
RUN composer install --no-dev --optimize-autoloader

# Copy application
COPY . .

# Set permissions
RUN chown -R www-data:www-data /app

# Expose port
EXPOSE 9000

# Start PHP-FPM
CMD ["php-fpm"]
```

**Day 4 Tasks** (6-8 hours) - Create Docker Compose

```yaml
# docker-compose.yml
version: '3.9'

services:
  app:
    build:
      context: .
      dockerfile: docker/Dockerfile
    image: pixelpost:latest
    container_name: pixelpost-app
    working_dir: /app
    environment:
      - DB_HOST=postgres
      - REDIS_HOST=redis
    volumes:
      - ./backend:/app
      - ./storage:/app/storage
    ports:
      - "9000:9000"
    depends_on:
      - postgres
      - redis
    networks:
      - pixelpost

  postgres:
    image: postgres:15-alpine
    container_name: pixelpost-postgres
    environment:
      POSTGRES_DB: pixelpost
      POSTGRES_USER: pixelpost
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    networks:
      - pixelpost
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U pixelpost"]
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: pixelpost-redis
    ports:
      - "6379:6379"
    networks:
      - pixelpost
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5

  nginx:
    image: nginx:alpine
    container_name: pixelpost-nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./backend:/app
      - ./docker/nginx.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - app
    networks:
      - pixelpost

  frontend:
    image: node:20-alpine
    container_name: pixelpost-frontend
    working_dir: /app
    volumes:
      - ./frontend:/app
    ports:
      - "5173:5173"
    command: sh -c "npm install && npm run dev"
    networks:
      - pixelpost

volumes:
  postgres_data:

networks:
  pixelpost:
    driver: bridge
```

**Day 5 Tasks** (4 hours) - Create nginx.conf

```nginx
# docker/nginx.conf
server {
    listen 80;
    server_name localhost;
    root /app/public;
    index index.php;

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location / {
        if (!-e $request_filename) {
            rewrite ^(.*)$ /index.php?$query_string last;
        }
    }

    error_log /var/log/nginx/error.log;
    access_log /var/log/nginx/access.log;
}
```

#### Days 1-5: Parallel - GitHub Actions Setup

**GitHub Actions: Test Workflow** (`.github/workflows/test.yml`)

```yaml
name: Tests

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: pixelpost_test
          POSTGRES_USER: pixelpost
          POSTGRES_PASSWORD: secret
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.3
          extensions: pdo_pgsql, redis
          tools: composer

      - name: Cache Composer
        uses: actions/cache@v3
        with:
          path: vendor
          key: ${{ runner.os }}-composer-${{ hashFiles('**/composer.lock') }}

      - name: Install Dependencies
        run: composer install --prefer-dist --no-interaction

      - name: Run Tests
        run: vendor/bin/pest --coverage

      - name: Upload Coverage
        uses: codecov/codecov-action@v3
```

**GitHub Actions: Lint Workflow** (`.github/workflows/lint.yml`)

```yaml
name: Lint

on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: 8.3
          tools: composer

      - name: Cache Composer
        uses: actions/cache@v3
        with:
          path: vendor
          key: ${{ runner.os }}-composer-${{ hashFiles('**/composer.lock') }}

      - name: Install Dependencies
        run: composer install --prefer-dist --no-interaction

      - name: PHPStan
        run: vendor/bin/phpstan analyse --error-format=github

      - name: Pint
        run: vendor/bin/pint --test

      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: 20
          cache: npm

      - name: Install JS Dependencies
        run: npm ci

      - name: ESLint
        run: npm run lint

      - name: Prettier
        run: npm run format:check
```

---

### Week 2: Laravel Project & Architecture

#### Days 1-2: Laravel Skeleton

**Day 1 Tasks** (6-8 hours)

1. **Create Laravel project structure**
   ```bash
   # Inside container
   laravel new backend --with=pest,pint --no-git
   
   # Project structure created:
   backend/
   ├── app/
   │   ├── Models/
   │   ├── Http/
   │   │   ├── Controllers/
   │   │   ├── Requests/
   │   │   └── Resources/
   │   ├── Services/
   │   ├── Jobs/
   │   └── Exceptions/
   ├── routes/
   │   ├── api.php
   │   └── web.php
   ├── database/
   │   ├── migrations/
   │   ├── factories/
   │   └── seeders/
   ├── tests/
   │   ├── Feature/
   │   └── Unit/
   ├── config/
   ├── bootstrap/
   ├── storage/
   └── public/
   ```

2. **Configure Laravel packages**
   - Install `laravel/sanctum` for API authentication
   - Install `spatie/laravel-permission` for roles
   - Install `maatwebsite/excel` for data import (optional)
   - Install `intervention/image` for image manipulation

3. **Setup Sanctum for API authentication**
   ```bash
   php artisan vendor:publish --provider="Laravel\Sanctum\SanctumServiceProvider"
   php artisan migrate
   ```

4. **Create standard configuration files**
   - `config/pixelpost.php` - Application settings
   - `config/images.php` - Image upload settings
   - `.env` - Development environment

**Day 2 Tasks** (6-8 hours)

1. **Create base models and migrations**
   ```bash
   # Create models (without migrations, we'll do those in Phase 1)
   php artisan make:model Photo -m
   php artisan make:model Category -m
   php artisan make:model Comment -m
   php artisan make:model User -m
   ```

2. **Setup API routes structure**
   ```php
   // routes/api.php
   
   // Health check
   Route::get('/health', function () {
       return response()->json(['status' => 'ok']);
   });
   
   // Authentication
   Route::post('/auth/register', AuthController::class . '@register');
   Route::post('/auth/login', AuthController::class . '@login');
   
   // Protected routes
   Route::middleware('auth:sanctum')->group(function () {
       Route::post('/auth/logout', AuthController::class . '@logout');
       Route::apiResource('photos', PhotoController::class);
   });
   ```

3. **Create testing setup**
   - Configure `phpunit.xml` for test database
   - Create test database configuration
   - Setup test factories for models
   - Create base test case class

4. **Document API architecture**
   - Create `docs/API_ARCHITECTURE.md`
   - Define REST conventions
   - Document error handling
   - Document authentication flow

#### Days 3-5: Architecture Documentation

**Day 3 Tasks** (6-8 hours)

1. **Create `docs/ARCHITECTURE.md`**
   ```markdown
   # System Architecture

   ## High-Level Design
   
   [Diagram: Frontend -> API -> Backend -> Database]

   ## Components
   
   ### Backend (Laravel 11)
   - REST API
   - Authentication (Sanctum)
   - Business logic (Services)
   - Database layer (Eloquent ORM)

   ### Frontend (Vue.js 3)
   - Admin dashboard
   - Public gallery
   - Real-time updates

   ### Infrastructure
   - Docker containers
   - PostgreSQL database
   - Redis cache
   - Nginx web server

   ## Data Flow

   ### Photo Upload Flow
   1. Admin uploads photo via API
   2. File stored in storage/
   3. Thumbnail generated
   4. Metadata extracted
   5. Record saved to database
   6. Response sent to frontend

   ### Gallery Browse Flow
   1. User requests `/api/photos?page=1`
   2. Backend queries database
   3. Applies filters & pagination
   4. Returns JSON response
   5. Frontend renders gallery
   ```

2. **Create API specification document**
   ```markdown
   # API Specification

   ## Authentication

   ### Register
   POST /api/auth/register
   Content-Type: application/json

   {
     "name": "John Doe",
     "email": "john@example.com",
     "password": "password123"
   }

   Response: 201 Created
   {
     "user": {...},
     "token": "xxx"
   }

   ### Login
   POST /api/auth/login
   
   {
     "email": "john@example.com",
     "password": "password123"
   }

   Response: 200 OK
   {
     "user": {...},
     "token": "xxx"
   }

   ## Photos Resource

   ### List Photos
   GET /api/photos?page=1&per_page=20&category=1

   Response: 200 OK
   {
     "data": [
       {
         "id": 1,
         "title": "Beach sunset",
         "image_url": "...",
         "thumbnail_url": "...",
         "created_at": "2026-05-10T10:00:00Z"
       }
     ],
     "meta": {
       "current_page": 1,
       "total": 100
     }
   }
   ```

**Day 4 Tasks** (6-8 hours)

1. **Create `docs/DATABASE.md`**
   ```markdown
   # Database Schema

   ## Entity Relationship Diagram

   [Users] --< [Photos] >-- [Categories]
      |          |
      |      [Comments]
      |
   [PhotoVisits]

   ## Tables

   ### users
   - id: bigint PRIMARY KEY
   - name: string
   - email: string UNIQUE
   - password: string (hashed)
   - created_at: timestamp
   - updated_at: timestamp

   ### photos
   - id: bigint PRIMARY KEY
   - user_id: bigint FK
   - filename: string
   - title: string
   - body: text
   - image_path: string
   - thumbnail_path: string
   - width: integer
   - height: integer
   - exif_data: jsonb
   - created_at: timestamp
   - updated_at: timestamp

   [... more tables ...]
   ```

2. **Create development standards document**
   ```markdown
   # Development Standards

   ## PHP Code Style
   - PSR-12 coding standards
   - Use Pint for auto-formatting
   - Type hints required (strict_types)
   - PHPStan level 8 compliance

   ## Naming Conventions
   - Classes: PascalCase
   - Methods: camelCase
   - Constants: UPPER_SNAKE_CASE
   - Tables: snake_case (plural)
   - Columns: snake_case

   ## Git Workflow
   - Feature branches: feature/description
   - Bug fixes: fix/description
   - Hotfixes: hotfix/description
   - Pull request reviews required
   - All tests must pass

   ## Testing Requirements
   - 80%+ code coverage
   - Feature tests for all endpoints
   - Unit tests for services
   - No skipped tests

   ## Documentation
   - README for each module
   - Inline code comments for complex logic
   - API docs in OpenAPI format
   - Architecture decisions in ADRs
   ```

**Day 5 Tasks** (4 hours) - Team Review & Adjustment

1. **Conduct architecture review**
   - Present design to team
   - Gather feedback
   - Document decisions
   - Create ADR (Architecture Decision Record)

2. **Create team onboarding guide**
   ```markdown
   # Pixelpost v2 Developer Onboarding

   ## First Day
   1. Clone repository
   2. Run `docker-compose up`
   3. Read DEVELOPMENT.md
   4. Run `docker exec pixelpost-app php artisan migrate`
   5. Access http://localhost

   ## First Week
   - Read ARCHITECTURE.md
   - Review database schema
   - Understand API flow
   - Review first issue in backlog
   - Pair with team member

   ## Development Setup
   - PHPStorm configured (IDE)
   - VS Code extensions setup
   - Git hooks configured
   - Local database seeded
   ```

---

### Week 3: CI/CD Pipeline & Launch Preparation

#### Days 1-3: CI/CD Configuration

**Day 1 Tasks** (6-8 hours) - Security Scanning

1. **Create security scanning workflow** (`.github/workflows/security.yml`)
   ```yaml
   name: Security

   on: [push, pull_request]

   jobs:
     security:
       runs-on: ubuntu-latest

       steps:
         - uses: actions/checkout@v4

         - name: Run Snyk
           uses: snyk/actions/php@master
           env:
             SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}

         - name: Dependency Check
           run: |
             docker run --rm \
               -v $PWD:/src \
               dependencycheck/dependencycheck \
               --scan /src --format JSON --out /src/results.json

         - name: OWASP ZAP
           uses: zaproxy/action-baseline@v0.7.0
           with:
             target: http://localhost
             rules_file_name: '.zap/rules.tsv'
   ```

2. **Configure GitHub Advanced Security**
   - Enable Dependabot
   - Enable code scanning
   - Configure branch protection

**Day 2 Tasks** (6-8 hours) - Deployment Pipeline

1. **Create deployment workflow** (`.github/workflows/deploy.yml`)
   ```yaml
   name: Deploy to Staging

   on:
     push:
       branches: [develop]

   jobs:
     deploy:
       runs-on: ubuntu-latest
       if: github.event_name == 'push'

       steps:
         - uses: actions/checkout@v4

         - name: Build Docker Image
           run: docker build -t pixelpost:${{ github.sha }} .

         - name: Push to Registry
           run: docker push pixelpost:${{ github.sha }}

         - name: Deploy to Staging
           run: |
             # Deploy steps (to be implemented in Phase 7)
             echo "Deploying to staging..."

         - name: Run Smoke Tests
           run: npm run test:e2e
   ```

2. **Setup staging environment**
   - Configure domain name
   - Setup SSL certificate
   - Configure environment variables
   - Create database backup

**Day 3 Tasks** (6-8 hours) - Repository Management

1. **Create GitHub issue templates**
   ```markdown
   # .github/ISSUE_TEMPLATE/bug_report.md

   ---
   name: Bug Report
   about: Report a bug
   ---

   ## Description
   What is the bug?

   ## Steps to Reproduce
   1. ...
   2. ...

   ## Expected Behavior
   What should happen?

   ## Actual Behavior
   What actually happens?

   ## Environment
   - OS: ...
   - Browser: ...
   - PHP Version: ...
   ```

2. **Create pull request template**
   ```markdown
   # .github/PULL_REQUEST_TEMPLATE.md

   ## Description
   What does this PR do?

   ## Related Issues
   Fixes #...

   ## Testing
   How was this tested?

   ## Checklist
   - [ ] Tests pass
   - [ ] Documentation updated
   - [ ] Code reviewed
   - [ ] No console errors
   ```

3. **Configure branch protection rules**
   - Require PR reviews (1 minimum)
   - Require status checks to pass
   - Require branches to be up to date
   - Dismiss stale PR reviews

#### Days 4-5: Testing & Launch

**Day 4 Tasks** (6-8 hours)

1. **Setup testing environment**
   ```bash
   # Create test database seeder
   php artisan make:seeder TestDataSeeder
   
   # Create test fixtures
   php artisan make:factory PhotoFactory
   php artisan make:factory CommentFactory
   php artisan make:factory CategoryFactory
   ```

2. **Create first integration tests**
   ```php
   // tests/Feature/AuthTest.php
   namespace Tests\Feature;

   use Tests\TestCase;

   class AuthTest extends TestCase
   {
       public function test_can_register()
       {
           $response = $this->postJson('/api/auth/register', [
               'name' => 'John Doe',
               'email' => 'john@example.com',
               'password' => 'password123',
           ]);

           $response->assertStatus(201);
           $response->assertJsonStructure(['token', 'user']);
       }
   }
   ```

3. **Configure codecov integration**
   - Upload coverage reports
   - Set coverage thresholds
   - Create coverage badge

**Day 5 Tasks** (4-6 hours) - Phase 0 Completion

1. **Final checklist**
   - [ ] Docker Compose runs successfully
   - [ ] GitHub Actions all pass
   - [ ] Documentation complete
   - [ ] Team trained
   - [ ] Staging deployment works

2. **Create Phase 0 completion report**
   ```markdown
   # Phase 0 Completion Report

   ## Deliverables Completed
   - ✅ Docker development environment
   - ✅ Laravel 11 skeleton project
   - ✅ GitHub Actions CI/CD
   - ✅ Architecture documentation
   - ✅ Development standards
   - ✅ Team onboarding guide

   ## Metrics
   - Test coverage: 0% (baseline)
   - Build time: 5 minutes
   - Deployment time: 2 minutes
   - Staging URL: https://staging.pixelpost.app

   ## Issues & Blockers
   - None

   ## Next Phase
   - Phase 1: Core API & Database
   - Start Date: [Date]
   - Duration: 4-6 weeks
   ```

3. **Schedule Phase 1 kickoff**
   - Setup team meeting
   - Review Phase 1 objectives
   - Assign tasks
   - Create issue backlog

---

## 🎯 Success Criteria for Phase 0

- ✅ `docker-compose up` successfully starts all services
- ✅ GitHub Actions: All workflows passing
- ✅ Laravel app accessible at http://localhost
- ✅ Database migrations working
- ✅ API health check endpoint responsive
- ✅ Architecture documented and approved
- ✅ Development standards defined
- ✅ Team trained and ready
- ✅ Staging environment deployed
- ✅ CI/CD pipeline functional

---

## 📊 Metrics Tracked

| Metric | Target | Actual |
|--------|--------|--------|
| Environment Setup Time | <30 min | ___ |
| Test Run Time | <2 min | ___ |
| Build Time | <10 min | ___ |
| Code Coverage | 0% (baseline) | ___ |
| GitHub Actions Pass Rate | 100% | ___ |
| Documentation Completeness | 100% | ___ |

---

## 🚀 Deliverables Checklist

### Code & Infrastructure
- [ ] `docker-compose.yml` production-ready
- [ ] `Dockerfile` multi-stage optimized
- [ ] `.github/workflows/*` all configured
- [ ] `.env.example` with all needed vars
- [ ] `docker/nginx.conf` configured
- [ ] `docker/php.ini` production settings

### Documentation
- [ ] `docs/ARCHITECTURE.md` complete
- [ ] `docs/DATABASE.md` with schema
- [ ] `docs/API_SPECIFICATION.md` (OpenAPI)
- [ ] `docs/DEVELOPMENT.md` standards
- [ ] `docs/DECISIONS.md` ADRs
- [ ] `README.md` with quick start

### Configuration
- [ ] Laravel environment configured
- [ ] Sanctum authentication setup
- [ ] Database configuration ready
- [ ] Testing framework configured
- [ ] Code linting configured
- [ ] Security scanning configured

### Team Enablement
- [ ] Developer onboarding guide
- [ ] Architecture walkthrough completed
- [ ] GitHub access configured
- [ ] Local environment working
- [ ] Communication channels setup
- [ ] First week tasks assigned

---

## 📚 Reference Documentation

### Key Commands

```bash
# Start development environment
docker-compose up

# Run tests
docker exec pixelpost-app vendor/bin/pest

# Format code
docker exec pixelpost-app vendor/bin/pint

# Run migrations
docker exec pixelpost-app php artisan migrate

# Access Laravel shell
docker exec -it pixelpost-app php artisan tinker

# View logs
docker-compose logs -f app
```

### Useful URLs (Local Development)

- Application: http://localhost
- API Health: http://localhost/api/health
- Database: postgres://pixelpost:secret@postgres:5432/pixelpost
- Redis: redis://redis:6379

---

**Phase 0 Status**: 📋 Ready for Execution  
**Created**: 2026-05-10  
**Version**: 1.0

