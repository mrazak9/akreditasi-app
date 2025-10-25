# Technical Specifications
## Sistem Manajemen Akreditasi dan Simulasi Penilaian
### Laravel Fullstack Implementation

**Version:** 2.0  
**Date:** October 25, 2025  
**Document Type:** Technical Specifications  
**Status:** Draft  
**Framework:** Laravel 10.x (PHP 8.1+)

---

## 1. Executive Summary

### 1.1 Project Overview
Sistem Manajemen Akreditasi dan Simulasi Penilaian adalah platform komprehensif berbasis Laravel fullstack untuk mengelola proses akreditasi institusi pendidikan tinggi dengan fokus pada:
- Kesiapan data dan dokumen
- Koordinasi tim akreditasi (unit, prodi, institusi)
- Evaluasi otomatis dan simulasi penilaian (manual + AI-assisted)

### 1.2 Target Users
- **Primary:** Tim Akreditasi Prodi/Institusi, Pimpinan (Rektor/Dekan), Reviewer Internal
- **Secondary:** Dosen Pendukung, Auditor Eksternal, Staff Administrasi

### 1.3 Accreditation Bodies Supported
- BAN-PT (9 Kriteria)
- LAM Teknik (7 Kriteria)
- LAMEMBA
- Other customizable accreditation bodies

---

## 2. System Architecture

### 2.1 High-Level Architecture (Laravel MVC)
```
┌─────────────────────────────────────────────────────┐
│               Frontend Layer                         │
│     (Blade Templates + Inertia.js/Livewire)         │
│            Vue.js 3 / Alpine.js                      │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│            Laravel Application Layer                 │
│  ┌──────────────────────────────────────────────┐  │
│  │  Routes (web.php, api.php)                   │  │
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │  Controllers (Resource, API, Invokable)      │  │
│  └──────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────┐  │
│  │  Middleware (Auth, RBAC, Throttle, CORS)     │  │
│  └──────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│            Business Logic Layer                      │
│  ┌────────┬────────┬────────┬────────┬────────┐    │
│  │Service │Request │Resource│ Event  │  Job   │    │
│  │Classes │Validat.│Classes │Listener│ Queue  │    │
│  └────────┴────────┴────────┴────────┴────────┘    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│              Data Access Layer                       │
│  ┌────────┬────────┬────────┬────────┬────────┐    │
│  │Eloquent│ Query  │Repository│Scopes│Observers│   │
│  │ Models │Builder │Pattern │       │         │    │
│  └────────┴────────┴────────┴────────┴────────┘    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│              Database Layer                          │
│  ┌──────────┬──────────┬──────────┬──────────┐     │
│  │ MySQL 8  │  Redis   │Elasticsearch│File Storage│ │
│  │(Primary) │ (Cache)  │  (Search) │ (Local/S3)│   │
│  └──────────┴──────────┴──────────┴──────────┘     │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│          External Integrations (via API)             │
│  SIAKAD • SINTA • PDDikti • Google Scholar • Email  │
└─────────────────────────────────────────────────────┘
```

### 2.2 Technology Stack

#### Core Framework
- **Backend Framework:** Laravel 10.x
- **PHP Version:** 8.1+ (8.2 recommended)
- **Dependency Manager:** Composer 2.5+
- **Package Registry:** Packagist

#### Frontend Stack
**Option A: Inertia.js (Recommended - Modern SPA)**
- **Framework:** Inertia.js + Vue.js 3
- **Build Tool:** Vite 4+
- **State Management:** Pinia
- **UI Components:** 
  - Tailwind CSS 3+
  - Headless UI
  - Heroicons
- **Form Handling:** Inertia Form Helper
- **TypeScript Support:** Optional

**Option B: Livewire (Alternative - Server-Side Reactive)**
- **Framework:** Laravel Livewire 3
- **UI Framework:** Tailwind CSS + Alpine.js
- **Components:** Blade Components
- **Real-time:** Laravel Echo + Pusher/Soketi

**Option C: Traditional Blade (Classic MVC)**
- **Templating:** Blade Templates
- **JavaScript:** Alpine.js / jQuery
- **CSS Framework:** Tailwind CSS / Bootstrap 5

**Recommendation:** Inertia.js + Vue.js 3 untuk pengalaman SPA modern dengan SEO-friendly

#### Database & Cache
- **Primary Database:** MySQL 8.0+ / MariaDB 10.6+
- **Alternative:** PostgreSQL 15+ (jika diperlukan advanced features)
- **Cache:** Redis 7+ (session, cache, queue)
- **Search Engine:** 
  - Laravel Scout + Meilisearch (lightweight, fast)
  - Elasticsearch 8+ (untuk full-text search complex)
- **File Storage:** 
  - Local Filesystem (development)
  - AWS S3 / MinIO (production)
  - Laravel Flysystem abstraction

#### Laravel Packages (Essential)

**Authentication & Authorization:**
```
- laravel/sanctum (API authentication)
- spatie/laravel-permission (RBAC)
- laravel/fortify (authentication scaffolding)
- laravel/socialite (OAuth login)
```

**File Management:**
```
- spatie/laravel-medialibrary (media management)
- intervention/image (image processing)
- barryvdh/laravel-dompdf (PDF generation)
- maatwebsite/excel (Excel import/export)
```

**API & Integration:**
```
- guzzlehttp/guzzle (HTTP client)
- spatie/laravel-webhook-client (webhook handling)
- laravel/horizon (queue monitoring)
- predis/predis (Redis client)
```

**Development & Debugging:**
```
- barryvdh/laravel-debugbar (debugging)
- laravel/telescope (application monitoring)
- spatie/laravel-query-detector (N+1 detection)
- nunomaduro/larastan (static analysis)
```

**AI/ML Integration:**
```
- openai-php/laravel (OpenAI integration)
- google/cloud-vision (OCR, document analysis)
- phpoffice/phpword (Word document processing)
- smalot/pdfparser (PDF parsing)
```

**Quality & Testing:**
```
- phpunit/phpunit (unit testing)
- pestphp/pest (modern testing)
- laravel/dusk (browser testing)
- fakerphp/faker (test data)
```

**Utilities:**
```
- spatie/laravel-activitylog (audit trail)
- spatie/laravel-backup (database backup)
- spatie/laravel-schedule-monitor (cron monitoring)
- cybercog/laravel-ban (user banning)
- owen-it/laravel-auditing (model auditing)
```

#### Infrastructure
- **Web Server:** Nginx 1.24+ / Apache 2.4+
- **PHP-FPM:** PHP-FPM 8.1+
- **Process Manager:** Supervisor (untuk queue workers)
- **Containerization:** Docker + Docker Compose
- **Orchestration:** Kubernetes / Laravel Forge / Laravel Vapor
- **CI/CD:** 
  - GitHub Actions
  - GitLab CI
  - Laravel Deployer
  - Envoyer (zero-downtime deployment)

#### Monitoring & Logging
- **Application Monitoring:** 
  - Laravel Telescope (local)
  - Sentry (error tracking)
  - New Relic / Datadog (APM)
- **Logging:** 
  - Laravel Log (daily, single, slack channels)
  - ELK Stack (production)
- **Uptime Monitoring:** Oh Dear / Pingdom
- **Performance:** Laravel Debugbar, Blackfire.io

#### Security
- **Encryption:** 
  - Laravel Encryption (AES-256-CBC)
  - TLS 1.3 (web server)
- **Authentication:** Laravel Sanctum + Fortify
- **CSRF Protection:** Built-in Laravel CSRF
- **XSS Protection:** Blade auto-escaping
- **SQL Injection:** Eloquent ORM + Query Builder
- **Rate Limiting:** Laravel Throttle Middleware
- **WAF:** Cloudflare / AWS WAF
- **Secrets:** Laravel .env + Laravel Vault (production)

