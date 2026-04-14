Create a full production-ready web app called "호흡 (Breathing Note)".

The app is a pastel-themed prayer and meditation note platform with AI analysis and group (community) features.

TECH STACK:
- React (Vite)
- Firebase (Auth + Firestore)
- No backend server (serverless architecture)

CORE DESIGN:
- Soft pastel gradient background (pink, blue, lavender)
- Cute, minimal UI
- Mobile-first responsive design
- Large buttons for elderly users

MAIN FEATURES:

1. AUTH SYSTEM
- Firebase Authentication (anonymous or email login)
- Persistent login session
- Logout functionality

2. HOME (MEDITATION INPUT)
- Date auto-filled (editable)
- Mood input
- Location input
- Bible verse / meditation text input
- Unified reflection section (meditation, realization, action plan)

3. AI ANALYSIS SYSTEM
- Analyze prayer/meditation text
- Detect emotion:
  - gratitude / positive
  - anxiety / worry
  - repentance / reflection
- Extract keywords (family, work, study, health, love)
- Generate short summary
- Display AI analysis before saving

4. PRAYER FEATURES
- Thankfulness list
- Repentance notes with commitment comments
- Prayer requests with categories:
  - personal: personal, work, study, career, health, growth, love
  - intercessory: family, friends, company, church, region, nation
- Each item has:
  - checkbox completion
  - edit/delete
  - comments (answers from God)

5. GROUP SYSTEM (COMMUNITY)
- Create group with name + password
- Public list of groups visible to all users
- Join group via password
- Inside group:
  - Prayer requests tab
  - Answered prayers tab
- Group prayers can be shared from personal prayers
- Group prayers support comments and responses
- Only author can edit/delete

6. COMPLETED TAB
- Shows completed prayers
- Filter by day / week / month
- Completed items lose strikethrough in pastel style

7. ADMIN DASHBOARD (MASTER ONLY)
- Total users
- Total prayers
- Total groups
- Completion rate (%)
- AI emotion analytics:
  - positive / anxiety / repentance counts
- Top active groups ranking

8. AI ANALYTICS
- Emotion classification per note
- Keyword extraction
- Summary generation
- Weekly spiritual report view

9. DATA PERSISTENCE
- Firebase Firestore used for all data
- Real-time updates across users

10. UX REQUIREMENTS
- Extremely simple UI (elderly-friendly)
- One main save button (💾 icon)
- No clutter
- Immediate UI rendering on app load (no loading screen text)

IMPORTANT:
- App must render immediately on load (no "Run this app" placeholder)
- Fully working navigation
- Clean modular React structure
- Ready for deployment on Vercel or Firebase Hosting