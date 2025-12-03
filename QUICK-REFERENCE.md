# Team WIP Quick Reference

> Common commands and workflows for team collaboration

## Setup (One-Time)

```bash
# Clone team project to your shared/ directory
./bin/wip clone-project git@github.com:org/team-project.git team-project

# Verify setup
cd shared/team-project
cat .me  # Should show your username
```

## Daily Commands

### Morning Routine

```bash
# Sync to get team updates
./bin/wip sync-project team-project

# See what team worked on yesterday
./bin/wip team-status team-project

# Pull tasks assigned to you
./bin/wip sync-requests team-project
```

### During Work

```bash
# Post detailed work log with estimate
./bin/wip team-log team-project "TTC-123: Task name"
# Then enter: estimate, focus/notes, challenges

# Simple daily log (no prompts)
./bin/wip log-project team-project

# Assign task to teammate
./bin/wip add-request team-project username "Task description"
```

### End of Day

```bash
# Work logs auto-commit when posted with team-log
# Just ensure you've logged your work
```

## Manager Commands

```bash
# View team activity (last 3 days)
./bin/wip team-status team-project

# View last 7 days
./bin/wip team-status team-project 7

# Sync all shared projects at once
./bin/wip sync-all-shared

# View specific team member's work
cd shared/team-project/daily/username
cat 2025-12-03.md
```

## File Locations

```
shared/team-project/
├── daily/
│   └── username/
│       └── YYYY-MM-DD.md     # Your daily work logs
├── requests/
│   └── username.md           # Tasks assigned to you
├── notes.md                  # Shared project notes
├── decisions.md              # Architecture decisions
└── milestones.md             # Project milestones
```

## Request System

```bash
# Create request for teammate
./bin/wip add-request team-project johndoe "Review PR #123"

# Pull your requests into personal daily
./bin/wip sync-requests team-project

# Requests appear in your daily/YYYY-MM-DD.md as:
### Team Requests - team-project
- [ ] [2025-12-03] **From janedoe:** Review PR #123
```

## Work Log Formats

### Structured Format (team-log)

```markdown
## [ProjectName] - TTC-123: Task description
- **Remaining Estimate:** 2 days
- **Focus/Notes:** What you're working on
- **Challenges/Learnings:** Blockers or issues
```

**Use when:** Need estimates, tracking specific tasks/tickets

### Simple Format (log-project)

```markdown
## Completed
- [x] Finished tasks

## In Progress
- [ ] Ongoing work

## Blockers
- Issues or none

## Notes
- General notes
```

**Use when:** Quick updates, no specific tracking needed

## Tips

- **Sync before work:** Always `sync-project` first to avoid conflicts
- **Be specific:** Include ticket numbers and clear descriptions
- **Update estimates:** Keep remaining estimates current for capacity planning
- **Flag blockers:** Use Challenges/Learnings to raise issues early
- **Process requests:** Check `sync-requests` daily for assigned tasks

## Troubleshooting

**"Identity file not found"**
```bash
cd shared/team-project
echo "yourusername" > .me
```

**"Push failed"**
```bash
./bin/wip sync-project team-project
# Then retry your operation
```

**See merge conflicts**
```bash
cd shared/team-project
git status
# Resolve manually, then:
git add .
git commit -m "Resolve conflict"
git push
```
