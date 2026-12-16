# Gym Progress Tracking & Social Platform

> **Note:** This repository serves as a showcase for my Bachelor's Thesis. The full source code is kept private to comply with university academic integrity policies.

## Overview
A full-stack social media and workout-tracking web application built for gym enthusiasts. Users can create and share training plans, log workout progress, publish posts, comment, join topic groups, and chat in real time.

## Tech Stack
Built on top of the Laravel Livewire starter kit, extended for relational workout data, real-time communication, and static code analysis.

**Core Frameworks**
* **Backend:** PHP 8.3, Laravel 13
* **Frontend:** Livewire 4, Alpine.js, TailwindCSS
* **UI Components:** Livewire Flux, Livewire PowerGrid
* **Database:** PostgreSQL

**Real-Time & Media**
* **WebSockets:** Laravel Reverb
* **File Management:** Spatie Laravel MediaLibrary
* **UI Alerts:** PHP Flasher & SweetAlert

**Security & Code Quality**
* **Authorization:** Spatie Laravel Permission
* **Static Analysis:** Larastan (PHPStan)
* **Testing:** Pest

**Dev Tools**
* **Environment & Debugging:** Laravel Sail (Docker), Laravel Debugbar

## Key Features
* **Real-Time Chat:** Direct messaging between users powered by WebSockets using Laravel Reverb and private broadcast channels.
* **Workout & Progress Tracking:** Structured training plans, exercise logs, and weight progression tracking.
* **Role-Based Access Control:** Global roles (User, Admin) as well as group-scoped roles (Group Author, Group Moderator) managed via Spatie Laravel Permission.
* **Dynamic Data Grids:** Searchable, filterable, and sortable tables built with Livewire PowerGrid.
* **Media Uploads:** Profile avatars and group banners handled with Spatie Laravel MediaLibrary.

## How It's Made: Technical Deep Dives

### 1. Real-Time Messaging with Laravel Reverb
**The Problem:**
Standard HTTP polling for the chat feature caused unnecessary server load and noticeable delays in message delivery.

**The Solution:**
Integrated **Laravel Reverb** as a first-party WebSocket server. Messages are dispatched via Laravel events and broadcast over authorized private channels, updating the Livewire chat interface instantly without page reloads or polling.

### 2. Service Layer & Eloquent Observers
**The Problem:**
As new features were added, Livewire components started accumulating too much business logic, and calculating post/comment like counts on the fly led to redundant database queries.

**The Solution:**
* **Service Layer:** Extracted core business operations (such as workout plan handling, group management, and moderation workflows) into dedicated service classes to keep Livewire components thin and focused on UI state.
* **Eloquent Observers:** Used model lifecycle events (`created`, `deleted`) in observers to maintain denormalized counter caches (e.g., automatically incrementing and decrementing `likes_count` when a like record is added or removed).

### 3. Preventing Race Conditions in Moderation
**The Problem:**
In the admin panel, multiple moderators or admins could open and resolve the same user report at the same time, leading to conflicting updates.

**The Solution:**
Added a ticket-claiming mechanism to the moderation queue. An admin has to assign a report to themselves before taking action, locking it from being processed simultaneously by someone else.

### 4. Database Normalization via Polymorphism
**The Problem:**
Creating separate tables for likes, reports, and media for every model (`post_likes`, `comment_likes`, `group_media`, etc.) made the schema unnecessarily repetitive.

**The Solution:**
Used Laravel's polymorphic relationships (`morphTo` / `morphMany`) to consolidate likes, reports, and media attachments into shared tables, keeping the database schema clean and easier to extend.

### 5. Scoped Authorization for Groups
**The Problem:**
Users needed moderation permissions inside specific groups without gaining elevated privileges across the entire platform.

**The Solution:**
Used the scoped roles feature from Spatie Laravel Permission to bind roles like Author and Moderator directly to specific group IDs. This keeps permissions isolated to the given group.

### 6. Component-Driven UI Refactoring
**The Problem:**
Rendering post feeds in different places (main feed, group pages, user profiles) initially caused a lot of duplicated Blade and Livewire code.

**The Solution:**
Extracted the feed into reusable Livewire components driven by context-specific query filters, reducing code duplication and keeping behavior consistent across views.

## Future Roadmap
* **Expanding Test Coverage:** Writing additional Unit and Feature tests in **Pest** to cover edge cases in services, observers, and real-time chat authorization.
* **Stricter Static Analysis:** Increasing the **Larastan** rule level across the codebase to catch potential type mismatches early in development.
* **CI Pipeline:** Setting up GitHub Actions to automatically run Larastan checks and the Pest test suite on every pull request.
