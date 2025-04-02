# 📚 Usage Guide

## ✏️ Posting a Message

1. Navigate to the home page (index.html)
2. Enter your name in the "Namn" field
3. Type your message in the "Meddelande" field
4. Click "Lägg till" to submit

Note: Messages containing profanity will be blocked by the filter.

## 💖 Interacting with Messages

### Liking/Disliking
- Click the heart icon (❤️) to like a message
- Click the broken heart icon (💔) to dislike a message
- The count of likes and dislikes is displayed next to each icon

### Pinning Messages
- Click the pin button (📌) to pin an important message to the top
- Click the pin button again to unpin the message

### Removing Messages
- Click the trash icon (🗑️) to delete a message
- This action cannot be undone

## 🔍 Searching Messages

1. Type in the search box at the top of the message board
2. Messages will be filtered in real-time as you type
3. Both username and message content are searched
4. Clear the search box to show all messages again

## 🌗 Changing Theme

- Click the moon/sun icon in the navigation bar to toggle between dark and light mode
- Your preference is saved and will be remembered when you return to the site

## 🚫 Moderation Features

### Banning Users
1. Click the ellipsis icon (⋮) on a message
2. Click the "Ban" button that appears
3. Confirm the ban when prompted
4. The banned user will no longer be able to post messages using that username

__________________________________________________________________________________________________________________________________________

# 📝 Features

## 👍👎 Interactive Engagement

- Like/dislike messages with visual feedback
- Animation when loading message
- **Credit**: Matti

- Animated color flashes when interacting
- **Credit**: Hampus

## 📌 Message Management

- Pin important messages to the top
- Unpin messages to return them to original position
- **Credit**: Leon

## 🔍 Search Functionality

- Real-time search filtering across usernames and message content
- Results update as you type
- **Credit**: Linn

## 🚫 Content Moderation

- Ban problematic users
- Banned users cannot post new messages
- **Credit**: Kimiya

- Profanity filter for appropriate content
- **Credit**: Alrik

- Remove button that removes messages from database
- **Credit**: Thea

- Shake animation when removing messages
- **Credit**: Ida

__________________________________________________________________________________________________________________________________________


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