---

## 3. Laravel Application Structure

### 3.1 Directory Structure
```
accreditation-system/
├── app/
│   ├── Console/
│   │   ├── Commands/          # Artisan commands
│   │   └── Kernel.php
│   ├── Events/                # Event classes
│   ├── Exceptions/            # Custom exceptions
│   │   └── Handler.php
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── API/          # API controllers
│   │   │   ├── Admin/        # Admin controllers
│   │   │   ├── Accreditation/# Accreditation controllers
│   │   │   └── Auth/         # Authentication
│   │   ├── Middleware/       # Custom middleware
│   │   ├── Requests/         # Form request validation
│   │   └── Resources/        # API resources
│   ├── Jobs/                 # Queue jobs
│   ├── Listeners/            # Event listeners
│   ├── Mail/                 # Mailable classes
│   ├── Models/               # Eloquent models
│   ├── Notifications/        # Notification classes
│   ├── Observers/            # Model observers
│   ├── Policies/             # Authorization policies
│   ├── Providers/            # Service providers
│   ├── Repositories/         # Repository pattern (optional)
│   ├── Services/             # Business logic services
│   │   ├── AccreditationService.php
│   │   ├── DocumentService.php
│   │   ├── ScoringService.php
│   │   ├── AIService.php
│   │   └── IntegrationService.php
│   └── Traits/               # Reusable traits
├── bootstrap/
├── config/                   # Configuration files
│   ├── accreditation.php     # Custom config
│   ├── filesystems.php
│   ├── queue.php
│   └── services.php
├── database/
│   ├── factories/            # Model factories
│   ├── migrations/           # Database migrations
│   └── seeders/              # Database seeders
├── public/
│   ├── css/
│   ├── js/
│   └── storage/              # Symlinked storage
├── resources/
│   ├── css/
│   ├── js/
│   │   ├── Components/       # Vue/React components
│   │   ├── Pages/            # Inertia pages
│   │   └── app.js
│   ├── lang/                 # Translations
│   │   ├── en/
│   │   └── id/
│   └── views/                # Blade templates
│       ├── layouts/
│       ├── components/
│       └── livewire/         # Livewire components
├── routes/
│   ├── api.php               # API routes
│   ├── web.php               # Web routes
│   ├── channels.php          # Broadcast channels
│   └── console.php           # Console routes
├── storage/
│   ├── app/
│   │   ├── documents/        # Uploaded documents
│   │   ├── public/
│   │   └── temp/
│   ├── framework/
│   └── logs/
├── tests/
│   ├── Feature/              # Feature tests
│   ├── Unit/                 # Unit tests
│   └── Browser/              # Dusk tests
├── .env.example
├── artisan
├── composer.json
├── package.json
├── phpunit.xml
└── vite.config.js
```

### 3.2 Core Laravel Modules

#### Module 1: Master Data Management
**Models:**
```php
- App\Models\University
- App\Models\Faculty
- App\Models\Department
- App\Models\StudyProgram
- App\Models\AccreditationBody
- App\Models\Criterion
- App\Models\Indicator
- App\Models\AccreditationCycle
```

**Controllers:**
```php
- App\Http\Controllers\Admin\UniversityController
- App\Http\Controllers\Admin\FacultyController
- App\Http\Controllers\Admin\StudyProgramController
- App\Http\Controllers\Admin\CriterionController
```

**Services:**
```php
- App\Services\MasterDataService
```

#### Module 2: Document Management
**Models:**
```php
- App\Models\Document
- App\Models\DocumentVersion
- App\Models\DocumentReview
- App\Models\DocumentTag
```

**Controllers:**
```php
- App\Http\Controllers\DocumentController
- App\Http\Controllers\DocumentVersionController
- App\Http\Controllers\DocumentReviewController
```

**Services:**
```php
- App\Services\DocumentService
- App\Services\DocumentVersioningService
- App\Services\DocumentClassificationService
```

**Jobs:**
```php
- App\Jobs\ProcessDocumentUpload
- App\Jobs\ExtractDocumentText
- App\Jobs\GenerateDocumentThumbnail
- App\Jobs\ClassifyDocument
```

#### Module 3: User & Role Management
**Models:**
```php
- App\Models\User
- App\Models\Role (Spatie)
- App\Models\Permission (Spatie)
```

**Controllers:**
```php
- App\Http\Controllers\Admin\UserController
- App\Http\Controllers\Admin\RoleController
```

**Middleware:**
```php
- App\Http\Middleware\CheckRole
- App\Http\Middleware\CheckPermission
```

#### Module 4: Scoring & Simulation
**Models:**
```php
- App\Models\Score
- App\Models\IndicatorScore
- App\Models\Simulation
```

**Controllers:**
```php
- App\Http\Controllers\ScoringController
- App\Http\Controllers\SimulationController
```

**Services:**
```php
- App\Services\ScoringService
- App\Services\SimulationEngine
- App\Services\WhatIfAnalysisService
```

#### Module 5: AI Assistant
**Services:**
```php
- App\Services\AIService
- App\Services\DocumentAnalysisService
- App\Services\NarrativeGenerationService
- App\Services\OCRService
```

**Jobs:**
```php
- App\Jobs\AnalyzeDocumentWithAI
- App\Jobs\GenerateDocumentSummary
- App\Jobs\ExtractTextFromPDF
```

#### Module 6: External Integrations
**Services:**
```php
- App\Services\SIAKADIntegration
- App\Services\SINTAIntegration
- App\Services\PDDiktiIntegration
- App\Services\GoogleScholarIntegration
```

**Jobs:**
```php
- App\Jobs\SyncSIAKADData
- App\Jobs\SyncSINTAPublications
- App\Jobs\FetchPDDiktiData
```

---

## 4. Database Schema (Laravel Migrations)

### 4.1 Core Tables

#### Universities Table
```php
Schema::create('universities', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('code')->unique();
    $table->string('npsn')->nullable();
    $table->text('address')->nullable();
    $table->string('phone')->nullable();
    $table->string('email')->nullable();
    $table->string('website')->nullable();
    $table->string('rector_name')->nullable();
    $table->string('logo_path')->nullable();
    $table->boolean('is_active')->default(true);
    $table->json('metadata')->nullable();
    $table->timestamps();
    $table->softDeletes();
});
```

#### Faculties Table
```php
Schema::create('faculties', function (Blueprint $table) {
    $table->id();
    $table->foreignId('university_id')->constrained()->cascadeOnDelete();
    $table->string('name');
    $table->string('code')->unique();
    $table->string('dean_name')->nullable();
    $table->string('email')->nullable();
    $table->boolean('is_active')->default(true);
    $table->timestamps();
    $table->softDeletes();
    
    $table->index(['university_id', 'is_active']);
});
```

#### Study Programs Table
```php
Schema::create('study_programs', function (Blueprint $table) {
    $table->id();
    $table->foreignId('faculty_id')->constrained()->cascadeOnDelete();
    $table->foreignId('department_id')->nullable()->constrained();
    $table->string('name');
    $table->string('code')->unique();
    $table->enum('level', ['D3', 'D4', 'S1', 'S2', 'S3', 'Profesi']);
    $table->string('head_name')->nullable();
    $table->year('established_year')->nullable();
    $table->string('current_accreditation')->nullable();
    $table->date('accreditation_valid_until')->nullable();
    $table->boolean('is_active')->default(true);
    $table->json('metadata')->nullable();
    $table->timestamps();
    $table->softDeletes();
    
    $table->index(['faculty_id', 'level', 'is_active']);
});
```

#### Accreditation Bodies Table
```php
Schema::create('accreditation_bodies', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('code')->unique();
    $table->enum('type', ['National', 'International', 'Independent']);
    $table->text('description')->nullable();
    $table->string('website')->nullable();
    $table->boolean('is_active')->default(true);
    $table->json('metadata')->nullable();
    $table->timestamps();
});
```

