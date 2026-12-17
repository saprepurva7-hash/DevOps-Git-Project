# DevOps Git Project

## Project Description
This project demonstrates the use of Git and GitHub for version control and project management. It includes branching, commits, pull requests, merging, and version tagging.

## Tools Used
- Git
- GitHub
- Visual Studio Code
- Markdown

## Project Structure
```text
DevOps-Git-Project/
│
├── README.md
├── .gitignore
└── index.html
```

## Git Branching Strategy
Three branches are used in this project:

- **main:** Contains the stable version of the project.
- **dev:** Used for development activities.
- **feature:** Used to add new features.

## Git Workflow
1. Initialize Git using `git init`.
2. Add files using `git add .`.
3. Save changes using `git commit`.
4. Create branches using `git branch`.
5. Push branches to GitHub.
6. Create pull requests.
7. Merge feature into dev and dev into main.

## Important Git Commands

| Command | Purpose |
|---|---|
| `git init` | Initialize repository |
| `git status` | Check file status |
| `git add .` | Stage files |
| `git commit -m "message"` | Save changes |
| `git branch` | List branches |
| `git checkout` | Switch branches |
| `git push` | Upload changes |
| `git pull` | Download changes |
| `git merge` | Merge branches |
| `git stash` | Temporarily save changes |
| `git tag` | Create version tags |

## .gitignore
The `.gitignore` file prevents unnecessary files such as `.env`, `node_modules`, and log files from being tracked.

## Version Tagging
The project uses Git tag `v1.0` to identify its first stable release.

## Conclusion
This project helped me understand version control, branching strategies, commits, pull requests, merging, and collaboration using Git and GitHub.
