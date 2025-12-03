# Team WIP Setup Guide

This guide explains how to create and manage a shared Team WIP for collaborative work tracking.

## What is a Team WIP?

A Team WIP is a shared git repository where team members:
- Post daily work logs with structured updates
- Track tasks, estimates, and blockers
- Create requests (todos) for each other
- Share notes, decisions, and milestones

Each team member maintains their WIP personal system locally, and the Team WIP acts as a shared collaboration space.

## Initial Setup (Manager/Project Lead)

### 1. Create the Team WIP Repository

**Option A: Clone the Scaffold (Recommended)**

```bash
# Clone the official scaffold
git clone git@github.com:formigio/wip-scaffold-team.git team-project-name
cd team-project-name

# Remove the scaffold's git history and start fresh
rm -rf .git
git init
git add .
git commit -m "Initial team WIP setup"

# Create your remote repository (GitHub, GitLab, etc.)
# Then push
git remote add origin git@github.com:org/team-project-name.git
git branch -M main
git push -u origin main
```

**Option B: Copy from Local Scaffold**

```bash
# If you have wip locally
mkdir team-project-name
cp -r /path/to/wip/shared/wip-scaffold-team/* team-project-name/
cd team-project-name

# Already has .git, so either:
# 1. Keep the history: just update remote
git remote set-url origin git@github.com:org/team-project-name.git
git push -u origin main

# 2. Or start fresh:
rm -rf .git
git init
git add .
git commit -m "Initial team WIP setup"
git remote add origin git@github.com:org/team-project-name.git
git push -u origin main
```

### 2. Configure team.md

Edit `team.md` with your team information:

```markdown
# Team Directory

## Project Information

**Project Name:** My Team Project
**Description:** Brief project description
**Created:** 2025-12-03
**Repository:** git@github.com:org/team-project-name.git

## Team Members

### John Doe (@johndoe)
**Role:** Developer
**Email:** john@example.com
**Joined:** 2025-12-03

---

### Jane Doe (@janedoe)
**Role:** Designer
**Email:** jane@example.com
**Joined:** 2025-12-03
```

**Important:** The system looks for `### Name (@username)` patterns to extract display names.

### 3. Create Initial Structure

```bash
# Create directories
mkdir -p daily requests

# Commit the structure
git add .
git commit -m "Add team structure and member directory"
git push
```

## Team Member Setup

### 1. Clone to Your Personal WIP

Each team member clones the Team WIP into their `shared/` directory:

```bash
# From your personal WIP root
./bin/wip clone-project git@github.com:org/team-project-name.git team-project-name
```

This will:
- Clone the repository to `shared/team-project-name/`
- Prompt for your username (must match the `name` in team.json)
- Create your `.me` identity file
- Add the project to your `projects/index.md`

### 2. Verify Setup

```bash
# Check that everything is configured
cd shared/team-project-name
cat .me  # Should show your username

# Test connectivity
git status
git remote -v
```

## Daily Workflow

### As a Team Member

**Morning Routine:**

```bash
# 1. Sync to get latest team updates
./bin/wip sync-project team-project-name

# 2. Check what the team worked on yesterday
./bin/wip team-status team-project-name

# 3. Pull any requests assigned to you
./bin/wip sync-requests team-project-name
# This adds requests to your personal daily file
```

**During the Day:**

```bash
# Log work using structured format
./bin/wip team-log team-project-name "TTC-123: User authentication API"

# You'll be prompted for:
# - Remaining Estimate: (e.g., "2 days", "4 hours")
# - Focus/Notes: (What you're working on)
# - Challenges/Learnings: (Optional - blockers, new tech, etc.)

# Create requests for teammates
./bin/wip add-request team-project-name johndoe "Review PR #45"
```

**End of Day:**

Your work logs are automatically committed and pushed when you use `team-log`.

### As a Manager

**Morning Overview:**

```bash
# Sync all team projects
./bin/wip sync-all-shared

# Check team activity (last 3 days by default)
./bin/wip team-status team-project-name

# Check specific timeframe
./bin/wip team-status team-project-name 7  # last 7 days
```

**Creating Requests:**

```bash
# Assign tasks to team members
./bin/wip add-request team-project-name johndoe "Update user documentation"
./bin/wip add-request team-project-name janedoe "Review new wireframes"
```

**Reviewing Work:**

```bash
# Browse team member logs
cd shared/team-project-name/daily/johndoe
ls -lt  # See recent daily logs

# View specific day
cat 2025-12-03.md
```

## Daily Log Format

When you use `team-log`, entries follow this structure:

```markdown
# 2025-12-03 - John Doe

## [ProjectName] - TTC-123: User authentication API
- **Remaining Estimate:** 2 days
- **Focus/Notes:** Implementing JWT token validation and refresh logic.
  Working on the middleware to check token expiration.
- **Challenges/Learnings:** Found that the token refresh needs to handle
  race conditions when multiple requests happen simultaneously.

## [ProjectName] - TTC-456: Database migration
- **Remaining Estimate:** 4 hours
- **Focus/Notes:** Creating migration scripts for user preferences table
```

## Request System

### How Requests Work

1. **Creating a Request:**
   ```bash
   ./bin/wip add-request team-project-name username "Task description"
   ```
   This creates/updates `requests/username.md`:
   ```markdown
   # Requests for username

   - [ ] [2025-12-03] **From johndoe:** Review PR #123
   - [ ] [2025-12-02] **From janedoe:** Update documentation
   ```

2. **Syncing Requests:**
   ```bash
   ./bin/wip sync-requests team-project-name
   ```
   This pulls your pending requests into your personal `daily/YYYY-MM-DD.md`:
   ```markdown
   ### Team Requests - team-project-name
   - [ ] [2025-12-03] **From johndoe:** Review PR #123
   - [ ] [2025-12-02] **From janedoe:** Update documentation
   ```

3. **Completing Requests:**
   - Mark them complete in your personal daily file
   - Manually update the team's `requests/username.md` to mark as `[x]`
   - Or ask Claude to sync completions back to the team repo

## Best Practices

### For Team Members

1. **Post Updates Regularly:** Use `team-log` at least once per day
2. **Be Specific:** Include ticket numbers and clear descriptions
3. **Update Estimates:** Keep remaining estimates current
4. **Flag Blockers:** Use Challenges/Learnings to highlight issues early
5. **Sync Morning:** Always sync before starting work
6. **Clear Requests:** Process team requests daily

### For Managers

1. **Review Daily:** Check `team-status` each morning
2. **Watch Estimates:** Track remaining estimates for capacity planning
3. **Address Blockers:** Follow up on challenges mentioned in logs
4. **Use Requests Wisely:** Use request system for clear, actionable tasks
5. **Update Shared Docs:** Keep notes.md, decisions.md, milestones.md current

### For Everyone

1. **Commit Often:** Changes are auto-committed, but verify pushes succeed
2. **Pull Before Push:** Sync before adding new entries to avoid conflicts
3. **Communicate:** Use shared notes.md for important information
4. **Document Decisions:** Use decisions.md for architectural choices
5. **Track Milestones:** Update milestones.md with progress

## Troubleshooting

### "Identity file not found" Error

Create your `.me` file in the project root:
```bash
cd shared/team-project-name
echo "yourusername" > .me
```

### Push Failed / Need to Pull First

```bash
./bin/wip sync-project team-project-name
# Then try your operation again
```

### Merge Conflicts

```bash
cd shared/team-project-name
git status
# Resolve conflicts manually
git add .
git commit -m "Resolve merge conflict"
git push
```

### Wrong Username in Logs

1. Update your `.me` file with the correct username
2. Ensure username matches exactly what's in `team.json`

## Integration with Personal WIP

### How It Works Together

1. **Personal WIP:** Your local daily files, projects, and notes
2. **Team WIP:** Shared collaboration space in `shared/`
3. **Connection:** Team projects referenced in your `projects/index.md`

### Morning Flow Example

```bash
# Personal: Plan your day
./bin/wip new-day
claude review-day  # Or ask Claude to help plan

# Team: Get updates and requests
./bin/wip sync-project team-project-name
./bin/wip sync-requests team-project-name

# Now your personal daily file has:
# - Your recurring tasks
# - Your personal tasks
# - Team requests from the project
```

### End of Day Example

```bash
# Team: Log work to team repo
./bin/wip team-log team-project-name "TTC-789: Feature complete"

# Personal: Mark tasks complete in your daily file
# Claude can help with this:
# "I finished the auth feature and reviewed 2 PRs"
```

## Advanced Usage

### Multiple Team Projects

You can participate in multiple Team WIPs:

```bash
./bin/wip clone-project <url1> project-alpha
./bin/wip clone-project <url2> project-beta

# Sync all at once
./bin/wip sync-all-shared

# Work on different projects
./bin/wip team-log project-alpha "Task 1"
./bin/wip team-log project-beta "Task 2"
```

### Custom Scripts

Add project-specific scripts to the team repo:

```bash
# shared/team-project-name/bin/custom-report
#!/bin/bash
# Generate custom team reports
```

### Automation

Set up git hooks for:
- Auto-formatting logs
- Validating team.json
- Notifying on push (Slack, email)

## Questions?

Refer to:
- Main WIP documentation: `CLAUDE.md`
- Team WIP template: `.templates/team-wip/`
- CLI help: `./bin/wip` (no arguments)