#### Criteria Table
```php
Schema::create('criteria', function (Blueprint $table) {
    $table->id();
    $table->foreignId('accreditation_body_id')->constrained()->cascadeOnDelete();
    $table->string('code');
    $table->string('name');
    $table->text('description')->nullable();
    $table->integer('order')->default(0);
    $table->decimal('weight_percentage', 5, 2)->default(0);
    $table->integer('max_score')->default(100);
    $table->json('guidelines')->nullable();
    $table->boolean('is_active')->default(true);
    $table->timestamps();
    
    $table->unique(['accreditation_body_id', 'code']);
    $table->index(['accreditation_body_id', 'order']);
});
```

#### Indicators Table
```php
Schema::create('indicators', function (Blueprint $table) {
    $table->id();
    $table->foreignId('criterion_id')->constrained()->cascadeOnDelete();
    $table->string('code');
    $table->string('name');
    $table->text('description')->nullable();
    $table->integer('order')->default(0);
    $table->enum('type', ['Quantitative', 'Qualitative', 'Mixed']);
    $table->decimal('weight_percentage', 5, 2)->default(0);
    $table->decimal('min_value', 10, 2)->nullable();
    $table->decimal('max_value', 10, 2)->nullable();
    $table->string('unit')->nullable(); // %, count, ratio, etc.
    $table->text('scoring_formula')->nullable();
    $table->json('scoring_rubric')->nullable();
    $table->json('evidence_requirements')->nullable();
    $table->integer('character_limit')->nullable();
    $table->boolean('is_active')->default(true);
    $table->timestamps();
    
    $table->index(['criterion_id', 'order']);
});
```

#### Accreditation Cycles Table
```php
Schema::create('accreditation_cycles', function (Blueprint $table) {
    $table->id();
    $table->foreignId('study_program_id')->constrained()->cascadeOnDelete();
    $table->foreignId('accreditation_body_id')->constrained();
    $table->string('cycle_name');
    $table->year('year');
    $table->date('start_date');
    $table->date('end_date')->nullable();
    $table->date('submission_deadline')->nullable();
    $table->date('visit_date')->nullable();
    $table->date('result_date')->nullable();
    $table->enum('status', [
        'Planning', 
        'Data Collection', 
        'Document Preparation',
        'Internal Review',
        'Submitted',
        'Under Assessment',
        'Visited',
        'Completed',
        'Cancelled'
    ])->default('Planning');
    $table->string('result_grade')->nullable();
    $table->decimal('final_score', 5, 2)->nullable();
    $table->date('valid_until')->nullable();
    $table->text('notes')->nullable();
    $table->timestamps();
    
    $table->index(['study_program_id', 'year', 'status']);
});
```

#### Documents Table
```php
Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->foreignId('accreditation_cycle_id')->constrained()->cascadeOnDelete();
    $table->foreignId('criterion_id')->nullable()->constrained();
    $table->foreignId('indicator_id')->nullable()->constrained();
    $table->foreignId('uploaded_by')->constrained('users');
    $table->foreignId('responsible_user_id')->nullable()->constrained('users');
    $table->string('title');
    $table->text('description')->nullable();
    $table->enum('type', [
        'Evidence',
        'Report',
        'Certificate',
        'Publication',
        'Data',
        'Photo',
        'Other'
    ]);
    $table->string('file_name');
    $table->string('file_path');
    $table->string('file_type'); // PDF, DOCX, etc.
    $table->bigInteger('file_size'); // bytes
    $table->string('mime_type');
    $table->integer('version')->default(1);
    $table->enum('status', [
        'Draft',
        'Under Review',
        'Revision Required',
        'Approved',
        'Published',
        'Archived'
    ])->default('Draft');
    $table->date('expiration_date')->nullable();
    $table->boolean('is_confidential')->default(false);
    $table->string('qr_code')->nullable();
    $table->string('digital_signature')->nullable();
    $table->json('metadata')->nullable();
    $table->json('ai_analysis')->nullable();
    $table->text('extracted_text')->nullable();
    $table->timestamps();
    $table->softDeletes();
    
    $table->index(['accreditation_cycle_id', 'status']);
    $table->index(['criterion_id', 'indicator_id']);
    $table->fullText(['title', 'description', 'extracted_text']);
});
```

#### Document Versions Table
```php
Schema::create('document_versions', function (Blueprint $table) {
    $table->id();
    $table->foreignId('document_id')->constrained()->cascadeOnDelete();
    $table->foreignId('created_by')->constrained('users');
    $table->integer('version_number');
    $table->string('file_path');
    $table->bigInteger('file_size');
    $table->text('change_notes')->nullable();
    $table->timestamps();
    
    $table->unique(['document_id', 'version_number']);
});
```

#### Document Reviews Table
```php
Schema::create('document_reviews', function (Blueprint $table) {
    $table->id();
    $table->foreignId('document_id')->constrained()->cascadeOnDelete();
    $table->foreignId('reviewer_id')->constrained('users');
    $table->enum('status', ['Approved', 'Rejected', 'Revision Required']);
    $table->text('comments')->nullable();
    $table->json('checklist')->nullable();
    $table->timestamp('reviewed_at');
    $table->timestamps();
    
    $table->index(['document_id', 'reviewer_id']);
});
```

#### Document Tags Table
```php
Schema::create('document_tags', function (Blueprint $table) {
    $table->id();
    $table->string('name')->unique();
    $table->string('slug')->unique();
    $table->string('color')->nullable();
    $table->enum('type', ['Manual', 'AI-Generated'])->default('Manual');
    $table->timestamps();
});

Schema::create('document_tag', function (Blueprint $table) {
    $table->foreignId('document_id')->constrained()->cascadeOnDelete();
    $table->foreignId('document_tag_id')->constrained()->cascadeOnDelete();
    $table->primary(['document_id', 'document_tag_id']);
});
```

#### Scores Table
```php
Schema::create('scores', function (Blueprint $table) {
    $table->id();
    $table->foreignId('accreditation_cycle_id')->constrained()->cascadeOnDelete();
    $table->foreignId('indicator_id')->constrained();
    $table->foreignId('scorer_id')->constrained('users');
    $table->decimal('value', 10, 2);
    $table->decimal('normalized_value', 5, 2)->nullable();
    $table->text('justification')->nullable();
    $table->json('evidence_references')->nullable(); // Document IDs
    $table->text('reviewer_notes')->nullable();
    $table->enum('source', ['Manual', 'Automatic', 'AI-Assisted'])->default('Manual');
    $table->decimal('confidence_score', 3, 2)->nullable(); // For AI scores
    $table->timestamp('scored_at');
    $table->timestamps();
    
    $table->index(['accreditation_cycle_id', 'indicator_id']);
    $table->index('scorer_id');
});
```

#### Users Table (Extended)
```php
Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email')->unique();
    $table->string('username')->unique()->nullable();
    $table->string('phone')->nullable();
    $table->timestamp('email_verified_at')->nullable();
    $table->string('password');
    $table->foreignId('study_program_id')->nullable()->constrained();
    $table->foreignId('faculty_id')->nullable()->constrained();
    $table->string('position')->nullable(); // Jabatan
    $table->string('nip')->nullable(); // Nomor Induk Pegawai
    $table->string('nidn')->nullable(); // Nomor Induk Dosen Nasional
    $table->enum('status', ['Active', 'Inactive', 'Suspended'])->default('Active');
    $table->string('avatar_path')->nullable();
    $table->json('preferences')->nullable();
    $table->timestamp('last_login_at')->nullable();
    $table->string('last_login_ip')->nullable();
    $table->rememberToken();
    $table->timestamps();
    $table->softDeletes();
    
    $table->index(['email', 'status']);
    $table->index(['study_program_id', 'status']);
});
```

