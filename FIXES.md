### Bug 1: Missing Comma in ServiceRequest Schema

**File:** `src/models/ServiceRequest.js`

**Why it happened:** A comma was missing between two schema properties, which caused a syntax error and stopped the application from running.

**Fix:** Added the missing comma so the model could load correctly.

### Bug 2: Wrong Operator in Admin Middleware

**File:** `src/middleware/auth.js`

**Why it happened:** The `=` operator was used instead of `===` in the `requireAdmin()` function. Because of this, every logged-in user could get admin access.

**Fix:** Replaced `=` with `===` so the system checks the user's actual role before allowing access to admin routes.

### Bug 3: Missing Ownership Check in GET Request Route

**File:** `src/routes/requests.js`

**Why it happened:** The route checked whether a request existed but did not check if it belonged to the logged-in student. This allowed students to access other students' requests using their request IDs.

**Fix:** Added an ownership check using the existing `isOwnerOrAdmin()` function so students can only view their own requests, while admins can view all requests.

### Bug 4: Request Workflow Allows Skipping Statuses

**File:** `src/utils/workflow.js`

**Why it happened:** The condition `next > current` allowed a request to move directly to any later status without following the required order.

**Fix:** Changed the condition to `next === current + 1` so the request can move only to the next status in the workflow.

### Bug 5: Incorrect Unresolved Request Statistics

**File:** `src/routes/requests.js`

**Why it happened:** The query excluded only Resolved requests but still counted Closed requests as unresolved.

**Fix:** Replaced `$ne` with `$in` so only Submitted, Assigned, and In Progress requests are counted as unresolved.

### Bug 6: Password Hash Exposed in API Responses

**File:** `src/routes/auth.js`

**Why it happened:** The registration, login, and current-user routes were sending the complete user data, which also included the hashed password.

**Fix:** Removed the password field from the user data before sending the response to the client.

### Bug 7: Server Error Shows Stack Trace

**File:** `src/middleware/errorHandler.js`

**Why it happened:** The error response included the stack trace, which could show internal file paths and other details about the application.

**Fix:** Removed the stack trace and changed server error messages to a general "Internal server error" message.

### Bug 8: Duplicate Email Index Warning

**File:** `src/models/User.js`

**Why it happened:** The email field already had a unique index, but the same index was also created separately using `userSchema.index()`. This caused a duplicate index warning.

**Fix:** Removed the extra index declaration and kept `unique: true` in the email field.