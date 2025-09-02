# Project Lucient Backend

## Overview
Backend API for Project Lucient - a comprehensive AI-powered content management and assistant platform.

## Features
- Automated content aggregation (Google Search + Email)
- AI content enhancement (summaries + images)
- Social media automation (Twitter bot)
- Multi-provider AI chat integration
- RAG document processing
- User management and tier system
- Real-time monitoring and admin tools

## Tech Stack
- Node.js + Express.js
- Supabase (PostgreSQL + Auth)
- OpenAI API (GPT-3.5-turbo, DALL-E 3)
- Anthropic API (Claude)
- Google Custom Search API
- Twitter API v2
- Gmail IMAP
- Vercel Blob (image storage)

## Project Structure

The project is organized into two main repositories:

1. **`project-lucient-frontend`**
   - **Description:** Contains the frontend application built with React (using TypeScript and Vite).
   - **Responsibilities:** User interface, presenting the news feed, admin dashboard interactions, AI chat interface, and communication with the backend API.

2. **`project-lucient-backend`**
   - **Description:** Contains the backend API built with Node.js and Express.js, deployed on Railway with persistent process and automated scheduling.
   - **Responsibilities:** API endpoints for fetching/serving news, automated daily tasks (Google fetch, email check, Twitter posting), AI processing (summaries, images), database interactions (Supabase), AI chat integration, and comprehensive admin tools.

## Key Features

### Content Management
- **Automated News Aggregation:** Regularly scans for new articles based on defined search terms.
- **AI-Generated Summaries:** Provides concise summaries of articles using GPT-3.5-turbo.
- **AI-Generated Images:** Creates unique, relevant images for articles using DALL-E 3.
- **Admin Dashboard:** A secure area for project administrators with comprehensive management tools.

### AI Assistant Features
- **Multi-Provider Chat:** Support for both Claude and GPT models
- **RAG Document Processing:** Upload and process documents for AI chat context
- **User Tier System:** Different access levels with credit management
- **API Key Management:** Secure storage and management of user API keys

### Admin Tools
- **Manual Article Submission:** Add specific URLs for processing.
- **Manual News Fetch:** Initiate the article fetching and processing cycle for each predefined search query, one by one.
- **Batch AI Updates:** Process stories in the database that are missing an AI-generated image.
- **Image Regeneration:** Regenerate the AI image for a specific article using its UUID.
- **Database Integrity Checker:** Comprehensive duplicate detection and cleanup tools.

## Key Backend API Endpoints

### Content Management
- `GET /api/latest-news`: Fetches the list of processed news articles for the public feed.
- `POST /api/add-news`: Allows manual submission of a new article URL for processing.
- `POST /api/trigger-fetch`: Triggers the processing of a single search query by its index.
- `POST /api/batch-update-stories`: Processes a batch of stories from the database for missing AI images.
- `POST /api/regenerate-image`: Regenerates the AI image for a specific article by UUID.
- `GET /api/search-queries`: Returns the predefined list of search queries used for fetching articles.

### AI Chat
- `POST /api/chat/route.ts`: Claude chat endpoint
- `POST /api/chat/openai/route.ts`: OpenAI chat endpoint
- `POST /api/image/generate`: AI image generation
- `POST /api/documents/upsert`: Document processing for RAG

### User Management
- `GET/POST /api/user-keys`: API key management
- `GET /api/user/profile`: User profile and tier information
- `POST /api/request-invite`: Request access to the platform
- `POST /api/set-password`: Set user password

### Admin
- `POST /api/admin/approve`: Approve user registrations
- `GET /api/admin/invites`: View pending invite requests
- `POST /api/admin/trigger-automation`: Trigger automation processes
- `GET /api/admin/automation-logs`: View automation logs
- `POST /api/admin/check-duplicates`: Database integrity checker
- `POST /api/admin/check-emails`: Trigger email processing

## Setup & Running Locally

1. **Clone Repositories:**
   - `git clone <repository_url_for_frontend>`
   - `git clone <repository_url_for_backend>`

