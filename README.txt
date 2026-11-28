================================================================================
DIVERGE - HIGH-PERFORMANCE DIGITAL AUDIO PLATFORM & MUSICOLOGY DISCOVERY SYSTEM
Tech Vedhu Internship Capstone Project Submission
================================================================================

AUTHOR / CANDIDATE DETAILS:
--------------------------------------------------------------------------------
Author / Intern    : Dharshan V
Role               : Software Developer (Full-Stack Web Development Track)
Evaluation Program : Tech Vedhu Internship Capstone Submission
Submission Track   : Full-Stack Web Development (Go, SvelteKit, PostgreSQL, Audio)
Contact Phone      : +91 6382546285
Contact Email      : dharshan.vreddy2819@gmail.com
Personal Portfolio : https://dharshanvportfolio.netlify.app/
LinkedIn Profile   : https://www.linkedin.com/in/dharshanvreddy
GitHub Profile     : https://github.com/Dharsh606

OFFICIAL DEPLOYMENT & REPOSITORY LINKS:
--------------------------------------------------------------------------------
Live Web Application        : https://diverge-music.vercel.app
GitHub Repository           : https://github.com/Dharsh606/DIVERGE
Source Code & Full Archive  : https://drive.google.com/drive/folders/1sH8__JBExhQXRdiQBAk-ezA1-2RXRVys?usp=sharing
API / Service Status        : Operational (HTTP 200 OK)
Hosting Infrastructure      : Vercel Global Edge Network

================================================================================
1. SUBMISSION PACKAGE OVERVIEW
================================================================================
Welcome to the official source code package for DIVERGE, submitted as the final
capstone project for the Tech Vedhu Internship Program by Dharshan V.

This uploaded portal ZIP (~7 MB) is the official, clean production source code
package. In accordance with professional software engineering standards, it 
contains all application source code, configuration files, and evaluation
documents, while excluding third-party dependencies (node_modules), local 
database software (pgsql), and compiled binaries (.exe) to maintain a lightweight, 
high-efficiency submission package well within the 250 MB portal upload limit.

PACKAGE REFERENCE GUIDE:
1. PORTAL SUBMISSION ZIP (~7 MB - Current Package):
   - Complete Frontend source code (SvelteKit 2, Svelte 5, TypeScript, Vite)
   - Complete Backend source code (Go 1.22, Fiber v2, GORM, FastHTTP)
   - Complete Documentation & Deliverables (Presentation PPTX, Technical Report PDF)
   - Configuration files (package.json, tsconfig.json, go.mod, vercel.json)

2. FULL PRE-BUNDLED REPOSITORY (1.1 GB ZIP - Google Drive Companion):
   - Contains everything in this package PLUS the portable pre-seeded PostgreSQL 16 
     server, pre-compiled Go server executables, and offline cache assets.
   - Google Drive Link: https://drive.google.com/drive/folders/1sH8__JBExhQXRdiQBAk-ezA1-2RXRVys?usp=sharing

