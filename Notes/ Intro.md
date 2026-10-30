# Node.js vs. Browser JavaScript

Node.js and browser JavaScript share the same language syntax, but they run in fundamentally different environments with different capabilities and constraints.

## Browser JavaScript

- **Environment:** Runs in the browser using a JavaScript engine (V8 in Chrome, SpiderMonkey in Firefox).
- **Primary Focus:** Manipulating the DOM, handling user interactions, and making HTTP requests.
- **Global Object:** `window`
- **APIs Available:** DOM API and Web APIs such as `fetch()` and `localStorage`.
- **Security:** Runs in a sandboxed environment with restrictions, such as CORS policies and limited file system access.
- **Module System:** ES Modules and script tags.

## Node.js JavaScript

- **Environment:** Runs outside the browser, typically on a server, using Chrome's V8 JavaScript engine.
- **Primary Focus:** Building servers, accessing file systems, and interacting with databases.
- **Global Object:** `global` (or `globalThis`).
- **APIs Available:** File system, networking, process management, and cryptography.
- **Security:** Has access to system resources, so developers must implement appropriate security measures.
- **Module System:** ES Modules and CommonJS (historically and still widely supported).

## Key Takeaway

Both environments use JavaScript, but they provide different APIs and capabilities depending on where the code runs.

- **Browser JavaScript** focuses on the client side (what users see and interact with).
- **Node.js** focuses on the server side (handling requests, business logic, databases, and file operations).

# Frontend vs. Backend Perspective

### Frontend (Browser JavaScript)
The frontend sends a GET request to the backend to retrieve users.

```javascript
const response = await fetch('/api/users');
const users = await response.json();

app.get('/api/users', async (req, res) => {
    const users = await db.query('SELECT * FROM users');
    res.json(users);
});
```
# Server Architecture Types

## 1. Traditional Long-Lived Servers
A process that starts and keeps running, handling requests as they come in.

- Maintains state between requests.
- Can handle WebSocket connections.
- Provides full control over the runtime.
- **Examples:** Express.js, Fastify, Koa.

## 2. Serverless Functions
Code that runs only when triggered, automatically scaling to zero when not in use.

- Pay per execution.
- Automatically scales based on demand.
- Stateless by design.
- **Examples:** AWS Lambda, Vercel Functions, Netlify Functions.

## 3. Edge Functions
Serverless functions that run at the edge, closer to your users.

- Ultra-low latency.
- Geographic distribution.
- Limited runtime (often not full Node.js).
- **Examples:** Cloudflare Workers, Vercel Edge Functions.

## 4. Background Jobs
Asynchronous processing that handles tasks outside the request-response cycle.

**Use Cases:**
- Sending emails.
- Processing images.
- Data synchronization.
- Heavy computations.

---

# Client vs. Server Resource Management

**Question:** What is the primary difference between how a client application and a server handle resources and errors?

**Client Application:**
- Runs individually on each user's machine.
- Consumes that machine's resources.
- If the client crashes, only that user is affected.
- The user can often refresh the application to recover.

**Server:**
- Runs on a central computer that multiple clients depend on.
- Shares its resources across multiple users.
- If the server crashes, all users depending on it may be affected.
- Server failures require the server to recover before clients can continue using its services.

**Key Takeaway:** Client failures typically affect an individual user, while server failures can affect multiple users simultaneously.