#### Activity Logs Table (Spatie Activity Log)
```php
Schema::create('activity_log', function (Blueprint $table) {
    $table->id();
    $table->string('log_name')->nullable();
    $table->text('description');
    $table->nullableMorphs('subject', 'subject');
    $table->nullableMorphs('causer', 'causer');
    $table->json('properties')->nullable();
    $table->string('event')->nullable();
    $table->uuid('batch_uuid')->nullable();
    $table->timestamps();
    
    $table->index('log_name');
});
```

### 4.2 Additional Tables

#### Simulations Table
```php
Schema::create('simulations', function (Blueprint $table) {
    $table->id();
    $table->foreignId('accreditation_cycle_id')->constrained()->cascadeOnDelete();
    $table->foreignId('created_by')->constrained('users');
    $table->string('name');
    $table->text('description')->nullable();
    $table->enum('type', ['Current', 'Best Case', 'Worst Case', 'Target', 'Custom']);
    $table->json('indicator_values'); // Modified indicator scores
    $table->decimal('simulated_score', 5, 2);
    $table->string('predicted_grade')->nullable();
    $table->json('score_breakdown')->nullable();
    $table->json('recommendations')->nullable();
    $table->timestamps();
});
```

#### Audits Table
```php
Schema::create('audits', function (Blueprint $table) {
    $table->id();
    $table->foreignId('study_program_id')->constrained()->cascadeOnDelete();
    $table->foreignId('accreditation_cycle_id')->nullable()->constrained();
    $table->string('audit_name');
    $table->date('audit_date');
    $table->foreignId('lead_auditor_id')->constrained('users');
    $table->json('auditor_ids')->nullable(); // Additional auditors
    $table->enum('status', ['Planned', 'In Progress', 'Completed', 'Cancelled'])->default('Planned');
    $table->text('scope')->nullable();
    $table->json('findings')->nullable();
    $table->json('non_conformities')->nullable();
    $table->text('recommendations')->nullable();
    $table->timestamps();
});
```

#### Notifications Table (Laravel Default)
```php
Schema::create('notifications', function (Blueprint $table) {
    $table->uuid('id')->primary();
    $table->string('type');
    $table->morphs('notifiable');
    $table->text('data');
    $table->timestamp('read_at')->nullable();
    $table->timestamps();
    
    $table->index(['notifiable_type', 'notifiable_id']);
});
```

#### Jobs Table (Queue)
```php
Schema::create('jobs', function (Blueprint $table) {
    $table->id();
    $table->string('queue')->index();
    $table->longText('payload');
    $table->unsignedTinyInteger('attempts');
    $table->unsignedInteger('reserved_at')->nullable();
    $table->unsignedInteger('available_at');
    $table->unsignedInteger('created_at');
    
    $table->index(['queue', 'reserved_at']);
});
```

---

## 5. Functional Requirements (Laravel Implementation)

### 5.1 Module 1: Master Data Management

#### FR-MD-001: University Hierarchy Management
**Implementation:**
```php
// Controller
class StudyProgramController extends Controller
{
    public function index(Request $request)
    {
        $programs = StudyProgram::with(['faculty.university', 'department'])
            ->when($request->faculty_id, fn($q) => $q->where('faculty_id', $request->faculty_id))
            ->when($request->level, fn($q) => $q->where('level', $request->level))
            ->active()
            ->paginate(20);
            
        return Inertia::render('StudyPrograms/Index', [
            'programs' => $programs,
            'faculties' => Faculty::active()->get()
        ]);
    }
}

// Model Scope
class StudyProgram extends Model
{
    public function scopeActive($query)
    {
        return $query->where('is_active', true);
    }
    
    public function faculty()
    {
        return $this->belongsTo(Faculty::class);
    }
}
```

#### FR-MD-002: Accreditation Body Configuration
**Implementation:**
```php
// Service Class
class AccreditationConfigService
{
    public function setupAccreditationBody(array $data): AccreditationBody
    {
        DB::beginTransaction();
        
        try {
            $body = AccreditationBody::create($data['body']);
            
            foreach ($data['criteria'] as $criterionData) {
                $criterion = $body->criteria()->create($criterionData);
                
                foreach ($criterionData['indicators'] as $indicatorData) {
                    $criterion->indicators()->create($indicatorData);
                }
            }
            
            DB::commit();
            return $body->fresh('criteria.indicators');
            
        } catch (\Exception $e) {
            DB::rollBack();
            throw $e;
        }
    }
}
```

### 5.2 Module 2: Document Management

#### FR-DOC-001: Document Upload with Classification
**Implementation:**
```php
// Form Request Validation
class StoreDocumentRequest extends FormRequest
{
    public function rules()
    {
        return [
            'title' => 'required|string|max:255',
            'type' => 'required|in:Evidence,Report,Certificate,Publication,Data,Photo,Other',
            'file' => 'required|file|max:102400|mimes:pdf,doc,docx,xls,xlsx,jpg,png,zip',
            'criterion_id' => 'nullable|exists:criteria,id',
            'indicator_id' => 'nullable|exists:indicators,id',
            'description' => 'nullable|string',
            'expiration_date' => 'nullable|date|after:today'
        ];
    }
}

// Controller
class DocumentController extends Controller
{
    public function store(StoreDocumentRequest $request, DocumentService $service)
    {
        $document = $service->uploadDocument(
            $request->validated(),
            $request->file('file'),
            auth()->user()
        );
        
        // Dispatch async jobs
        ProcessDocumentUpload::dispatch($document);
        
        return redirect()->route('documents.show', $document)
            ->with('success', 'Dokumen berhasil diupload');
    }
}

// Service
class DocumentService
{
    public function uploadDocument(array $data, UploadedFile $file, User $user): Document
    {
        $path = $file->store('documents/' . date('Y/m'), 'private');
        
        $document = Document::create([
            ...$data,
            'file_name' => $file->getClientOriginalName(),
            'file_path' => $path,
            'file_type' => $file->getClientOriginalExtension(),
            'file_size' => $file->getSize(),
            'mime_type' => $file->getMimeType(),
            'uploaded_by' => $user->id,
            'qr_code' => $this->generateQRCode()
        ]);
        
        activity()
            ->performedOn($document)
            ->causedBy($user)
            ->log('Document uploaded');
            
        return $document;
    }
}

// Job
class ProcessDocumentUpload implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public function __construct(public Document $document) {}
    
    public function handle(DocumentService $service, AIService $aiService)
    {
        // Extract text
        $text = $service->extractText($this->document);
        $this->document->update(['extracted_text' => $text]);
        
        // AI classification
        $analysis = $aiService->analyzeDocument($this->document);
        $this->document->update(['ai_analysis' => $analysis]);
        
        // Auto-tag
        $tags = $aiService->suggestTags($text);
        $this->document->tags()->attach($tags);
        
        // Generate thumbnail
        if ($this->document->file_type === 'pdf') {
            GenerateDocumentThumbnail::dispatch($this->document);
        }
    }
}
```

