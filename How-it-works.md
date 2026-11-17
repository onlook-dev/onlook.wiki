# How it works

Onlook is an Electron desktop app. It works with any web project that your own dev server can run.

## The flow

1. **Open a project.** Point Onlook at a Git repository on your computer, or import one from GitHub. You can also start a new empty project with the New Draft button on the projects page.
2. **Onlook makes a safe copy.** Each project gets its own git worktree, so the agent works on its own copy and your original folder is never written to.
3. **Onlook runs your app.** It starts your own dev server locally, the same way you would from a terminal.
4. **See it live on a canvas.** Your running app appears in frames on an infinite canvas. Each frame is an embedded Chromium webview showing your real running app, so you can compare pages, screen sizes, and ideas side by side.
5. **Design with your agent.** Describe what you want in chat. Onlook hands the request to the Claude Code or ChatGPT/Codex account you connected, and that agent edits the real files in your project's worktree.
6. **Watch it update.** Changes show up on the canvas as your dev server reloads. Git tracks everything that changed, so you can review it as a normal diff or throw it away.
7. **Share the result.** Open a pull request, or turn a frame into an Artifact and export it.

## Frames and the canvas

- A canvas belongs to one project and has pages. It holds frames, Artifacts, text, and images.
- Frames can show mobile, tablet, and desktop sizes side by side.
- Click to select a frame as context for your next prompt. Double-click an element to use the inline chat and guide the agent to edit that specific element.
- The agent can arrange the canvas for you, for example laying out variations, states, or flows.
- You can reference images on the canvas.

## Your agent

Onlook does not ship its own model or its own coding agent. It runs Claude Code or Codex under your own account and subscription, and you choose which one per project. Onlook turns what the agent does into one typed event log, and the chat is drawn from that log. Plug in more tools with MCP connectors to bring more context into your workflow.

## Projects and worktrees

Opening a project opens a tab. You can keep several projects open as tabs and work on several design tasks at once. A project's worktree is not an operating-system sandbox, so only run projects and agent commands you trust. The agent has the same reach it has in your own terminal.

## Example workflow

1. Click **New Draft** in the upper left corner of the projects page.
2. Write what you want designed in the input box in the lower right corner of the screen.
3. Answer the agent's clarifying questions and wait for it to build.
4. Select frames for context in follow-up prompts or double-click an element to edit it with the inline chat.
5. Prompt more ideas on one or several designs until you are ready to share.
6. Select the frame you want to share and ask the agent to convert it into an Artifact.
7. Export it as HTML/CSS or PNG with the export button in the upper right corner of the frame.
8. Paste the export into Slack, email, or any messaging tool.

## Tech stack

| Layer | Stack |
|---|---|
| Desktop | Electron, React 19, Astryx (design system), React Flow, Zustand, CodeMirror |
| Your project | Git for working directly on your repo, node-pty for running your dev server and shells |
| Tooling | Bun, Turborepo, analytics |
| Export | HTML, PNG and JPEG (Electron capturePage), PDF (Electron printToPDF and pdf-lib) |
