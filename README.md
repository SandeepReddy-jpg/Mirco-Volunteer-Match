Micro-Volunteer Match

A volunteer-matching platform that connects people with short, community tasks based on their interests and skills. Organizers post tasks, volunteers get a ranked list of the best matches, and every completed task earns recognition through contribution counts, ratings, and badges.

🔗 Live app: https://mirco-volunteer-match-2.onrender.com/

Hosted on Render. If the app has been idle, the first request may take a little while to wake up.

Features
Smart task matching: open tasks are scored against each user's interests and skills and returned best-match first.
Three user roles: volunteer, organizer, and admin, with role-based access control on protected routes.
Secure authentication: email/password sign-up (bcrypt-hashed), Google OAuth 2.0 sign-in, and JWT sessions stored in httpOnly cookies.
Task lifecycle: open → accepted → completed. A task becomes accepted automatically once enough volunteers have joined, and duplicate acceptance is blocked.
Recognition system: 1–5 star ratings between users (no self-rating, no duplicate ratings), automatic average rating, and badges such as First Contribution, Five Contributions, Ten Contributions, and Highly Rated.
Notifications: in-app notifications (regular or emergency) with read and delete, plus automated emails through EmailJS for sign-up and task events.
Volunteer profiles: public listing of volunteers with their skills, interests, rating, and badges.
Validation and error handling: required-field checks, ObjectId validation, and a global error handler with consistent JSON responses.
Tech Stack
Layer	Technology
Runtime	Node.js (ES modules)
Framework	Express
Database	MongoDB with Mongoose
Auth	JWT, Passport.js (Google OAuth 2.0), bcryptjs, express-session, cookie-parser
Email	EmailJS
Config	dotenv
Hosting	Render
How It Works
A user registers with email and password or signs in with Google. The server sets a JWT in an httpOnly cookie that lasts 7 days.
An organizer creates a task with a name, description, categories, and the number of volunteers needed.
A volunteer requests /api/tasks/matched/:userId. Each overlap between the task's categories and the user's interests or skills adds 1 to the match score, and tasks are sorted by score.
The volunteer accepts a task. When the number of accepted volunteers reaches the number needed, the task status changes to accepted.
The task is marked completed. The volunteer's contribution count increases, badges are awarded, and both the volunteer and the organizer are emailed.
Users rate each other. The rated user's average rating is recalculated and rating-based badges are awarded.
Project Structure
├── api/
│   ├── user.js          # Register, login, profile, Google OAuth, auth middleware
│   ├── task.js          # Create, list, match, accept, complete tasks
│   ├── volunteer.js     # Volunteer profiles
│   ├── rating.js        # Ratings and badge logic
│   ├── notification.js  # In-app notifications
│   └── email.js         # EmailJS integration
├── modules/             # Mongoose models
│   ├── usermodule.js
│   ├── task.js
│   ├── volunteer.js
│   ├── rating.js
│   └── notification.js
├── req/
│   └── api.http         # Ready-made API requests for testing
├── seed.js              # Demo data (organizer, volunteers, tasks)
├── server.js            # App entry point
└── package.json
Data Models
Model	Key fields
User	name, email (unique), role, interest[], skills[], contributionCount, badges[], rating, password (hashed, optional for OAuth users), googleId, avatar
Task	postedBy, name, description, category[], members, status (open / accepted / completed), accepted[], completedBy
Volunteer	userinfo, interest[], skills[], rating
Rating	ratedUser, ratedBy, task, rating (1–5)
Notification	user, taskinfo, category (regular / emergency), message, read
API Reference

Base path: /api

