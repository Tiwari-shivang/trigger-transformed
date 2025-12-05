Below is a **clean, senior-level, complete migration guideline** in **Markdown format**, written exactly like an expert engineer preparing internal documentation for a team.

You can copy-paste this directly into your project as `MIGRATION_GUIDE.md`.

---

# #️⃣ **Migration Guide: Replacing Vercel Sandbox with Trigger.dev + e2b Sandbox**

### *Modernizing the Vercel Vibe Coding Platform Execution Layer*

---

## ## 🎯 **Goal**

Migrate the **Vercel Vibe Coding Platform** from its proprietary **Vercel Sandbox** execution engine to an **open, customizable execution pipeline** using:

* **Trigger.dev** → workflow engine + execution orchestrator
* **e2b Sandbox** → isolated VM for secure code execution

The goal is to **keep the same user experience** (real-time logs, streaming output, app preview), while swapping out the backend execution layer.

---

# #️⃣ **1. Prerequisites**

### Tools

* Node.js ≥ 18
* pnpm or npm
* Cursor AI (recommended by task)
* GitHub account
* Trigger.dev Cloud account
* e2b Sandbox API key
* Vercel account (for deploying the final app)

### Clone the Vercel Examples Repo

```bash
git clone https://github.com/vercel/examples.git vercel-examples
cd vercel-examples/apps/vibe-coding-platform
```

Run the app to verify baseline:

```bash
npm install
npm run dev
```

---

# #️⃣ **2. Understand the Original Architecture** (Important)

Before changes, Vibe uses:

```
Frontend → API Route → Vercel Sandbox → Run code → Stream logs to UI
```

We will replace the execution backend:

```
Frontend → Trigger.dev Workflow → e2b Sandbox → Execute Code → Stream Logs → UI
```

Everything else (UI, prompts, code editor, preview panel) stays **unchanged**.

---

# #️⃣ **3. Identify Code Areas to Replace**

You will modify **only backend execution code**:

### Files to inspect:

| File                          | Purpose                                             |
| ----------------------------- | --------------------------------------------------- |
| `app/api/run/route.ts`        | Handles execution request                           |
| `lib/sandbox.ts` or similar   | Vercel Sandbox client                               |
| `hooks/useExecution.ts`       | UI streaming logic (may stay same with minor patch) |
| `components/OutputStream.tsx` | Displays logs/output                                |

You do **NOT** modify:

* UI wizard
* Editor
* Preview renderer
* Prompt generation system

---

# #️⃣ **4. Add Trigger.dev to Your Project**

### 4.1 Install Trigger.dev SDK

```bash
npm install @trigger.dev/sdk @trigger.dev/nextjs
```

### 4.2 Create Trigger.dev folder structure

```
/trigger
  └── workflows
        └── runCode.ts
```

### 4.3 Initialize Trigger.dev in the project

```bash
npx trigger.dev init
```

This will create:

* `trigger.config.ts`
* `.env` variables
* Development workflow server

### 4.4 Add Trigger.dev Provider (Next.js middleware)

Inside `/app/layout.tsx`:

```tsx
import { TriggerProvider } from "@trigger.dev/nextjs";

export default function RootLayout({ children }) {
  return (
    <TriggerProvider>
      {children}
    </TriggerProvider>
  );
}
```

---

# #️⃣ **5. Add e2b Sandbox SDK**

### Install e2b Node SDK:

```bash
npm install e2b
```

### Set your API key:

Add to `.env.local`:

```
E2B_API_KEY=your_key_here
```

---

# #️⃣ **6. Build the New Execution Workflow**

Create file:

`trigger/workflows/runCode.ts`

---

### **Example: runCode workflow (high-level template)**

