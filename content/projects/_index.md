+++
title = "Projects"
description = "A few things I've built."
template = "projects.html"
# This section is rendered from the `projects` list below rather than from
# child pages, so we don't want Zola to look for a page template.
render = true

# Edit this list to showcase your work. Each entry supports:
#   name        (required) — the project name
#   description (required) — one or two lines about it
#   url         (optional) — link to the project / demo
#   source      (optional) — link to the source code
#   tech        (optional) — tech stack, shown in monospace
[extra]

[[extra.projects]]
name = "SMS Spend Tracker"
description = "Bank SMS → Kubernetes → auto-categorised spend ledger, with Telegram prompts for new merchants."
url = "/posts/sms-spend-tracker/"
tech = "Kubernetes · Cloudflare Tunnel · Python · SQLite · Telegram"

[[extra.projects]]
name = "My First Project"
description = "A short description of what this project does and why it exists."
url = "https://example.com"
source = "https://github.com/yourusername/project"
tech = "Go · PostgreSQL · Docker"

[[extra.projects]]
name = "Another Project"
description = "Replace these placeholders with your own work."
source = "https://github.com/yourusername/another"
tech = "Python · FastAPI"
+++
