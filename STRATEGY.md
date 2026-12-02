## Solo Dev Github Workflow

**Initial Setup:**

1. Create a Github Repo
2. Create a Project Board with a minimal Kanban (Backlog, In Progress, Done)
3. Plan for the Project to be distributed into: Milestones -> Issues -> Sub Issues (One sitting sessions)
4. Follow an Issue template while creating issues

**Workflow:**

1. Move an Issue from Backlog to In-progress
2. Create a branch for it from that Issue Page (on Right Sidebar) and sync changes:

```bash
git fetch origin
git switch <branch-name>
```

3. Make changes, commit and push them
4. Open a PR (following a PR template), pass the checks and reviews, squash and merge
5. After merge checks passes, pull changes to main, and delete the remote and local branch

```bash
git switch main
git pull origin main
git fetch --prune
git branch -D <branch-name>
```