```ts
import { client } from "@trigger.dev/sdk";
import { Sandbox } from "e2b";

client.defineJob({
  id: "run-generated-code",
  name: "Run Generated App in Sandbox",

  run: async ({ codeFiles }) => {
    // 1. Start sandbox
    const sandbox = await Sandbox.create({
      apiKey: process.env.E2B_API_KEY!,
      template: "nodejs",
    });

    // 2. Write files into the VM
    for (const file of codeFiles) {
      await sandbox.files.write({
        path: file.path,
        content: file.content,
      });
    }

    // 3. Install dependencies
    const install = await sandbox.process.start({
      cmd: ["npm", "install"],
      onStdout: (text) => client.sendEvent("log", { text }),
      onStderr: (text) => client.sendEvent("error", { text }),
    });

    await install.wait();

    // 4. Run the user app
    const run = await sandbox.process.start({
      cmd: ["npm", "start"],
      onStdout: (text) => client.sendEvent("log", { text }),
      onStderr: (text) => client.sendEvent("error", { text }),
    });

    // Return URL if sandbox exposes a preview (optional)
    return {
      previewUrl: sandbox.getUrl(),
    };
  },
});
```

This workflow:

1. Spins up a sandbox
2. Writes AI-generated code into it
3. Installs dependencies
4. Runs the app
5. Streams logs back to frontend

---

# #️⃣ **7. Patch the API Route to Call Trigger.dev Instead of Vercel Sandbox**

Modify this file:

`app/api/run/route.ts`

Replace:

```ts
const result = await runInVercelSandbox(code)
```

With:

```ts
import { client } from "@trigger.dev/sdk";

export async function POST(req: Request) {
  const { codeFiles } = await req.json();

  const job = await client.run("run-generated-code", {
    codeFiles,
  });

  return Response.json(job);
}
```

This starts the Trigger.dev workflow.

---

# #️⃣ **8. Update the Frontend to Listen for Job Events**

You must subscribe to Trigger.dev events:

Inside `/hooks/useExecution.ts`:

Replace the old code that connected to Vercel sandbox WebSocket with:

```ts
import { useTriggerEvent } from "@trigger.dev/react";

export function useExecution(jobId) {
  const logs = useTriggerEvent(jobId, "log");
  const errors = useTriggerEvent(jobId, "error");

  return { logs, errors };
}
```

This means your UI updates in real time.

---

# #️⃣ **9. Display Output Normally in UI**

Your component stays mostly the same:

`components/OutputStream.tsx`

Patch only the source:

```tsx
const { logs, errors } = useExecution(jobId);
```

---

# #️⃣ **10. Deploy to Vercel**

### 10.1 Push code to your own GitHub repo

```bash
git init
git remote add origin <your-new-repo>
git push -u origin main
```

### 10.2 Deploy from Vercel dashboard

Set environment variables:

```
TRIGGER_API_KEY=
TRIGGER_API_URL=
E2B_API_KEY=
```

Trigger.dev cloud automatically hooks into Vercel deployments.

---

# #️⃣ **11. Best Practices (Senior Engineer Notes)**

### ✔ Keep sandbox execution stateless

Do not persist files. e2b spawns ephemeral VMs.

### ✔ Cap execution time

e2b supports timeouts; always set one to avoid infinite loops.

### ✔ Validate file size and package.json

A malicious prompt could generate huge code.

### ✔ Use streaming everywhere

Never wait for execution to finish to send logs to frontend.

### ✔ Add a fallback cleanup step

Kill runaway processes inside sandbox.

### ✔ Put all code-generation logic in one module

Frontend → API → Trigger.dev → e2b should remain clean and decoupled.

---

# #️⃣ **12. Final Architecture Diagram**

```
[ User ]
   ↓
[ Next.js Frontend ]
   ↓
POST /api/run
   ↓
[ Trigger.dev Workflow ]
   ↓
[ e2b Sandbox ]
   ↳ runs code
   ↳ streams logs
   ↳ produces preview URL
   ↓
[ Trigger.dev Events ]
   ↓
[ Frontend Streams Output ]
```

---

# 🎉 **Migration Complete**

After following this guide:

* Vercel Sandbox is fully removed
* Trigger.dev handles long-running workflows
* e2b safely executes untrusted code
* Frontend keeps the same streaming UI
* The platform behaves like the Vibe demo but is fully open-source

---