#### FR-DOC-004: Version Control
**Implementation:**
```php
class DocumentVersioningService
{
    public function createVersion(Document $document, UploadedFile $file, string $notes, User $user): DocumentVersion
    {
        DB::beginTransaction();
        
        try {
            // Store new file
            $path = $file->store('documents/versions/' . $document->id, 'private');
            
            // Create version record
            $version = $document->versions()->create([
                'version_number' => $document->versions()->max('version_number') + 1,
                'file_path' => $path,
                'file_size' => $file->getSize(),
                'change_notes' => $notes,
                'created_by' => $user->id
            ]);
            
            // Update document
            $document->update([
                'version' => $version->version_number,
                'file_path' => $path,
                'file_size' => $file->getSize()
            ]);
            
            activity()
                ->performedOn($document)
                ->causedBy($user)
                ->withProperties(['version' => $version->version_number])
                ->log('Document version created');
            
            DB::commit();
            return $version;
            
        } catch (\Exception $e) {
            DB::rollBack();
            throw $e;
        }
    }
    
    public function rollback(Document $document, int $versionNumber): bool
    {
        $version = $document->versions()->where('version_number', $versionNumber)->firstOrFail();
        
        return $document->update([
            'file_path' => $version->file_path,
            'file_size' => $version->file_size,
            'version' => $versionNumber
        ]);
    }
}
```

### 5.3 Module 3: User & Role Management (Spatie Permission)

#### FR-USR-001: Role-Based Access Control
**Implementation:**
```php
// Seeder
class RolePermissionSeeder extends Seeder
{
    public function run()
    {
        // Create permissions
        $permissions = [
            'view-documents', 'create-documents', 'edit-documents', 'delete-documents',
            'review-documents', 'approve-documents',
            'manage-users', 'manage-roles',
            'view-scores', 'input-scores', 'approve-scores',
            'run-simulations', 'view-analytics',
            'manage-accreditation-cycles'
        ];
        
        foreach ($permissions as $permission) {
            Permission::create(['name' => $permission]);
        }
        
        // Create roles with permissions
        $superAdmin = Role::create(['name' => 'Super Admin']);
        $superAdmin->givePermissionTo(Permission::all());
        
        $rector = Role::create(['name' => 'Rector']);
        $rector->givePermissionTo([
            'view-documents', 'view-scores', 'view-analytics',
            'approve-documents', 'approve-scores'
        ]);
        
        $teamLead = Role::create(['name' => 'Accreditation Team Lead']);
        $teamLead->givePermissionTo([
            'view-documents', 'create-documents', 'edit-documents',
            'review-documents', 'approve-documents',
            'view-scores', 'input-scores',
            'run-simulations', 'view-analytics',
            'manage-accreditation-cycles'
        ]);
        
        $teamMember = Role::create(['name' => 'Accreditation Team Member']);
        $teamMember->givePermissionTo([
            'view-documents', 'create-documents', 'edit-documents',
            'view-scores', 'input-scores', 'run-simulations'
        ]);
        
        // ... other roles
    }
}

// Middleware
class CheckPermissionMiddleware
{
    public function handle($request, Closure $next, $permission)
    {
        if (!auth()->user()->can($permission)) {
            abort(403, 'Unauthorized action.');
        }
        
        return $next($request);
    }
}

// Usage in routes
Route::middleware(['auth', 'permission:approve-documents'])->group(function () {
    Route::post('/documents/{document}/approve', [DocumentController::class, 'approve']);
});

// Policy
class DocumentPolicy
{
    public function update(User $user, Document $document)
    {
        return $user->can('edit-documents') && 
               ($document->uploaded_by === $user->id || $user->hasRole('Super Admin'));
    }
    
    public function delete(User $user, Document $document)
    {
        return $user->can('delete-documents') && 
               $user->hasRole(['Super Admin', 'Accreditation Team Lead']);
    }
}
```

### 5.4 Module 4: Scoring & Simulation

#### FR-SCR-003: Automatic Scoring for Quantitative Indicators
**Implementation:**
```php
class ScoringService
{
    public function calculateAutomaticScore(Indicator $indicator, AccreditationCycle $cycle): ?Score
    {
        if ($indicator->type !== 'Quantitative' || !$indicator->scoring_formula) {
            return null;
        }
        
        // Get data from integrated systems
        $data = $this->getIndicatorData($indicator, $cycle);
        
        // Evaluate formula
        $value = $this->evaluateFormula($indicator->scoring_formula, $data);
        
        // Normalize to 0-100 scale
        $normalized = $this->normalizeScore($value, $indicator);
        
        // Save score
        return Score::create([
            'accreditation_cycle_id' => $cycle->id,
            'indicator_id' => $indicator->id,
            'scorer_id' => null, // System-generated
            'value' => $value,
            'normalized_value' => $normalized,
            'source' => 'Automatic',
            'justification' => 'Auto-calculated from ' . json_encode($data),
            'scored_at' => now()
        ]);
    }
    
    protected function evaluateFormula(string $formula, array $data): float
    {
        // Example: "(doktor_count / total_faculty) * 100"
        // Replace variables with actual values
        $expression = $formula;
        foreach ($data as $key => $value) {
            $expression = str_replace($key, $value, $expression);
        }
        
        // Safely evaluate (use mathparser library in production)
        return eval("return {$expression};");
    }
    
    protected function normalizeScore(float $value, Indicator $indicator): float
    {
        if ($value < $indicator->min_value) return 0;
        if ($value > $indicator->max_value) return 100;
        
        return (($value - $indicator->min_value) / 
                ($indicator->max_value - $indicator->min_value)) * 100;
    }
}
```

#### FR-SCR-006: What-If Analysis
**Implementation:**
```php
class WhatIfAnalysisService
{
    public function runScenario(AccreditationCycle $cycle, array $modifications): array
    {
        // Get current scores
        $currentScores = $cycle->scores()->with('indicator.criterion')->get();
        
        // Apply modifications
        $modifiedScores = $currentScores->map(function ($score) use ($modifications) {
            $indicatorId = $score->indicator_id;
            
            if (isset($modifications[$indicatorId])) {
                $newValue = $modifications[$indicatorId];
                return [
                    'indicator_id' => $indicatorId,
                    'indicator_name' => $score->indicator->name,
                    'current_value' => $score->value,
                    'new_value' => $newValue,
                    'normalized_value' => $this->normalize($newValue, $score->indicator)
                ];
            }
            
            return [
                'indicator_id' => $indicatorId,
                'indicator_name' => $score->indicator->name,
                'current_value' => $score->value,
                'new_value' => $score->value,
                'normalized_value' => $score->normalized_value
            ];
        });
        
        // Calculate new total score
        $criteriaScores = $this->calculateCriteriaScores($modifiedScores);
        $totalScore = $this->calculateTotalScore($criteriaScores);
        $grade = $this->determineGrade($totalScore, $cycle->accreditationBody);
        
        return [
            'current_score' => $cycle->final_score ?? 0,
            'simulated_score' => $totalScore,
            'score_difference' => $totalScore - ($cycle->final_score ?? 0),
            'current_grade' => $cycle->result_grade,
            'predicted_grade' => $grade,
            'criteria_breakdown' => $criteriaScores,
            'modified_indicators' => $modifiedScores->filter(fn($s) => $s['current_value'] != $s['new_value']),
            'recommendations' => $this->generateRecommendations($modifiedScores)
        ];
    }
}
```

### 5.5 Module 5: AI Assistant

