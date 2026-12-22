### Bug 1: Missing Comma in ServiceRequest Schema

File: src/models/ServiceRequest.js
Why it happened: A missing comma between schema properties caused a JavaScript syntax error.
Fix: Added the missing comma to correct the schema syntax and allow the application to load successfully.

### Bug 2: Assignment Operator Used Instead of Comparison in Admin Middleware
File: `src/middleware/auth.js`
Why it happened: The assignment operator (`=`) was mistakenly used instead of the strict equality operator (`===`) in the `requireAdmin()` middleware. This assigned the admin role to every authenticated user and allowed students to access admin-only routes.
Fix: Replaced `=` with `===` to correctly verify whether the authenticated user's role is `admin`.

### Bug 3: Missing Ownership Validation in GET Request Route
File: `src/routes/requests.js`
Why it happened: The GET request route checked whether a service request existed but did not verify whether the authenticated student owned that request. As a result, students could access other students' service requests by providing their request IDs.
Fix: Added an ownership authorization check using the existing `isOwnerOrAdmin()` helper. Students can now view only their own requests, while administrators can view all requests.

### Bug 4: Service Request Workflow Allows Skipping Statuses
File: `src/utils/workflow.js`
Why it happened: The `canTransition()` function used the condition `next > current`, which allowed service requests to move to any later status, even if intermediate workflow stages were skipped.
Fix: Changed the condition to `next === current + 1` to ensure that a service request can move forward only to the immediately following status.

### Bug 5: Incorrect Unresolved Request Statistics
File: `src/routes/requests.js`
Why it happened: The aggregation query excluded only Resolved requests using the `$ne` operator. As a result, Closed requests were also included in unresolved statistics.
Fix: Replaced the `$ne` condition with `$in` to include only Submitted, Assigned, and In Progress requests in the unresolved statistics.

### Bug 6: Password Hash Exposed in API Responses
File: src/routes/auth.js
Why it happened: The registration, login, and current-user endpoints returned complete Mongoose user documents, including the hashed password.
Fix: Converted user documents into plain objects and removed the password field before returning user information in API responses.

### Bug 7: Server Error Exposes Stack Trace

**File:** `src/middleware/errorHandler.js`

**Why it happened:** The error handler included the stack trace in API responses, exposing internal implementation details and file paths.

**Fix:** Removed the stack trace from the response and replaced detailed server error messages with a generic "Internal server error" message for server-side errors.