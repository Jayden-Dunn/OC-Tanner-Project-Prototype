# OC-Tanner-Project-Prototype

A single-file concept prototype of O.C. Tanner's Culture Cloud for a fictional customer, Ridgeline Coffee. Open `Culture Cloud Kickstart Prototype.html` in a browser. There's no build step or server.

## Tabs

| Tab | Viewing as | What it shows |
| --- | --- | --- |
| Home | Maya (new hire) | New Hire Kickstart, AI-spotted moments, recognition feed, reward poll card |
| Ask | Maya | AI assistant about points, rewards, recognition and open polls |
| My Team (managers only) | Jordan (store manager) | Leader dashboard: recognition trends, weekly AI action list, AI-spotted contributions, 1:1 reports |
| Initiatives / Kickstart report | Alex (HR admin) | Kickstart as a standard initiative and its impact |
| Polls | Maya (Vote) / Alex (Manage polls) | Reward polls: employees vote and suggest rewards, HR creates polls (with AI-suggested options) and adds winners to the Store |
| Trophy Studio | Jordan | Describe a trophy, get 3 AI concepts with engraved team names, team photos and the Ridgeline logo, then send a request to O.C. Tanner and track the reply |
| Anniversaries | Maya | Service milestones and rewards |
| Wellbeing | Maya | Curated reading list with topic filters |
| Gaming | Maya | Daily mini games on a points roadmap |

AI features use Claude when the page runs where that's available (as a claude.ai artifact). Anywhere else they fall back to built-in generators, and the page says which one was used. All state is in memory and resets on reload.