================================================================================
2. DIRECTORY STRUCTURE & DELIVERABLES
================================================================================
DIVERGE/
│
├── README.txt                     <-- You are reading this file (Submission Guide)
├── README.md                      <-- High-contrast GitHub presentation & badges
├── vercel.json                    <-- Production edge deployment headers & cache rules
│
├── docs/                          <-- EVALUATION DELIVERABLES & DOCUMENTATION
│   ├── presentation.pptx          <-- 12-Slide Executive Pitch Deck (16:9 Widescreen)
│   ├── project-report.pdf         <-- 12-Page Comprehensive Technical Project Report
│   ├── ARCHITECTURE_AND_SETUP.md  <-- Complete Architecture & Local Setup Guide
│   ├── logo.png                   <-- Official 3D Brand Logo Wordmark
│   └── logo-mark.png              <-- High-DPI 3D Emblem Symbol
│
├── backend/                       <-- HIGH-PERFORMANCE GO BACKEND (Go 1.22 + Fiber)
│   ├── cmd/
│   │   ├── seed/                  <-- Catalog database seeder
│   │   ├── update_full_songs/     <-- Full-length track metadata updater
│   │   └── restore_real_songs/    <-- Acoustic attribute normalizer
│   ├── config/                    <-- Environment & configuration loader
│   ├── database/                  <-- PostgreSQL connection pool & GORM auto-migrations
│   ├── handlers/                  <-- FastHTTP REST API route controllers
│   ├── middleware/                <-- JWT cookie validation & CORS security handlers
│   ├── models/                    <-- 9 normalized relational database entities
│   ├── services/                  <-- Audio streaming, catalog & recommendation logic
│   ├── go.mod & go.sum            <-- Go module & dependency specifications
│   └── main.go                    <-- Fiber server entrypoint & router initialization
│
└── frontend/                      <-- REACTIVE SVELTEKIT / SVELTE 5 CLIENT
    ├── src/
    │   ├── lib/
    │   │   ├── components/        <-- UI components (Player, Search, Waves, Auth, Intro)
    │   │   ├── server/            <-- Server-side YouTube Music InnerTube search bridge
    │   │   ├── services/          <-- Client REST API client & IndexedDB storage engine
    │   │   ├── stores/            <-- Reactive stores (player, auth, search, liked, intro)
    │   │   └── types/             <-- TypeScript interfaces & data contracts
    │   └── routes/                <-- SvelteKit file-based routing (+layout, +page)
    │       ├── api/               <-- Serverless endpoints (songs, search, genres, auth)
    │       ├── search/            <-- Instant multi-genre search catalog view
    │       ├── library/           <-- Personal collection, playlists & Liked Songs
    │       ├── trace/             <-- Procedural acoustic journey graph
    │       └── profile/           <-- Account management & playback statistics
    ├── static/                    <-- Web App Manifest, Service Worker (PWA) & Icons
    ├── package.json               <-- Frontend dependencies & scripts
    └── vite.config.ts             <-- Vite bundler configuration

================================================================================
3. TECHNOLOGY STACK SUMMARY
================================================================================
Layer              Technology                  Engineering Role
-----------------  --------------------------  ---------------------------------
Backend Router     Go 1.22 + Fiber v2          Zero-allocation HTTP gateway
Frontend Engine    SvelteKit 2 + Svelte 5      Pure signal reactivity (no vDOM)
Database           PostgreSQL 16 (UTF-8, C)    ACID relational data storage
ORM & Schema       GORM (Go)                   Entity auto-migrations
Streaming Protocol HTTP 206 Partial Content    Byte-range chunked streaming
Offline Engine     IndexedDB + Service Worker  Binary audio blob offline PWA
UI Motion Engine   React Bits + CSS3           Hardware Canvas waves & spotlight
Authentication     Signed JWT + Bcrypt         HTTP-only secure cookie sessions

================================================================================
4. HOW TO REVIEW THIS SUBMISSION
================================================================================
1. IMMEDIATE LIVE EVALUATION (NO SETUP NEEDED):
   Open the production deployment in any modern browser:
   >>> https://diverge-music.vercel.app <<<
   (Google Chrome or Microsoft Edge recommended for PWA and Picture-in-Picture)

2. PRESENTATION DECK & TECHNICAL REPORT:
   Review the deliverables located in the "docs/" directory:
   - docs/presentation.pptx : 12-slide executive presentation
   - docs/project-report.pdf : 12-page technical report with test cases & schema

3. LOCAL EXECUTION (OPTIONAL):
   To run the application locally on your machine:
   
   A. Frontend (SvelteKit):
      cd frontend
      npm install
      npm run dev
      -> Access via http://127.0.0.1:5173

   B. Backend (Go):
      cd backend
      go mod tidy
      go run main.go
      -> Server runs on http://127.0.0.1:8080

   Detailed step-by-step local setup instructions are available in:
   docs/ARCHITECTURE_AND_SETUP.md

================================================================================
DIVERGE -- Capstone Engineering Project Submission for Tech Vedhu
Designed & Engineered by Dharshan V (Software Developer)
Live Platform  : https://diverge-music.vercel.app
Source Archive : https://drive.google.com/drive/folders/1sH8__JBExhQXRdiQBAk-ezA1-2RXRVys?usp=sharing
GitHub Repo    : https://github.com/Dharsh606/DIVERGE
Portfolio      : https://dharshanvportfolio.netlify.app/
LinkedIn       : https://www.linkedin.com/in/dharshanvreddy
================================================================================