#### FR-AI-001: Document Analysis with LLM
**Implementation:**
```php
use OpenAI\Laravel\Facades\OpenAI;

class AIService
{
    public function analyzeDocument(Document $document): array
    {
        $text = $document->extracted_text ?? $this->extractText($document);
        
        $prompt = "Analyze this accreditation document and provide:
1. Summary (max 200 words)
2. Strengths (bullet points)
3. Weaknesses (bullet points)
4. Completeness score (0-100)
5. Suggested improvements

Document: {$text}";
        
        $result = OpenAI::chat()->create([
            'model' => 'gpt-4-turbo-preview',
            'messages' => [
                ['role' => 'system', 'content' => 'You are an accreditation document analyst expert.'],
                ['role' => 'user', 'content' => $prompt]
            ],
            'temperature' => 0.3,
            'max_tokens' => 2000
        ]);
        
        $analysis = json_decode($result->choices[0]->message->content, true);
        
        return [
            'summary' => $analysis['summary'] ?? '',
            'strengths' => $analysis['strengths'] ?? [],
            'weaknesses' => $analysis['weaknesses'] ?? [],
            'completeness_score' => $analysis['completeness_score'] ?? 0,
            'improvements' => $analysis['improvements'] ?? [],
            'analyzed_at' => now(),
            'model_used' => 'gpt-4-turbo'
        ];
    }
    
    public function generateNarrative(Indicator $indicator, array $data): string
    {
        $prompt = "Generate a professional accreditation narrative for:
Indicator: {$indicator->name}
Description: {$indicator->description}
Data: " . json_encode($data) . "
Character limit: {$indicator->character_limit}

Requirements:
- Professional academic tone
- Include specific data and examples
- Follow accreditation guidelines
- Stay within character limit";

        $result = OpenAI::chat()->create([
            'model' => 'gpt-4-turbo-preview',
            'messages' => [
                ['role' => 'system', 'content' => 'You are an expert in writing accreditation narratives.'],
                ['role' => 'user', 'content' => $prompt]
            ],
            'temperature' => 0.5,
            'max_tokens' => 1500
        ]);
        
        return $result->choices[0]->message->content;
    }
    
    public function suggestImprovements(AccreditationCycle $cycle): array
    {
        $lowScores = $cycle->scores()
            ->where('normalized_value', '<', 70)
            ->with('indicator.criterion')
            ->get();
        
        $suggestions = [];
        
        foreach ($lowScores as $score) {
            $prompt = "Suggest specific, actionable improvements for:
Indicator: {$score->indicator->name}
Current Score: {$score->normalized_value}/100
Context: {$score->justification}";

            $result = OpenAI::chat()->create([
                'model' => 'gpt-4-turbo-preview',
                'messages' => [
                    ['role' => 'system', 'content' => 'You are an accreditation improvement consultant.'],
                    ['role' => 'user', 'content' => $prompt]
                ],
                'temperature' => 0.7
            ]);
            
            $suggestions[] = [
                'indicator' => $score->indicator->name,
                'criterion' => $score->indicator->criterion->name,
                'current_score' => $score->normalized_value,
                'improvements' => $result->choices[0]->message->content,
                'priority' => $this->calculatePriority($score)
            ];
        }
        
        return $suggestions;
    }
}
```

### 5.6 Module 6: External Integrations

#### FR-INT-001: SIAKAD Integration
**Implementation:**
```php
class SIAKADIntegration
{
    protected $client;
    
    public function __construct()
    {
        $this->client = new \GuzzleHttp\Client([
            'base_uri' => config('services.siakad.base_url'),
            'headers' => [
                'Authorization' => 'Bearer ' . config('services.siakad.api_key'),
                'Accept' => 'application/json'
            ]
        ]);
    }
    
    public function syncFacultyData(StudyProgram $program): array
    {
        try {
            $response = $this->client->get("/api/faculty/{$program->code}");
            $data = json_decode($response->getBody(), true);
            
            // Process and update local data
            $synced = [
                'faculty_count' => 0,
                'student_count' => 0,
                'updated_at' => now()
            ];
            
            foreach ($data['lecturers'] as $lecturer) {
                $user = User::updateOrCreate(
                    ['nip' => $lecturer['nip']],
                    [
                        'name' => $lecturer['name'],
                        'email' => $lecturer['email'],
                        'study_program_id' => $program->id,
                        'position' => $lecturer['position']
                    ]
                );
                $synced['faculty_count']++;
            }
            
            $program->update([
                'metadata->siakad_sync' => $synced
            ]);
            
            return $synced;
            
        } catch (\Exception $e) {
            Log::error('SIAKAD sync failed', [
                'program_id' => $program->id,
                'error' => $e->getMessage()
            ]);
            throw $e;
        }
    }
}

// Scheduled Job
class SyncSIAKADData implements ShouldQueue
{
    public function handle(SIAKADIntegration $siakad)
    {
        $programs = StudyProgram::active()->get();
        
        foreach ($programs as $program) {
            try {
                $result = $siakad->syncFacultyData($program);
                
                Log::info('SIAKAD sync completed', [
                    'program' => $program->name,
                    'result' => $result
                ]);
                
            } catch (\Exception $e) {
                // Continue with next program
                continue;
            }
        }
    }
}

// Schedule in App\Console\Kernel.php
protected function schedule(Schedule $schedule)
{
    $schedule->job(new SyncSIAKADData)
        ->dailyAt('02:00')
        ->withoutOverlapping()
        ->onOneServer();
}
```

---

## 6. API Routes (routes/api.php)

```php
use Illuminate\Support\Facades\Route;

Route::prefix('v1')->group(function () {
    
    // Public routes
    Route::post('/login', [AuthController::class, 'login']);
    Route::post('/register', [AuthController::class, 'register']);
    Route::post('/forgot-password', [AuthController::class, 'forgotPassword']);
    
    // Protected routes
    Route::middleware('auth:sanctum')->group(function () {
        
        // Auth
        Route::post('/logout', [AuthController::class, 'logout']);
        Route::get('/user', [AuthController::class, 'user']);
        
        // Study Programs
        Route::apiResource('study-programs', StudyProgramController::class);
        Route::get('study-programs/{program}/statistics', [StudyProgramController::class, 'statistics']);
        
        // Documents
        Route::apiResource('documents', DocumentController::class);
        Route::post('documents/{document}/upload-version', [DocumentController::class, 'uploadVersion']);
        Route::get('documents/{document}/versions', [DocumentController::class, 'versions']);
        Route::post('documents/{document}/review', [DocumentController::class, 'review']);
        Route::get('documents/{document}/download', [DocumentController::class, 'download']);
        
        // Scoring
        Route::apiResource('scores', ScoreController::class);
        Route::get('scores/program/{program}', [ScoreController::class, 'byProgram']);
        Route::post('scores/calculate-automatic', [ScoreController::class, 'calculateAutomatic']);
        
        // Simulation
        Route::post('simulations/run', [SimulationController::class, 'run']);
        Route::post('simulations/what-if', [SimulationController::class, 'whatIf']);
        Route::get('simulations/{simulation}', [SimulationController::class, 'show']);
        
        // Analytics
        Route::get('analytics/dashboard', [AnalyticsController::class, 'dashboard']);
        Route::get('analytics/completion', [AnalyticsController::class, 'completion']);
        Route::get('analytics/comparison', [AnalyticsController::class, 'comparison']);
        Route::get('analytics/trends', [AnalyticsController::class, 'trends']);
        
        // AI Services
        Route::post('ai/analyze-document', [AIController::class, 'analyzeDocument']);
        Route::post('ai/generate-narrative', [AIController::class, 'generateNarrative']);
        Route::post('ai/suggest-improvements', [AIController::class, 'suggestImprovements']);
        Route::post('ai/mock-interview', [AIController::class, 'mockInterview']);
        
        // Integrations
        Route::post('integrations/siakad/sync', [IntegrationController::class, 'syncSIAKAD']);
        Route::post('integrations/sinta/sync', [IntegrationController::class, 'syncSINTA']);
        Route::get('integrations/status', [IntegrationController::class, 'status']);
        
        // Admin routes
        Route::middleware('role:Super Admin')->prefix('admin')->group(function () {
            Route::apiResource('users', Admin\UserController::class);
            Route::apiResource('roles', Admin\RoleController::class);
            Route::get('activity-logs', Admin\ActivityLogController::class);
        });
    });
});
```

---

## 7. Non-Functional Requirements

### 7.1 Performance (Laravel Optimization)

**NFR-PRF-001:** Page load time < 2 seconds
- **Implementation:**
  - Laravel Octane (Swoole/RoadRunner) untuk persistent application
  - Query optimization dengan eager loading
  - Database indexing
  - Redis caching (route, config, view cache)
  - Asset bundling dengan Vite
  - CDN untuk static assets