Health
Method	Endpoint	Access	Description
GET	/health	Public	Server health check
Users and Auth
Method	Endpoint	Access	Description
POST	/users/register	Public	Create an account (volunteer or organizer)
POST	/users/login	Public	Log in with email and password
GET	/users/profile/:id	Public	Get a user's public profile
PATCH	/users/update/:id	Owner	Update own name, email, password, interests, skills
GET	/auth/google	Public	Start Google OAuth sign-in
GET	/auth/google/callback	Public	Google OAuth callback
GET	/auth/me	Authenticated	Get the current user
GET	/auth/logout	Public	Clear the auth cookie
Tasks
Method	Endpoint	Access	Description
POST	/tasks/create	Organizer, Admin	Create a task
GET	/tasks/all	Public	List open tasks (optional ?category=)
GET	/tasks/matched/:userId	Owner, Admin	Open tasks ranked by match score
PATCH	/tasks/accept/:id	Volunteer, Admin	Accept a task
PATCH	/tasks/complete/:id	Volunteer, Organizer, Admin	Mark a task completed
GET	/tasks/mine/:userId	Owner, Admin	Tasks the user posted or accepted
Volunteers
Method	Endpoint	Access	Description
GET	/volunteers	Public	List volunteers
POST	/volunteers	Authenticated	Create own volunteer profile
GET	/volunteers/:id	Public	Get one volunteer profile
PATCH	/volunteers/:id	Owner, Admin	Update a volunteer profile
Recognition
Method	Endpoint	Access	Description
POST	/recognition/rate	Authenticated	Rate a user for a task
GET	/recognition/user/:userId	Authenticated	Get a user's ratings and badges
Notifications
Method	Endpoint	Access	Description
POST	/notifications/create	Organizer, Admin	Create a notification
GET	/notifications/user/:userId	Owner, Admin	List a user's notifications
PATCH	/notifications/read/:id	Owner, Admin	Mark as read
DELETE	/notifications/:id	Owner, Admin	Delete a notification

Sample requests for every endpoint are in req/api.http.

Getting Started
Prerequisites
Node.js 18 or later
A MongoDB database (local or MongoDB Atlas)
(Optional) A Google Cloud OAuth client and an EmailJS account for Google sign-in and email notifications
Installation
bash
git clone https://github.com/SandeepReddy-jpg/Mirco-Volunteer-Match.git
cd Mirco-Volunteer-Match
npm install
Environment variables

Create a .env file in the project root:

env
# Required
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=a_long_random_string
SESSION_SECRET=another_long_random_string

# Server and frontend
PORT=9000
CLIENT_URL=http://localhost:5173
NODE_ENV=development

# Cookies (set COOKIE_SECURE=true in production over HTTPS)
COOKIE_SECURE=false
COOKIE_SAME_SITE=lax

# Google OAuth (optional)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:9000/api/auth/google/callback

# EmailJS (optional)
EMAILJS_SERVICE_ID=your_service_id
EMAILJS_TEMPLATE_ID=your_template_id
EMAILJS_PUBLIC_KEY=your_public_key
EMAILJS_PRIVATE_KEY=your_private_key

Never commit your .env file. Without the EmailJS variables the app still runs and logs a warning instead of sending emails.

Run
bash
npm run seed   # optional: load demo organizer, volunteers, and tasks
npm run dev    # start with auto-restart on file changes
npm start      # start normally

The API runs at http://localhost:9000. Check it with GET http://localhost:9000/api/health.

Demo data

npm run seed creates a demo organizer (demo.organizer@goodturn.local), three demo volunteers, and three sample tasks. For local development only.

Deployment

The live app runs on Render at mirco-volunteer-match-2.onrender.com.

To deploy your own copy:

Push the repo to GitHub.
Create a new Web Service on Render and connect the repo.
Set the build command to npm install and the start command to npm start.
Add the environment variables above in Render's dashboard. In production, set COOKIE_SECURE=true, NODE_ENV=production, and CLIENT_URL to your frontend's URL.
Update GOOGLE_CALLBACK_URL to your deployed backend URL and add it to your Google OAuth client's authorized redirect URIs.
Roadmap
[ ] Automated tests for the API routes
[ ] Send task emails only to volunteers whose interests match, instead of all users
[ ] Rate limiting and request logging
[ ] Pagination for task and volunteer lists
[ ] Location-based matching
[ ] Swagger / OpenAPI documentation
Author

Kommireddy Sai Sandeep Reddy B.Tech Computer Science (Data Science), Anurag University

GitHub: @SandeepReddy-jpg
LinkedIn: kommireddy-sai-sandeep-reddy
Email: kommireddysaisandeepreddy@gmail.com﻿# Mirco-Volunteer-Match
