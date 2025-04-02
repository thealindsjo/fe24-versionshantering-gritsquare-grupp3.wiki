# 🏛️ Architecture

## Frontend Architecture

The application follows a modular architecture with separate responsibilities for different components.

### Core Modules

1. **main.js**
   - Entry point for the application
   - Initializes theme and search functionality
   - Handles message form submission
   - Manages profanity filtering

2. **display.js**
   - Renders messages to the DOM
   - Manages interactions (like, dislike, delete, ban)
   - Creates animation effects

3. **firebase.js**
   - Handles all database operations
   - CRUD operations for messages
   - User banning functionality
   - Pin status management

4. **pin.js**
   - Handles message pinning functionality
   - Updates Firebase with pin status
   - Manages UI for pinned messages

5. **search.js**
   - Implements real-time message filtering
   - Creates and manages search input
   - Filters messages by username or content

6. **theme.js**
   - Manages dark/light mode toggle
   - Saves user preferences to localStorage
   - Updates UI based on theme selection

## Data Flow

1. User submits a message
2. Message is checked for profanity
3. If valid, message is sent to Firebase
4. On successful storage, UI is updated with new message
5. Other users see the new message when they load/refresh the page

## State Management

The application uses:
- Firebase Realtime Database for persistent data storage
- Local storage for user preferences (theme)
- DOM manipulation for UI updates