```php
// config/octane.php
'swoole' => [
    'options' => [
        'worker_num' => 4,
        'task_worker_num' => 2,
        'max_request' => 1000,
        'enable_static_handler' => true
    ]
];

// Caching strategies
Cache::remember('accreditation-criteria', 3600, function () {
    return Criterion::with('indicators')->active()->get();
});

// Query optimization
Document::with(['criterion', 'indicator', 'uploader:id,name'])
    ->select(['id', 'title', 'file_path', 'status', 'uploaded_by'])
    ->latest()
    ->paginate(20);
```

**NFR-PRF-002:** API response time < 500ms
- **Implementation:**
  - API Resource untuk efficient data transformation
  - Response caching
  - Queue untuk heavy operations
  - Database read replicas

```php
class DocumentResource extends JsonResource
{
    public function toArray($request)
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'type' => $this->type,
            'status' => $this->status,
            'file_url' => $this->file_url,
            'uploaded_at' => $this->created_at->diffForHumans(),
            'uploader' => new UserResource($this->whenLoaded('uploader'))
        ];
    }
}
```

### 7.2 Security (Laravel Features)

**NFR-SEC-001:** Comply with ISO 27001
- **Implementation:**
  - Laravel Sanctum untuk API authentication
  - Spatie Permission untuk RBAC
  - CSRF protection (built-in)
  - SQL injection prevention (Eloquent ORM)
  - XSS protection (Blade escaping)
  - Rate limiting

```php
// Rate limiting
Route::middleware('throttle:60,1')->group(function () {
    // 60 requests per minute
});

// API rate limiting
Route::middleware('throttle:api')->group(function () {
    // Uses default 'api' throttle from RouteServiceProvider
});

// Custom rate limiter
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()
        ? Limit::perMinute(10)->by($request->user()->id)
        : Limit::perMinute(2)->by($request->ip());
});
```

### 7.3 Scalability

**NFR-SCA-001:** Horizontal scaling
- **Implementation:**
  - Laravel Octane + Load Balancer
  - Queue workers pada multiple servers
  - Redis Cluster untuk distributed cache
  - Database read replicas
  - File storage pada S3/MinIO (distributed)

```php
// Queue configuration untuk scaling
'redis' => [
    'driver' => 'redis',
    'connection' => 'default',
    'queue' => env('REDIS_QUEUE', 'default'),
    'retry_after' => 90,
    'block_for' => null,
    'after_commit' => false,
]

// Multiple queue workers
php artisan queue:work --queue=high,default,low --tries=3
```

---

## 8. Deployment Architecture (Laravel Specific)

### 8.1 Production Server Setup

#### Server Requirements
```
- PHP 8.1+ (8.2 recommended)
- PHP Extensions:
  - BCMath, Ctype, cURL, DOM, Fileinfo, JSON, Mbstring
  - OpenSSL, PCRE, PDO, Tokenizer, XML, GD, Imagick
- Composer 2.5+
- MySQL 8.0+ / PostgreSQL 15+
- Redis 7+
- Nginx 1.24+ / Apache 2.4+
- Node.js 18+ & NPM (untuk build assets)
- Supervisor (untuk queue workers)
```

