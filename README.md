# [Project Name] - Team WIP

> Team collaboration workspace for tracking daily work, sharing updates, and coordinating tasks.

## Team Members

<!-- List team members and their roles -->
- **Name** (@username) - Role
- **Name** (@username) - Role

## Project Overview

<!-- Brief description of the project, goals, and scope -->

## Getting Started

### For Team Members

1. Clone this repository to your `shared/` directory
2. Create your `.me` file with your username
3. Start logging your work:
   ```bash
   ./bin/wip team-log [project-name] "Task description"
   ```

### Daily Workflow

**Morning:**
- Sync to see team updates: `./bin/wip sync-project [project-name]`
- Check team status: `./bin/wip team-status [project-name]`
- Pull any requests: `./bin/wip sync-requests [project-name]`

**During Day:**
- Log work entries with: `./bin/wip team-log [project-name] "TTC-123: Task name"`
- Add requests for teammates: `./bin/wip add-request [project-name] username "Task"`

**End of Day:**
- Your logs are auto-committed and pushed

## Repository Structure

```
.
├── README.md              # This file
├── team.md                # Team member directory
├── daily/                 # Daily logs by team member
│   ├── username1/
│   │   └── YYYY-MM-DD.md
│   └── username2/
│       └── YYYY-MM-DD.md
├── requests/             # Cross-team todo requests
│   ├── username1.md
│   └── username2.md
├── notes.md              # Shared project notes
├── decisions.md          # Architecture decision records
└── milestones.md         # Project milestones and goals
```

## Daily Log Format

Each team member maintains daily logs in their own directory with this structure:

```markdown
# YYYY-MM-DD - Display Name

## [Project] - Task Summary
- **Remaining Estimate:** X days/hours
- **Focus/Notes:** What you're working on
- **Challenges/Learnings:** Blockers, new tech, etc.
```

## Request System

Team members can create tasks for each other using the request system:

```bash
# Create a request for a teammate
./bin/wip add-request [project-name] username "Review PR #123"

# Pull your requests into your personal daily
./bin/wip sync-requests [project-name]
```

Requests are stored in `requests/username.md` and include:
- Date created
- Who requested it
- Task description
- Checkbox for completion tracking

## Communication Guidelines

<!-- Add your team's communication preferences -->
- Daily updates by [time]
- Blockers raised immediately
- Request format: [guidelines]

## Links & Resources

<!-- Add relevant links -->
- Project Board:
- Documentation:
- Slack/Discord:

## Notes

<!-- Add any project-specific notes -->