2. **Environment Variables:**
   Create `backend/.env`:
   ```env
   # Supabase
   SUPABASE_URL=your_supabase_url
   SUPABASE_SERVICE_KEY=your_supabase_service_key

   # AI Services
   OPENAI_API_KEY=your_openai_key
   ANTHROPIC_API_KEY=your_anthropic_key

   # External APIs
   GOOGLE_API_KEY=your_google_key
   GOOGLE_SEARCH_ENGINE_ID=your_search_engine_id
   TWITTER_API_KEY=your_twitter_key
   TWITTER_API_SECRET=your_twitter_secret
   TWITTER_ACCESS_TOKEN=your_twitter_token
   TWITTER_ACCESS_SECRET=your_twitter_secret

   # Email Processing
   EMAIL_USER=your_gmail_user
   EMAIL_PASS=your_gmail_pass

   # Image Storage
   BLOB_READ_WRITE_TOKEN=your_vercel_blob_token

   # Security
   ENCRYPTION_KEY=your_32_byte_encryption_key

   # Server
   PORT=3001
   ```

3. **Install Dependencies:**
   - `cd project-lucient-backend && npm install`

4. **Run Development Server:**
   - `npm start` or `node index.js`

## Automated Daily Tasks (2:00 AM UTC)

**Reliable Scheduling with node-cron on Railway:**
- **Google News Fetch**: Searches for new articles using predefined queries
- **Email Processing**: Checks Gmail for user-submitted article URLs
- **Twitter Posting**: Automatically posts tweets about latest articles with duplicate handling
- **Error Handling**: Individual task failures don't stop the automation suite
- **Manual Testing**: Admin panel provides "Run Full Automation Suite" button

## Recent Improvements

**🔧 URL Processing Enhancements:**
- **Google Share URL Handling**: Automatic extraction of real URLs from Google Share links
- **Source Domain Extraction**: Clean domain names for better source attribution
- **Email URL Processing**: Proper handling of `share.google/...` URLs from email submissions
- **Enhanced `/api/add-news`**: Now extracts real article URLs before storing in database

**📧 Email Collection System:**
- **New `/api/collect-email` Endpoint**: Collects email addresses for whitepaper downloads
- **Database Integration**: Stores emails in dedicated `whitepaper_leads` table
- **Duplicate Prevention**: Checks for existing emails before insertion
- **Frontend Integration**: Modal-based email collection with validation

**🎨 Frontend Integration:**
- **News Carousel**: Auto-playing carousel with whitepaper download integration
- **Email Collection Modal**: Mandatory email collection before whitepaper downloads
- **Improved Source Display**: Clean domain extraction and better date formatting
- **HTML Tag Cleaning**: Automatic removal of HTML tags from titles and summaries

## Current Production Status

**✅ System Status: FULLY OPERATIONAL**

The Project Lucient backend is now a robust, production-ready system with:

- **✅ Reliable Daily Automation**: Runs every day at 2:00 AM UTC without gaps
- **✅ Comprehensive Error Handling**: Individual task failures don't crash the system
- **✅ Advanced Admin Tools**: Manual triggers, database integrity checks, real-time monitoring
- **✅ Scalable Architecture**: Railway deployment with persistent processes
- **✅ Database Integrity**: Automated duplicate detection and cleanup tools
- **✅ Enhanced AI Integration**: Multi-candidate generation with smart duplicate handling
- **✅ AI Chat Integration**: Multi-provider chat with RAG document processing
- **✅ User Management**: Tier system with credit management and API key storage

**Recent Success**: Automation suite completed successfully with final status: SUCCESS

**Next Scheduled Run**: Daily at 2:00 AM UTC  
**Manual Testing**: Available via admin panel automation triggers  
**Monitoring**: Railway logs + admin panel status updates

## Future Considerations

- **Enhanced Analytics**: Detailed metrics on automation performance and article engagement
- **Advanced RAG Features**: More sophisticated document processing and retrieval
- **Multi-language Support**: Expand search queries and AI processing for international sources
- **Mobile API**: Optimized endpoints for mobile applications 