#### Nginx Configuration
```nginx
server {
    listen 80;
    listen [::]:80;
    server_name accreditation.university.ac.id;
    root /var/www/accreditation-system/public;

    add_header X-Frame-Options "SAMEORIGIN";
    add_header X-Content-Type-Options "nosniff";

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ \.php$ {
        fastcgi_pass unix:/var/run/php/php8.1-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

#### Supervisor Configuration (Queue Workers)
```ini
[program:accreditation-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/accreditation-system/artisan queue:work redis --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasec=10
user=www-data
numprocs=4
redirect_stderr=true
stdout_logfile=/var/www/accreditation-system/storage/logs/worker.log
stopwaitsecs=3600
```

### 8.2 Laravel Deployment Process

#### Using Laravel Forge (Recommended)
```bash
# Automated deployment script (Forge generates this)
cd /home/forge/accreditation.university.ac.id
git pull origin main
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan config:cache
php artisan route:cache
php artisan view:cache
npm ci
npm run build
php artisan queue:restart
php artisan octane:reload
```

#### Manual Deployment
```bash
# 1. Clone repository
git clone https://github.com/university/accreditation-system.git
cd accreditation-system

# 2. Install dependencies
composer install --optimize-autoloader --no-dev
npm ci && npm run build

# 3. Environment setup
cp .env.example .env
php artisan key:generate

# 4. Configure .env
# DB_CONNECTION, REDIS_HOST, MAIL_*, AWS_*, etc.

# 5. Database migration
php artisan migrate --force
php artisan db:seed --class=ProductionSeeder

# 6. Optimization
php artisan config:cache
php artisan route:cache
php artisan view:cache

# 7. Storage link
php artisan storage:link

# 8. Permissions
chmod -R 755 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache

# 9. Start queue workers
php artisan queue:work --daemon

# 10. Start Octane (optional)
php artisan octane:start --server=swoole --host=127.0.0.1 --port=8000
```

### 8.3 Zero-Downtime Deployment (Envoyer)
```php
@servers(['web' => 'forge@accreditation.university.ac.id'])

@story('deploy')
    update-code
    install-dependencies
    migrate-database
    optimize
    reload-workers
@endstory

@task('update-code')
    cd /home/forge/accreditation.university.ac.id
    git pull origin {{ $branch }}
@endtask

@task('install-dependencies')
    cd /home/forge/accreditation.university.ac.id
    composer install --no-dev --optimize-autoloader
    npm ci && npm run build
@endtask

@task('migrate-database')
    cd /home/forge/accreditation.university.ac.id
    php artisan migrate --force
@endtask

@task('optimize')
    cd /home/forge/accreditation.university.ac.id
    php artisan config:cache
    php artisan route:cache
    php artisan view:cache
@endtask

@task('reload-workers')
    cd /home/forge/accreditation.university.ac.id
    php artisan queue:restart
    php artisan octane:reload
@endtask
```

---

## 9. Testing Strategy (Laravel)

### 9.1 Unit Testing (PHPUnit/Pest)
```php
// tests/Unit/Services/ScoringServiceTest.php
use Tests\TestCase;
use App\Services\ScoringService;

test('it calculates automatic score correctly', function () {
    $indicator = Indicator::factory()->create([
        'scoring_formula' => '(doktor_count / total_faculty) * 100',
        'min_value' => 0,
        'max_value' => 100
    ]);
    
    $service = new ScoringService();
    $score = $service->calculateAutomaticScore($indicator, $cycle);
    
    expect($score)->toBeInstanceOf(Score::class);
    expect($score->value)->toBeGreaterThan(0);
    expect($score->normalized_value)->toBeLessThanOrEqual(100);
});

test('it normalizes scores within range', function () {
    $service = new ScoringService();
    
    expect($service->normalizeScore(50, $indicator))->toBe(50.0);
    expect($service->normalizeScore(150, $indicator))->toBe(100.0);
    expect($service->normalizeScore(-10, $indicator))->toBe(0.0);
});
```

### 9.2 Feature Testing
```php
// tests/Feature/DocumentUploadTest.php
use Tests\TestCase;
use Illuminate\Http\UploadedFile;
use App\Models\User;

test('user can upload document', function () {
    Storage::fake('local');
    
    $user = User::factory()->create();
    $file = UploadedFile::fake()->create('document.pdf', 1000);
    
    $response = $this->actingAs($user)->post('/api/v1/documents', [
        'title' => 'Test Document',
        'type' => 'Evidence',
        'file' => $file,
        'accreditation_cycle_id' => 1
    ]);
    
    $response->assertStatus(201);
    $this->assertDatabaseHas('documents', [
        'title' => 'Test Document',
        'uploaded_by' => $user->id
    ]);
    Storage::disk('local')->assertExists('documents/' . date('Y/m') . '/' . $file->hashName());
});

test('unauthorized user cannot delete document', function () {
    $user = User::factory()->create();
    $document = Document::factory()->create();
    
    $response = $this->actingAs($user)->delete("/api/v1/documents/{$document->id}");
    
    $response->assertStatus(403);
});
```

### 9.3 Browser Testing (Laravel Dusk)
```php
// tests/Browser/DocumentUploadTest.php
use Laravel\Dusk\Browser;

test('user can upload and review document via browser', function () {
    $this->browse(function (Browser $browser) {
        $browser->loginAs(User::find(1))
                ->visit('/documents/upload')
                ->attach('file', __DIR__ . '/files/sample.pdf')
                ->type('title', 'Integration Test Document')
                ->select('type', 'Evidence')
                ->press('Upload')
                ->assertSee('Dokumen berhasil diupload')
                ->assertPathIs('/documents');
    });
});
```

---

## 10. Cost Estimation (Laravel Stack)

### 10.1 Development Costs (18 months)

| Role | Count | Rate ($/month) | Duration (months) | Total ($) |
|------|-------|----------------|-------------------|-----------|
| Tech Lead (Laravel Expert) | 1 | 6,500 | 18 | 117,000 |
| Senior Laravel Developer | 2 | 5,000 | 18 | 180,000 |
| Laravel Developer | 2 | 3,500 | 18 | 126,000 |
| Frontend Developer (Vue.js/Inertia) | 2 | 4,000 | 15 | 120,000 |
| UI/UX Designer | 1 | 3,500 | 10 | 35,000 |
| QA Engineer | 1 | 3,000 | 15 | 45,000 |
| DevOps Engineer (Laravel Forge/Vapor) | 1 | 4,500 | 8 | 36,000 |
| **Total Development** | | | | **$659,000** |

### 10.2 Infrastructure Costs (Annual)

#### Option A: Laravel Forge + Cloud (Recommended)
| Component | Cost/Month ($) | Cost/Year ($) |
|-----------|----------------|---------------|
| Laravel Forge (4 servers) | 38 | 456 |
| DigitalOcean Droplets (4x 8GB) | 192 | 2,304 |
| Managed MySQL Database | 60 | 720 |
| Managed Redis | 40 | 480 |
| S3-compatible Storage (Spaces) | 25 | 300 |
| Backups | 20 | 240 |
| **Total (Forge + Cloud)** | **375** | **4,500** |

#### Option B: Laravel Vapor (Serverless)
| Component | Cost/Month ($) | Cost/Year ($) |
|-----------|----------------|---------------|
| Laravel Vapor Subscription | 39 | 468 |
| AWS Lambda invocations | 100 | 1,200 |
| RDS MySQL (Multi-AZ) | 150 | 1,800 |
| ElastiCache Redis | 80 | 960 |
| S3 Storage | 30 | 360 |
| CloudFront CDN | 50 | 600 |
| **Total (Vapor)** | **449** | **5,388** |

#### Option C: On-Premise (Capex)
| Component | One-time Cost ($) |
|-----------|-------------------|
| Servers (3x) | 15,000 |
| Storage (10TB) | 3,000 |
| Network Equipment | 2,000 |
| Backup System | 2,500 |
| **Total Hardware** | **22,500** |
| **Annual Maintenance** | **3,000** |

### 10.3 Third-Party Services (Annual)

| Service | Cost/Year ($) |
|---------|---------------|
| OpenAI API (AI features) | 2,400 |
| Laravel Nova (Admin Panel) - Optional | 199 |
| Laravel Spark (Billing) - Optional | 99 |
| Sentry (Error Tracking) | 360 |
| Oh Dear (Monitoring) | 228 |
| Cloudflare Pro | 240 |
| SSL Certificates (Let's Encrypt) | 0 |
| **Total Services** | **3,526** |

### 10.4 Total Cost Summary (Laravel Stack)

| Category | Cost ($) |
|----------|----------|
| Initial Development (18 months) | 659,000 |
| Infrastructure Year 1 (Forge+Cloud) | 4,500 |
| Third-Party Services Year 1 | 3,526 |
| **Total Year 1** | **667,026** |
| **Ongoing Annual (Year 2+)** | **110,000** |

**Cost Reduction Options:**
- Use Laravel Forge instead of Vapor: Save ~$888/year
- On-premise deployment: Save $4,500/year (after initial Capex)
- Open-source alternatives to Laravel Nova
- Self-hosted monitoring (Laravel Telescope)
- Local LLM instead of OpenAI API: Save ~$2,400/year

---

## 11. Appendices

### Appendix A: Laravel Packages Used

**Core Functionality:**
```json
{
    "require": {
        "php": "^8.1",
        "laravel/framework": "^10.0",
        "laravel/sanctum": "^3.3",
        "laravel/octane": "^2.0",
        "spatie/laravel-permission": "^5.11",
        "spatie/laravel-medialibrary": "^10.15",
        "spatie/laravel-activitylog": "^4.7",
        "spatie/laravel-backup": "^8.4",
        "openai-php/laravel": "^0.7",
        "intervention/image": "^2.7",
        "barryvdh/laravel-dompdf": "^2.0",
        "maatwebsite/excel": "^3.1",
        "guzzlehttp/guzzle": "^7.8"
    },
    "require-dev": {
        "laravel/telescope": "^4.17",
        "barryvdh/laravel-debugbar": "^3.9",
        "pestphp/pest": "^2.24",
        "laravel/dusk": "^7.11",
        "nunomaduro/larastan": "^2.6"
    }
}
```

### Appendix B: Environment Variables Template

```env
# Application
APP_NAME="Accreditation System"
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=https://accreditation.university.ac.id

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=accreditation
DB_USERNAME=accreditation_user
DB_PASSWORD=

# Redis
REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

# Queue
QUEUE_CONNECTION=redis

# Mail
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=
MAIL_PASSWORD=
MAIL_ENCRYPTION=tls
MAIL_FROM_ADDRESS="noreply@university.ac.id"
MAIL_FROM_NAME="${APP_NAME}"

# AWS S3
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=ap-southeast-1
AWS_BUCKET=accreditation-documents
AWS_USE_PATH_STYLE_ENDPOINT=false

# OpenAI
OPENAI_API_KEY=

# External Integrations
SIAKAD_BASE_URL=https://siakad.university.ac.id
SIAKAD_API_KEY=
SINTA_API_KEY=
PDDIKTI_API_KEY=

# Laravel Octane
OCTANE_SERVER=swoole
```

### Appendix C: Artisan Commands Reference

```bash
# Development
php artisan serve
php artisan migrate
php artisan db:seed
php artisan make:model Document -mfsc
php artisan make:controller DocumentController --resource

# Testing
php artisan test
php artisan dusk
php artisan test --coverage

# Optimization
php artisan optimize
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Queue Management
php artisan queue:work
php artisan queue:listen
php artisan queue:restart
php artisan queue:failed
php artisan queue:retry all

# Maintenance
php artisan down --secret="maintenance-bypass-token"
php artisan up
php artisan backup:run
php artisan backup:clean

# Custom Commands (to be created)
php artisan accreditation:sync-siakad
php artisan accreditation:calculate-scores
php artisan accreditation:generate-report {cycle_id}
```

---

## Document Control

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-25 | System Architect | Initial draft (Node.js/Python stack) |
| 2.0 | 2025-10-25 | System Architect | Converted to Laravel fullstack (PHP 8.1+) |

---

**End of Technical Specifications Document (Laravel Version)**